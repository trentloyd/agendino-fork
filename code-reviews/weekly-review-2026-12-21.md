# Weekly Code Review — Agendino

**Date:** 2026-12-21  
**Model:** `claude-sonnet-4-6`  
**Files reviewed:** 158

> **Note:** some files were omitted from this review:
>
> - `src/static/style.css (too large: 354 KB)`

---

## 1. Potential Bugs & Issues

### Critical

**`get_recording_by_id` is called but never defined in `SqliteDBRepository`**
Every production code path that creates or converts an action item calls `self.db_repo.get_recording_by_id(...)` or `self._sqlite_db_repository.get_recording_by_id(...)`, but `SqliteDBRepository` only exposes `get_recordings()` and `get_recording_by_name()`. Affected callsites:
- `ActionItemController.create_action_item`, `create_manual_action_item`, `convert_task_to_action_item` (`src/controllers/ActionItemController.py`)
- `DashboardController._create_action_item_from_task`, `_extract_action_items_from_summary` (`src/controllers/DashboardController.py`)

All five raise `AttributeError` at runtime. The workaround visible in `sync_meeting_titles` (`recordings = self.db_repo.get_recordings(); recording = next(...)`) confirms awareness of the gap. The method simply needs to be added to the repository.

**Hardcoded `summary_id = 75` in `ActionItemController.create_manual_action_item`**
```python
# We know summary IDs 73, 74, 75 exist from our earlier check
summary_id = 75  # Use a known valid summary_id
```
Any database without a row whose `id` is exactly 75 in the `summary` table (fresh install, after deletes, CI environment) will fail with an `FOREIGN KEY constraint failed` error. The comment reads as developer debug scaffolding that was never cleaned up.

**Path traversal in audio file serving** (`src/app/api/endpoints/dashboard.py` → `get_audio`)
`name` is taken from the URL path and passed to `_bare_name`, which only strips known audio extensions. Segments like `../../settings/agendino.db` survive `_bare_name` unchanged and are then joined into a filesystem path via `get_path`. An attacker can read arbitrary files the web-server process can access.

### High

**Timezone silently discarded in iCal sync** (`src/services/ICalSyncService.py`, `_to_datetime_str`)
```python
return dt_val.strftime("%Y-%m-%d %H:%M:%S")
```
Timezone-aware `datetime` objects are silently localised to whatever timezone the server runs in before being formatted. For users whose iCal feeds use UTC or non-local timezones, all events appear at the wrong time.

**`WhisperTranscriptionService` model is reloaded on every request**
`depends.get_whisper_transcription_service()` creates a brand-new `WhisperTranscriptionService` on each FastAPI request injection. The model is stored on the instance (`self._model`), so the lazy-load guard never fires after the first request. Every transcription call reloads ~500 MB from disk.

**`_ensure_recording_columns` swallows all exceptions** (`src/repositories/SqliteDBRepository.py`)
```python
try:
    conn.execute("SELECT file_extension FROM recording LIMIT 1")
except Exception:
    conn.execute("ALTER TABLE recording ADD COLUMN ...")
```
Any error on the `SELECT` (corruption, locked DB, permission issue) silently triggers an `ALTER TABLE`. The guard should catch `sqlite3.OperationalError` specifically and inspect the message.

**`auto_commit.py` runs `git add -A`** including `settings/agendino.db` and any `.env` files not in `.gitignore`. If the repo is public or mirrored, API keys and all recorded transcripts are committed and pushed automatically.

**`_ensure_action_items_table` data migration is not atomic** (`src/repositories/SqliteDBRepository.py`)
The migration creates `action_items_new`, copies all rows, drops the original, then renames. If the `INSERT INTO action_items_new SELECT * FROM action_items` fails (e.g., column mismatch), the original table is gone. The whole block should be wrapped in an explicit transaction with a `ROLLBACK` on failure.

**Hardcoded `/opt/agendino/` paths in `DashboardController._sync_team_manager`**
```python
exporter = "/opt/agendino/export_team_manager.py"
...
with open("/opt/agendino/team_manager_sync.log", "a") as logf:
```
These absolute paths make the feature silently no-op on any non-production host.

---

## 2. Performance Improvements

**N+1 query in `get_recordings_status`** (`src/controllers/DashboardController.py`)
```python
"summary_count": len(self._sqlite_db_repository.get_summaries(bare_name)) if db_rec else 0,
```
This fires one `SELECT … JOIN` per recording. A single `GROUP BY recording_id` aggregate query could compute all counts in one round-trip and be added to `get_latest_summaries_map` or as a companion method.

