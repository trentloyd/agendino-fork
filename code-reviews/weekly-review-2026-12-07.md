# Weekly Code Review — Agendino

**Date:** 2026-12-07  
**Model:** `claude-sonnet-4-6`  
**Files reviewed:** 158

> **Note:** some files were omitted from this review:
>
> - `src/static/style.css (too large: 354 KB)`

---

## 1. Potential Bugs & Issues

### Critical

**`get_recording_by_id` is not implemented in `SqliteDBRepository`**
`src/controllers/DashboardController.py` and `src/controllers/ActionItemController.py` both call `self._sqlite_db_repository.get_recording_by_id(summary.recording_id)` in `generate_tasks`, `_create_action_item_from_task`, `create_action_item`, and `convert_task_to_action_item`. `SqliteDBRepository` exposes only `get_recordings()` and `get_recording_by_name()`. Every code path that generates tasks or creates action items from tasks will raise `AttributeError` at runtime. Unit tests hide this because all dependencies are mocked.

**Hardcoded `summary_id = 75` in `ActionItemController.create_manual_action_item`**
```python
# src/controllers/ActionItemController.py
summary_id = 75  # Use a known valid summary_id
```
Any installation that doesn't happen to have summary row #75 will violate the foreign-key constraint and raise a `sqlite3.IntegrityError`. Even where it succeeds, the action item is linked to the wrong summary entirely. This will silently corrupt data.

**`TypeError` when publishing to Notion**
`DashboardController.publish_summary` (`src/controllers/DashboardController.py`) passes `tasks=tasks_list` to `svc.publish_summary(...)`. `ObsidianService` accepts `tasks`, but `NotionService.publish_summary` signature has no such parameter, so every Notion publish raises `TypeError: publish_summary() got an unexpected keyword argument 'tasks'`.

### High

**Path traversal in `/api/dashboard/audio/{name}`**
`name` from the URL path is passed directly to `_bare_name` (which only strips known audio extensions) and then used to build file paths. A `name` containing `../` sequences allows reading files outside `local_recordings/`. There is no sanitisation that checks for path separators before `os.path.join`.

**Hardcoded `/opt/agendino/` deployment paths**
`DashboardController._sync_team_manager` hardcodes `/opt/agendino/export_team_manager.py` and `/opt/agendino/team_manager_sync.log`. On any installation outside `/opt/agendino/` (e.g., development machines or Docker containers), the exporter silently does nothing and log writes raise `FileNotFoundError`.

**Double action-item creation for `DefaultSummary`**
`DashboardController.summarize_recording` calls `_extract_action_items_from_summary` when `prompt_id == "en/General/DefaultSummary"`. Subsequently, if the user also clicks "Generate Tasks", `generate_tasks` creates tasks _and_ creates action items from those tasks via `_create_action_item_from_task`. The same meeting produces duplicate action items with no deduplication guard.

### Medium

**XSS-class injection in email HTML**
`EmailService._format_action_item_html` (`src/services/EmailService.py`) interpolates `item['title']`, `item['description']`, and `item['meeting_title']` directly into an f-string HTML template without escaping. These fields come from user input (AI-generated or manually entered). Malformed characters produce broken HTML; a malicious value from an injected summary could embed arbitrary content in outgoing emails.

**`_ensure_action_items_table` schema migration is not transactional**
The migration path in `SqliteDBRepository._ensure_action_items_table` does `CREATE TABLE action_items_new`, `INSERT INTO ... SELECT *`, `DROP TABLE action_items`, `ALTER TABLE ... RENAME TO action_items`. If the process is interrupted between the DROP and RENAME, the table is permanently lost. There is no wrapping `BEGIN`/`ROLLBACK`.

**Timezone stripping without conversion in `ICalSyncService`**
`_to_datetime_str` calls `dt_val.strftime(...)` after stripping timezone info with no conversion to local time. UTC events from Google Calendar or Outlook are stored as if they were local time, causing calendar events to display at wrong times for users not in UTC.

---

## 2. Performance Improvements

**N+1 summary-count query in `get_recordings_status`**
`DashboardController.get_recordings_status` calls `self._sqlite_db_repository.get_summaries(bare_name)` for every recording in the list to get `summary_count`. With N recordings this fires N+1 queries. A `COUNT(*) GROUP BY recording_id` subquery (or extending `get_latest_summaries_map`) would reduce this to 1 round-trip.

