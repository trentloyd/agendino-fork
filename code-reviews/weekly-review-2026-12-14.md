# Weekly Code Review — Agendino

**Date:** 2026-12-14  
**Model:** `claude-sonnet-4-6`  
**Files reviewed:** 158

> **Note:** some files were omitted from this review:
>
> - `src/static/style.css (too large: 354 KB)`

---

## 1. Potential Bugs & Issues

### Critical

**`NotionService.publish_summary` called with unknown `tasks` kwarg** (`src/controllers/DashboardController.py`, `publish_summary` method)
Every publish to Notion raises `TypeError: publish_summary() got an unexpected keyword argument 'tasks'` because `DashboardController` calls:
```python
result = svc.publish_summary(
    title=publish_title, summary_markdown=summary.summary,
    tags=tags, recording_name=summary.recording_name,
    tasks=tasks_list,   # <-- not in NotionService.publish_summary signature
)
```
but `NotionService.publish_summary` (`src/services/NotionService.py`) defines only four parameters: `title`, `summary_markdown`, `tags`, `recording_name`. Notion publishing is completely broken.

**Hardcoded `summary_id = 75` in `create_manual_action_item`** (`src/controllers/ActionItemController.py`)
```python
summary_id = 75  # Use a known valid summary_id
```
This hardcoded value will cause a foreign-key constraint violation for any user whose database does not contain a summary with `id=75`. Manual action item creation will fail silently for virtually all deployments other than the original developer's machine.

**XSS in HTML email** (`src/services/EmailService.py`, `_format_action_item_html`)
User-controlled fields are interpolated directly into HTML without escaping:
```python
return f"""<div class="item-title">{item['title']}</div>
           <div class="item-meta">... {item['meeting_title']} ...</div>
           {description}"""
```
An action item whose title contains `<script>...</script>` will execute in the recipient's email client.

**All Italian system prompts silently inaccessible** (`src/repositories/SystemPromptsRepository.py`, `get_all`)
```python
if lang_dir.name != "en":
    continue
```
Despite the README, `system_prompts/it/` hierarchy, and prompt files all existing, the UI will never surface a single Italian prompt. Users who create new `.txt` files under `it/` will see no effect.

### High

**`_sync_team_manager` hardcodes `/opt/agendino/`** (`src/controllers/DashboardController.py`)
```python
exporter = "/opt/agendino/export_team_manager.py"
...
with open("/opt/agendino/team_manager_sync.log", "a") as logf:
```
Any deployment that isn't at `/opt/agendino` will get a `FileNotFoundError` on every summarization. The exception is caught but the full sync silently fails.

**Race condition in `_next_summary_version`** (`src/repositories/SqliteDBRepository.py`)
`_next_summary_version` reads `MAX(version)` and returns `max+1` without holding a transaction lock. Two concurrent summarizations of the same recording can receive the same version number, hitting the `UNIQUE(recording_id, version)` constraint and surfacing a 500 error to the user.

**`TranscriptionService` never deletes uploaded Gemini files** (`src/services/TranscriptionService.py`)
Every call to `transcribe()` uploads the audio via `self._client.files.upload()` but never calls the corresponding delete API. Files accumulate in the user's Gemini project indefinitely, eventually exhausting storage quota.

**Path traversal on audio file serving** (`src/app/api/endpoints/dashboard.py`, `get_audio`)
`name` is taken directly from the URL path and fed into `get_audio_file_path` → `_resolve_local_filename` → `LocalRecordingsRepository.get_path`. `_bare_name` strips audio extensions but does not sanitize `../` sequences. A crafted request like `GET /api/dashboard/audio/../../settings/agendino.db` could expose arbitrary files.

### Medium

**Bare `except:` swallows `KeyboardInterrupt` and `SystemExit`** (`src/controllers/DashboardController.py`, `_extract_action_items_from_summary`)
```python
except:
    pass
```
Using a bare `except:` clause catches everything including signals that should terminate the process.

**`renameMeetingTitle` sends user data as a query string parameter** (`src/static/action_items.js`)
```javascript
fetch(`/api/recordings/${recordingId}/sync-meeting-title?meeting_title=${encodeURIComponent(newTitle)}`, { method: 'POST' })
```
Meeting titles can exceed URL length limits and are logged in server access logs. The endpoint (`src/app/api/endpoints/action_items.py`) defines `meeting_title: str = None` as a query parameter, confirming the design, but data should be sent in the POST body.

**ICalSyncService silently drops timezone information** (`src/services/ICalSyncService.py`, `_to_datetime_str`)
```python
if isinstance(dt_val, datetime):
    return dt_val.strftime("%Y-%m-%d %H:%M:%S")
```
UTC events from Google/Outlook are stored as naïve local times, so a 3 PM UTC event displays as 3 PM regardless of the server's timezone.

---

## 2. Performance Improvements

**N+1 query for `summary_count` on every dashboard load** (`src/controllers/DashboardController.py`, `get_recordings_status`)
```python
"summary_count": len(self._sqlite_db_repository.get_summaries(bare_name)) if db_rec else 0,
```
For *n* recordings, this fires *n* separate `SELECT … FROM summary WHERE r.name = ?` queries. Since `get_latest_summaries_map` is already called earlier in the same method, the count should come from a single aggregation query (`SELECT recording_id, COUNT(*) … GROUP BY recording_id`) or be folded into that existing map.