**`_reconcile_orphan_files` runs on every dashboard load**
The file rename reconciliation (directory listing + DB query + potential `os.rename`) is called unconditionally from `get_recordings_status`, which is the primary polling endpoint for the dashboard. It should run at startup or be triggered lazily when a mismatch is first detected.

**`_ensure_action_items_table` and `_ensure_calendar_tables` called on every CRUD operation**
Every `create_action_item`, `get_all_action_items`, `archive_action_item`, etc. starts with a full schema-inspection query. These checks belong in `__init__` or `_initialize_db`, not in hot-path operations.

**New DB connection per operation in `SqliteDBRepository`**
Every method opens a connection, runs one statement, and closes it. A single request that calls `get_recordings`, `get_latest_summaries_map`, and several `get_summaries` opens five or more short-lived connections. A context-manager pattern or per-request connection would avoid the overhead.

**`get_recordings_for_day` does a full table scan** (`src/repositories/SqliteDBRepository.py`)
```python
rows = conn.execute("SELECT id, name, label, duration, recorded_at, transcript FROM recording").fetchall()
```
All recordings are loaded and filtered in Python. An index on `recorded_at` already exists (see `db_init.sql`) — the query should push the date filter into SQL using `WHERE recorded_at LIKE ? || '%'` or a range comparison.

**`_hydrate_latest_summary_fields` causes N additional queries inside `get_recordings`**
Each `DBRecording` row triggers a separate `SELECT … FROM summary WHERE recording_id = ?`. This should be a single `LEFT JOIN` or done in bulk the same way `get_latest_summaries_map` works.

---

## 3. Missing Error Handling

**`EmailService.send_daily_action_items` has no SMTP timeout**
```python
with smtplib.SMTP(self.smtp_server, self.smtp_port) as server:
    server.starttls()
    server.login(...)
    server.send_message(msg)
```
If the SMTP server is unreachable, this blocks indefinitely. `smtplib.SMTP` accepts a `timeout` parameter; a reasonable default (e.g., 30 s) should be passed.

**`ClaudeTaskGenerationService` doesn't use `json_repair`** (`src/services/ClaudeTaskGenerationService.py`)
On a `json.JSONDecodeError` the method returns `[]` silently, while the equivalent `ClaudeSummarizationService` applies `json_repair` as a second chance. Task generation on mildly malformed output fails without user feedback.

**`create_manual_action_item` FK violation is unhandled**
The hardcoded `summary_id = 75` will produce an `sqlite3.IntegrityError` on most databases. The endpoint returns HTTP 500 with an internal traceback rather than a user-friendly 400 error.

**`VectorStoreRepository._embed` has no retry logic** (`src/repositories/VectorStoreRepository.py`)
An embedding API failure propagates directly to the caller. Rate-limit errors from Gemini (429) are not retried; they silently abort `load_summaries` or `load_transcripts`.

**`DashboardController._sync_team_manager` launches an unmonitored subprocess**
The `Popen` call sets `start_new_session=True`, making the process completely detached. If `export_team_manager.py` hangs (e.g., vault is on a network drive), there is no timeout, no PID tracking, and no way to kill it short of `ps aux`.

**`export_team_manager.py` hardcodes preview recording IDs**
```python
for rid in (235, 227, 230):  # Alex, Heddy, Ariel — full modern structure
```
On any database that doesn't have these exact IDs, `preview` mode silently prints nothing. Missing IDs should raise a clear diagnostic.

**`_ensure_action_items_table` data migration uses `SELECT *`**
```python
INSERT INTO action_items_new SELECT * FROM action_items
```
If the column order of the new schema differs from the old, this silently puts data in the wrong columns. Column names should be listed explicitly.

---

## 4. New Feature Ideas

**1. Timestamp-based calendar event auto-linking**
When a recording is uploaded or synced, compare its `recorded_at` timestamp against calendar events for the same day. Any event whose time window contains the recording's start time should be surfaced as a suggested link (or auto-linked if unambiguous). This closes the manual linking step that the calendar view currently requires.

**2. Duplicate recording detection**
Before inserting a new upload, compute an MD5/SHA-256 of the audio bytes and store it in the `recording` table. On upload, reject or warn if the hash already exists. For near-duplicates (e.g., trimmed versions of the same meeting), the existing vector embeddings could be used to surface a similarity score when a new transcript is generated.