**`get_recordings` executes N separate `_hydrate_latest_summary_fields` queries**
```python
# SqliteDBRepository.get_recordings
for rec in recordings:
    self._hydrate_latest_summary_fields(conn, rec)
```
This runs one `SELECT … FROM summary WHERE recording_id = ?` per recording inside the same connection. Replace with a single JOIN:
```sql
SELECT r.*, s.summary, s.title, s.tags, s.notion_url
FROM recording r
LEFT JOIN summary s ON s.id = (
    SELECT id FROM summary WHERE recording_id = r.id ORDER BY version DESC LIMIT 1
)
```

**`_ensure_action_items_table` and `_ensure_calendar_tables` called on every operation**
Both methods read `sqlite_master` and potentially execute DDL on every single CRUD call. This should run once at startup, not before every INSERT/SELECT. Even a module-level boolean flag would eliminate the repeated `sqlite_master` reads.

**New `SqliteDBRepository` instance created per request**
`depends.get_sqlite_db_repository()` is called by every dependency factory (`get_dashboard_controller`, `get_action_item_controller`, `get_notification_service`, etc.) on every HTTP request. Each invocation opens and closes a new SQLite file handle. Using `@lru_cache` or FastAPI's `Depends` with a singleton scope would amortise startup cost, particularly for the WAL and foreign-key PRAGMA.

**`sync_meeting_titles` loads all recordings to find one**
```python
# ActionItemController.sync_meeting_titles
recordings = self.db_repo.get_recordings()
recording = next((r for r in recordings if r.id == recording_id), None)
```
Fetches every recording row to find one by ID. Once `get_recording_by_id` is implemented (see §1) this linear scan disappears.

**`_reconcile_orphan_files` runs on every dashboard load**
`get_recordings_status` calls `_reconcile_orphan_files()` unconditionally. This performs `os.listdir` and potentially `os.rename` on every page refresh. It should run only when a sync or upload is performed.

---

## 3. Missing Error Handling

**Uploaded Gemini files are never deleted**
`TranscriptionService.transcribe` uploads the audio file with `self._client.files.upload(...)` but never calls `self._client.files.delete(uploaded.name)` after transcription, even on failure. Over time, the Gemini storage quota fills up silently.

**`SqliteDBRepository._initialize_db` leaks connection on failure**
```python
conn = self._connect()
conn.executescript(sql)   # could raise
conn.commit()
conn.close()              # never reached on exception
```
No `try/finally` around the connection means the SQLite file descriptor leaks if `executescript` raises (e.g., malformed `db_init.sql`).

**`NotionService._append_blocks` silently drops content**
```python
except httpx.HTTPError:
    pass
```
If the Notion rate-limit or a network error occurs while appending blocks beyond the first 100, those blocks are silently lost with no log entry and no error returned to the caller.

**SMTP has no timeout**
`EmailService.send_daily_action_items` opens an SMTP connection with `smtplib.SMTP(self.smtp_server, self.smtp_port)` without a `timeout` argument. A slow or unresponsive mail server will block the event loop indefinitely.

**`export_team_manager.py` has no error handling on file writes**
`write_person_note` and `write_meeting_note` call `open(..., "w")` without any `try/except`. Permission errors or a full disk will propagate as unhandled exceptions and abort the entire export run mid-way.

**Upload endpoint has no file size limit**
`POST /api/dashboard/upload` calls `await file.read()` with no size cap. A client can upload a multi-gigabyte file, exhausting server memory before any validation runs. FastAPI provides `UploadFile.read(size)` and can reject early.

**`ClaudeTaskGenerationService` returns `[]` on JSON parse failure without rethrowing**
When `json.loads(response_text)` fails, the method logs at ERROR level and returns `[]`. The caller (`generate_tasks`) then returns `{"ok": False, "error": "AI returned no tasks"}`, which is indistinguishable from a legitimately empty task list in the logs.

---

## 4. New Feature Ideas