**`_ensure_action_items_table` and `_ensure_calendar_tables` run DDL on every CRUD call** (`src/repositories/SqliteDBRepository.py`)
Both methods are called at the start of every `create_action_item`, `get_all_action_items`, `insert_calendar_event`, etc., each time opening a new connection and running `CREATE TABLE IF NOT EXISTS`. This guard should be executed once during `__init__` via `_ensure_recording_columns` (which already exists as a pattern).

**New ChromaDB `PersistentClient` created on every knowledge-base request** (`src/app/depends.py`, `get_vector_store_repository`)
`VectorStoreRepository.__init__` calls `chromadb.PersistentClient(path=persist_path)` which opens (and may compact) the on-disk index. This runs for every `/api/knowledge/*` request because FastAPI dependency injection is not cached. The repository (and other heavyweight services like `ClaudeSummarizationService`) should be singletons, e.g. via `functools.lru_cache`.

**`get_recordings` makes one extra query per recording for summary hydration** (`src/repositories/SqliteDBRepository.py`, `get_recordings`)
`_hydrate_latest_summary_fields` is called in a loop, issuing one `SELECT … ORDER BY version DESC LIMIT 1` per recording. This should be a single JOIN using the same window-function pattern already used in `get_latest_summaries_map`.

**`_reconcile_orphan_files` runs on every dashboard refresh** (`src/controllers/DashboardController.py`)
This method lists the entire local recordings directory and all DB rows on every call to `get_recordings_status`. Its filesystem-renames are rarely needed. Consider running it only at startup or on an explicit admin trigger.

**`load_transcripts` uses naïve character-based chunking** (`src/controllers/RAGController.py`)
```python
chunks = [transcript_text[i:i+4000] for i in range(0, len(transcript_text), 3000)]
transcript_text = chunks[0]
if len(chunks) > 1:
    transcript_text += "..." + chunks[1][:1000]
```
Only the first ~5 kB of a transcript is indexed; the rest is thrown away. A proper overlap-based chunker would significantly improve retrieval quality for long recordings.

---

## 3. Missing Error Handling

**`SqliteDBRepository._initialize_db` has no `try/finally`** (`src/repositories/SqliteDBRepository.py`)
If `conn.executescript(sql)` raises (malformed SQL, locked file), `conn.close()` is never called, leaking the connection handle.

**`DashboardController._sync_team_manager` opens a log file without protection** (`src/controllers/DashboardController.py`)
```python
with open("/opt/agendino/team_manager_sync.log", "a") as logf:
    subprocess.Popen(["/bin/bash", "-c", cmd], stdout=logf, stderr=logf, ...)
```
If the directory doesn't exist the `open()` raises `FileNotFoundError` before `subprocess.Popen` is reached. The outer `except Exception as e` catches it but only logs at `ERROR` level—the caller (summarize endpoint) has no idea the sync failed.

**`create_manual_action_item` raises `ValueError` without converting to HTTP 400** (`src/controllers/ActionItemController.py`)
If `recording_id` is supplied but not found, or no recordings exist at all, a plain `ValueError` propagates to FastAPI, which returns a 500 instead of a 400/404. The endpoint at `src/app/api/endpoints/action_items.py` has no `try/except`.

**`ClaudeTaskGenerationService.generate_tasks` silently drops all tasks on JSON parse failure** (`src/services/ClaudeTaskGenerationService.py`)
```python
except json.JSONDecodeError as e:
    logger.error(...)
    return []
```
The caller (`DashboardController.generate_tasks`) checks `if not raw_tasks: return {"ok": False, "error": "AI returned no tasks"}`, but this is indistinguishable from a legitimately empty task list—the user sees a misleading "AI returned no tasks" error when Claude actually produced output that was malformed.

**`TranscriptionService.transcribe` has no retry on transient Gemini errors** (`src/services/TranscriptionService.py`)
A single network glitch or 429 rate-limit response from the Gemini upload or generation API causes the entire transcription to fail with no retry. For large audio files this represents significant wasted work.

**`ICalSyncService.fetch_and_parse` does not set a connect timeout, only a read timeout** (`src/services/ICalSyncService.py`)
```python
response = httpx.get(ical_url, timeout=self._timeout, follow_redirects=True)
```
`httpx`'s `timeout` kwarg sets an overall timeout but not a per-phase timeout. A server that accepts the TCP connection but never sends data can hang the sync indefinitely (or until the OS TCP keepalive fires).

**`auto_commit.py` log rotation breaks the existing `FileHandler`** (`auto_commit.py`, `rotate_log_if_needed`)
```python
log_file.rename(backup_name)
logger.info(f"Log file rotated to {backup_name}")
```
After renaming, the `FileHandler` still holds the old file descriptor. Subsequent log writes go to the renamed file, not to the new `auto_commit.log`. The log effectively disappears after the first rotation.

---