**3. Per-recording summary diff / change history**
The `summary` table already stores versioned summaries (`version` column). Add a diff view in the dashboard that shows what changed between version N and N+1 (using a simple line-diff). This makes the effect of re-summarising with a different prompt transparent and allows rollback.

**4. Scheduled auto-transcription with queue**
Add a background job queue (e.g., using `asyncio.Queue` or a lightweight task table in SQLite) that picks up local recordings that have no transcript yet and processes them automatically, respecting a user-configured rate limit for the cloud API. This removes the need to manually click "Transcribe" for each recording.

**5. Export summaries as a weekly/monthly digest**
Add an endpoint and optional email that compiles all summaries from a given week or month into a single narrative digest (similar to the daily recap for the calendar, but covering the full period). This would reuse the existing `DailyRecapService` / `SummarizationService` infrastructure with a date-range prompt.

---

## 5. Code Quality Improvements

**`get_recording_by_id` is a missing repository method used in five callsites**
The clean fix is adding it to `SqliteDBRepository` alongside `get_recording_by_name`. Until then, `sync_meeting_titles` works around it with a full-table scan (`get_recordings() + next()`), and the five `create_*` methods crash. The absence of this method from the test suite (`tests/unit/repositories/test_SqliteDBRepository.py`) confirms it was simply never written.

**`_parse_recording_datetime` is copy-pasted** between `DashboardController` (`src/controllers/DashboardController.py`) and `RAGController` (`src/controllers/RAGController.py`) with identical bodies. It belongs in a shared utility module (e.g., `src/utils/recording.py`).

**`get_config()` in `depends.py` is effectively dead code**
```python
def get_dashboard_controller() -> DashboardController:
    _config = get_config()   # assigned but never read
    return DashboardController(...)
```
The function populates a module-level `config` dict as a side effect and returns it, but the caller ignores the return value and nothing else reads `config`. The function should either be removed or replaced with explicit `os.getenv` calls.

**`action_items` table is absent from `db_init.sql`**
Every other table is defined in `settings/db_init.sql`, but `action_items` is created on-demand by `_ensure_action_items_table()`. This means fresh databases are created incomplete, the schema is duplicated (SQL in Python strings), and the migration logic runs on every hot-path CRUD call. The table definition and its migration belong in the SQL init file.

**`import re` inside a method body** (`src/controllers/DashboardController.py`, `_extract_action_items_from_summary`)
`re` is already imported at the top of `DashboardController.py`. The in-body import is a no-op overhead on every invocation and misleading to readers.

**No enum validation on `priority` / `status` string fields**
`UpdateActionItemDTO` and `CreateActionItemDTO` accept arbitrary strings for `priority` and `status`. Pydantic `Literal` or `Enum` types (`Literal["high", "medium", "low"]`) would catch bad values at the boundary rather than silently inserting them into the database and breaking client-side badge rendering.

**`EmailService` hardcodes a localhost URL in outgoing email** (`src/services/EmailService.py`)
```python
'<a href="http://127.0.0.1:8000/action-items">View in Dashboard</a>'
```
This link is broken for any server deployment. The base URL should come from configuration (`APP_BASE_URL` env var with a localhost default).

**`depends.py` creates new service instances on every request** with no singletons or caching. Services with expensive initialisation (`WhisperTranscriptionService` with its lazy model load, `VectorStoreRepository` which initialises ChromaDB) should be constructed once at startup (FastAPI lifespan events) and injected as shared state, not recreated per-request.

**Personal business data hardcoded in `export_team_manager.py`**
The `ROLE`, `NONPERSON`, `ALIAS`, and `GROUP_SUBSTR` dicts contain real employee names, job titles, and org-chart relationships. Configuration of this kind should live in a user-editable YAML/TOML file, not in committed source code.

**No test coverage for `ActionItemController`, `CalendarController`, `RAGController`, `EmailService`, or `DailyNotificationService`**
The unit test suite is focused on `DashboardController`, the repositories, `NotionService`, and `ProactorService`. The action-items flow—where the most critical runtime bugs exist—has zero test coverage. Adding even basic happy-path and error-path tests for `ActionItemController` would have caught the `get_recording_by_id` and hardcoded `summary_id` bugs immediately.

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