**1. Recording search and date-range filter on the dashboard**
The main table grows unbounded; there is no way to filter by date, transcript/summary status, tag, or free-text name search without scrolling through all rows. A client-side filter bar (or server-side `?from=&to=&has_summary=` query params) would significantly improve usability once a user accumulates dozens of recordings.

**2. Duplicate detection on upload/sync**
When uploading or syncing from device, identical audio content is silently admitted. Computing a fast hash (e.g., first + last 4 KB as a fingerprint) on ingest and storing it in the `recording` table would let the system warn or skip exact duplicates, preventing the common case of syncing the same recording twice.

**3. Configurable per-recording default prompt**
Currently the "Quick Summarize" button is hardcoded to `en/General/DefaultSummary`. Allowing users to set a preferred default prompt per recording label pattern (e.g., "Any recording whose name contains 'standup' → `en/Meeting/MeetingNotes`") would automate the most repetitive step in the workflow.

**4. Action item export to CSV / webhook push**
The existing integrations (Notion, Obsidian) publish summaries as documents. Many users need action items in their task-management tool (Jira, Linear, Todoist). A CSV export endpoint and a generic outbound webhook (POST a JSON payload on action-item creation/status change) would cover this without requiring per-tool integrations.

**5. Transcript speaker-label persistence across versions**
The transcript editor allows renaming "Speaker 1" → "Alice" in the browser, but those renames live only in the textarea; applying them requires a manual Save. If the user re-transcribes the same recording (e.g., with Whisper after an initial Gemini attempt), the renames are lost. Storing a per-recording speaker-name map in the DB and auto-applying it on every transcript save would make speaker labels persistent and reusable.

---

## 5. Code Quality Improvements

**`_parse_recording_datetime` duplicated across controllers**
`DashboardController._parse_recording_datetime` and `RAGController._parse_recording_datetime` are byte-for-byte identical static methods. This logic should live in one place (e.g., a `utils.py` or on `DBRecording`) and be imported.

**`SystemPromptsRepository.get_all` silently filters out all non-English prompts**
```python
# SystemPromptsRepository.py
if lang_dir.name != "en":
    continue
```
The `system_prompts/it/` directory contains over twenty Italian prompts, but none of them appear in the prompt picker. The comment says "Only include English prompts" with no explanation. Either the filter should be removed (the README implies multilingual support) or the Italian folder should be deleted and the README updated.

**`depends.py` creates new service instances per request with no caching**
Every HTTP request calls `get_dashboard_controller()` which constructs a new `DashboardController`, a new `ClaudeSummarizationService`, a new `WhisperTranscriptionService`, a new `SystemPromptsRepository` (re-scans the directory), etc. Adding `@functools.lru_cache()` to the pure-configuration factories (`get_sqlite_db_repository`, `get_transcription_service`, etc.) would eliminate repeated object construction on every endpoint invocation.

**`get_config()` in `depends.py` is called but its result is unused**
```python
def get_dashboard_controller() -> DashboardController:
    _config = get_config()   # loads env into module-level dict
    return DashboardController(...)  # _config never referenced below
```
`_config` is assigned but never read; `get_config` exists solely for its side-effect of populating a module-level `config = {}` dict that is also never read. Both should be removed.

**`ActionItemController.sync_meeting_titles` performs a full table scan**
Noted in §2 as a performance issue; it also exposes a design smell: `get_recording_by_id` is called in multiple places but not implemented, forcing workarounds like loading all recordings.

**`_ensure_action_items_table` and `_ensure_calendar_tables` violate the Single Responsibility Principle**
Schema migrations are business logic mixed into every CRUD method. The standard pattern for SQLite schema evolution is to call migrations once at startup in a `migrate()` method, not lazily on every operation.

**Hardcoded personal data in `export_team_manager.py`**
The `ROLE`, `NONPERSON`, `ALIAS`, `DB`, `VAULT`, and `ME` constants contain real employee names, job titles, organizational relationships, and absolute filesystem paths. This file is committed to the repo. These should be loaded from a config file or environment variables to avoid leaking personal information.

**Missing tests for newly added flows**
`ActionItemController`, `CalendarController`, `RAGController`, `ICalSyncService`, `ClaudeSummarizationService`, `ClaudeTaskGenerationService`, and `DailyNotificationService` have zero test coverage. The bugs in §1 (`get_recording_by_id` missing, hardcoded `summary_id = 75`) are not caught because the happy path through task generation was never exercised in tests.