## 4. New Feature Ideas

**1. Batch transcription and summarization**
The UI only allows processing one recording at a time. A "Process All" queue with progress reporting would let users walk away after uploading a batch of recordings. The backend already handles individual jobs; a simple task queue (even an in-memory asyncio queue) would suffice.

**2. Full-text keyword search across transcripts**
The knowledge base uses semantic (vector) search, which is powerful but misses exact names, ticket numbers, or quoted phrases. Adding SQLite FTS5 (`CREATE VIRTUAL TABLE transcript_fts USING fts5(...)`) on the `recording.transcript` column would provide instant, zero-dependency exact search alongside the existing RAG.

**3. Automated calendar-event ↔ recording linking**
When a recording is uploaded with a name matching the date pattern (`YYYY-MM-DD …`) and a calendar event exists on that date, the system could automatically propose (or confirm) a link between them. The infra already exists (`link_recording_to_event`); this would remove the manual step of dragging recordings onto events in the calendar view.

**4. Per-user authentication and workspaces**
Currently there is no login—anyone with network access to the FastAPI server can read and modify all data. Adding OAuth2/OIDC (or even simple API-key authentication via FastAPI's `Security` dependency) would make the tool safely deployable in team environments.

**5. Export / portable archive of recordings + summaries**
There is no way to back up or migrate processed data. A one-click ZIP export containing audio files, transcripts, summaries, and an `agendino.json` manifest (suitable for reimport) would protect users from data loss and allow migrating between machines without manual database copying.

---

## 5. Code Quality Improvements

**`get_config()` in `depends.py` is effectively dead code** (`src/app/depends.py`)
```python
config = {}
def get_config():
    items = os.environ.items()
    for item in items:
        config[item[0]] = item[1]
    return config
```
The module-level `config` dict is populated by `get_config()` inside `get_dashboard_controller()` but the return value is assigned to `_config` and then never used. All service constructors call `os.getenv` directly. `get_config` and the `config` dict can be deleted entirely.

**New service instances created on every HTTP request** (`src/app/depends.py`)
Every endpoint dependency like `get_dashboard_controller()` creates new `ClaudeSummarizationService`, `WhisperTranscriptionService`, `VectorStoreRepository`, etc. on every call. These should be decorated with `@functools.lru_cache` (or declared as FastAPI `Depends` with `use_cache=True`) so the Whisper model, ChromaDB client, and Anthropic client are initialized once at startup.

**`_ensure_action_items_table` schema migration embeds schema definition in Python and not in `db_init.sql`** (`src/repositories/SqliteDBRepository.py`)
The `action_items` table is defined entirely in `_ensure_action_items_table`, which is a 60-line Python method. Meanwhile `db_init.sql` defines the canonical schema for all other tables. This split means `action_items` is not created when a fresh database is initialized from `db_init.sql`, and the migration logic (drop-and-recreate) will silently lose data if `archived` or other rows are present but columns differ.

**Inconsistent controller error reporting — mix of `{"ok": False}` dicts and unhandled exceptions** (`src/controllers/`)
`DashboardController` returns `{"ok": False, "error": "..."}` for missing recordings, but `ActionItemController` raises bare `ValueError`. `CalendarController` returns `{"ok": False}` dicts. The API layer inconsistently converts these; some raise `HTTPException`, some return the dict as-is. A project-wide convention (e.g., controllers always return dicts; endpoints always translate falsy `ok` to the appropriate HTTP status code) would simplify error handling.

**`export_team_manager.py` encodes personal business data** (`export_team_manager.py`)
The `ROLE` dict (40+ entries of real names, job titles, and reporting relationships), `ME = "Trent"`, the hardcoded DB path, and vault path make this script non-functional for any other user. These should be driven by configuration or environment variables rather than being committed to the repository.

**`migrate_action_items.py` opens a raw SQLite connection bypassing the repository** (`migrate_action_items.py`)
```python
conn = sqlite3.connect(os.path.join(os.path.dirname(__file__), "settings/agendino.db"))
```
This hardcodes the DB file path, ignores `DATABASE_NAME` env var, and bypasses all abstraction layers and migration guards in `SqliteDBRepository`. It also uses `from_dict(dict(summary_row))` where `DBSummary.from_dict` expects a `recording_name` key that is not present in the raw `summary` table row without the join alias.

**Missing test coverage for critical paths**
- `ActionItemController.create_manual_action_item` (the hardcoded `summary_id = 75` bug is untested)
- `NotionService.publish_summary` (the `tasks` kwarg breakage is untested)
- `SqliteDBRepository` action-item CRUD methods
- `ICalSyncService.fetch_and_parse` (no unit tests at all)

The existing test suite covers `DashboardController`, `NotionService`, `ProactorService`, and repositories well, but the action-items and calendar subsystems are entirely absent from tests.

**Duplicated `_parse_recording_datetime` static method** (`src/controllers/DashboardController.py` and `src/controllers/RAGController.py`)
Both controllers define an identical `@staticmethod _parse_recording_datetime(bare_name)`. This should be extracted to a shared utility module (e.g., `src/utils/recording_name.py`) and imported by both.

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