---

<details><summary>Files reviewed</summary>

- `.env.example`
- `README.md`
- `auto_commit.py`
- `export_team_manager.py`
- `migrate_action_items.py`
- `pyproject.toml`
- `pytest.ini`
- `requirements-dev.txt`
- `requirements.txt`
- `settings/db_init.sql`
- `src/__init__.py`
- `src/app/__init__.py`
- `src/app/api/__init__.py`
- `src/app/api/api.py`
- `src/app/api/endpoints/__init__.py`
- `src/app/api/endpoints/action_items.py`
- `src/app/api/endpoints/calendar.py`
- `src/app/api/endpoints/dashboard.py`
- `src/app/api/endpoints/knowledge.py`
- `src/app/api/endpoints/notifications.py`
- `src/app/api/endpoints/proactor.py`
- `src/app/depends.py`
- `src/app/router.py`
- `src/app/web/__init__.py`
- `src/app/web/dashboard.py`
- `src/app/web/knowledge.py`
- `src/controllers/ActionItemController.py`
- `src/controllers/CalendarController.py`
- `src/controllers/DashboardController.py`
- `src/controllers/ProactorController.py`
- `src/controllers/RAGController.py`
- `src/controllers/__init__.py`
- `src/main.py`
- `src/models/DBActionItem.py`
- `src/models/DBCalendarEvent.py`
- `src/models/DBDailyRecap.py`
- `src/models/DBRecording.py`
- `src/models/DBSharedCalendar.py`
- `src/models/DBSummary.py`
- `src/models/DBTask.py`
- `src/models/__init__.py`
- `src/models/dto/CreateActionItemDTO.py`
- `src/models/dto/CreateCalendarEventDTO.py`
- `src/models/dto/CreateManualActionItemDTO.py`
- `src/models/dto/DeleteRecordingRequestDTO.py`
- `src/models/dto/GenerateTasksRequestDTO.py`
- `src/models/dto/LinkRecordingEventDTO.py`
- `src/models/dto/MindMapRequestDTO.py`
- `src/models/dto/ProactorAnalyzeRequestDTO.py`
- `src/models/dto/PublishRequestDTO.py`
- `src/models/dto/RAGQueryRequestDTO.py`
- `src/models/dto/SharedCalendarDTO.py`
- `src/models/dto/SummarizeRequestDTO.py`
- `src/models/dto/TranscribeRequestDTO.py`
- `src/models/dto/UpdateActionItemDTO.py`
- `src/models/dto/UpdateCalendarEventDTO.py`
- `src/models/dto/UpdateRecordingRequestDTO.py`
- `src/models/dto/UpdateSummaryRequestDTO.py`
- `src/models/dto/UpdateTaskRequestDTO.py`
- `src/models/dto/UpdateTranscriptRequestDTO.py`
- `src/models/dto/__init__.py`
- `src/repositories/LocalRecordingsRepository.py`
- `src/repositories/SqliteDBRepository.py`
- `src/repositories/SystemPromptsRepository.py`
- `src/repositories/VectorStoreRepository.py`
- `src/repositories/__init__.py`
- `src/services/ClaudeSummarizationService.py`
- `src/services/ClaudeTaskGenerationService.py`
- `src/services/DailyNotificationService.py`
- `src/services/DailyRecapService.py`
- `src/services/EmailService.py`
- `src/services/ICalSyncService.py`
- `src/services/NotionService.py`
- `src/services/ObsidianService.py`
- `src/services/ProactorService.py`
- `src/services/RAGService.py`
- `src/services/SummarizationService.py`
- `src/services/TaskGenerationService.py`
- `src/services/TranscriptionService.py`
- `src/services/WhisperTranscriptionService.py`
- `src/services/__init__.py`
- `src/static/action_items.js`
- `src/static/app.js`
- `src/static/calendar.css`
- `src/static/calendar.js`
- `src/static/dashboard.css`
- `src/static/dashboard.js`
- `src/static/hidock-device.js`
- `src/static/knowledge.css`
- `src/static/knowledge.js`
- `src/static/proactor.css`
- `src/static/proactor.js`
- `src/templates/dashboard/action_items.html`
- `src/templates/dashboard/calendar.html`
- `src/templates/dashboard/home.html`
- `src/templates/dashboard/main_template.html`
- `src/templates/dashboard/proactor.html`
- `src/templates/knowledge/home.html`
- `start_autocommit.sh`
- `start_daily_notifications.sh`
- `status_autocommit.sh`
- `status_daily_notifications.sh`
- `stop_autocommit.sh`
- `stop_daily_notifications.sh`
- `system_prompts/en/General/AdaptiveSummary.txt`
- `system_prompts/en/General/CleanTranscript.txt`
- `system_prompts/en/General/ClearSummary.txt`
- `system_prompts/en/General/CompleteTranscript.txt`
- `system_prompts/en/General/DecisionsAndRisks.txt`
- `system_prompts/en/General/DefaultSummary.txt`
- `system_prompts/en/General/ExecutiveQuality.txt`
- `system_prompts/en/General/ExecutiveSummary.txt`
- `system_prompts/en/General/ExecutiveTLDR.txt`
- `system_prompts/en/General/JobInterview.txt`
- `system_prompts/en/General/QAMinutes.txt`
- `system_prompts/en/General/ReasoningSummary.txt`
- `system_prompts/en/Meeting/ActionTracker.txt`
- `system_prompts/en/Meeting/AdvancedStrategicMinutes.txt`
- `system_prompts/en/Meeting/ClientRecap.txt`
- `system_prompts/en/Meeting/DetailedSummary.txt`
- `system_prompts/en/Meeting/ITMinutes.txt`
- `system_prompts/en/Meeting/LightPostMortem.txt`
- `system_prompts/en/Meeting/MeetingNote.txt`
- `system_prompts/en/Meeting/MeetingNotes.txt`
- `system_prompts/en/Meeting/OperationalSummary.txt`
- `system_prompts/en/Meeting/RequirementsMinutes.txt`
- `system_prompts/en/Meeting/Secretary.txt`
- `system_prompts/en/Meeting/TeamMinutes.txt`
- `system_prompts/it/Generale/ColloquioLavoro.txt`
- `system_prompts/it/Generale/DecisioniERischi.txt`
- `system_prompts/it/Generale/RiepilogoRagionamento.txt`
- `system_prompts/it/Generale/Riunione.txt`
- `system_prompts/it/Generale/SintesiAdattiva.txt`
- `system_prompts/it/Generale/SintesiChiara.txt`
- `system_prompts/it/Generale/TLDRDirigenziale.txt`
- `system_prompts/it/Generale/TrascrizioneCompleta.txt`
- `system_prompts/it/Generale/VerbaleQ&A.txt`
- `system_prompts/it/IT&Engineering/PostMortemLeggero.txt`
- `system_prompts/it/IT&Engineering/VerbaleIT.txt`
- `system_prompts/it/IT&Engineering/VerbaleRequisiti.txt`
- `system_prompts/it/IT&Engineering/VerbaleTeam.txt`
- `system_prompts/it/Riunione/ActionTracker.txt`
- `system_prompts/it/Riunione/Nota.txt`
- `system_prompts/it/Riunione/RecapCliente.txt`
- `system_prompts/it/Riunione/RiepilogoDettagliato.txt`
- `system_prompts/it/Riunione/Segretario.txt`
- `system_prompts/it/Riunione/SintesiOperativa.txt`
- `system_prompts/it/Riunione/VerbaleStrategicoAvanzato.txt`
- `tests/integration/repositories/test_integration_LocalRecordingsRepository.py`
- `tests/integration/repositories/test_integration_SqliteDBRepository.py`
- `tests/unit/controllers/test_DashboardController.py`
- `tests/unit/models/test_DBRecording.py`
- `tests/unit/repositories/test_LocalRecordingsRepository.py`
- `tests/unit/repositories/test_SqliteDBRepository.py`
- `tests/unit/repositories/test_SystemPromptsRepository.py`
- `tests/unit/services/test_NotionService.py`
- `tests/unit/services/test_ProactorService.py`
- `tests/unit/services/test_SummarizationService.py`

</details>

*Generated automatically by weekly_code_review.py*
