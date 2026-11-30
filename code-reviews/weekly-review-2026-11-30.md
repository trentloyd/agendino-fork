# Weekly Code Review — Agendino

**Date:** 2026-11-30  
**Model:** `claude-sonnet-4-6`  
**Files reviewed:** 158

> **Note:** some files were omitted from this review:
>
> - `src/static/style.css (too large: 354 KB)`

---

## 1. Potential Bugs & Issues

### Critical

**Hardcoded `summary_id = 75` in `create_manual_action_item`** (`src/controllers/ActionItemController.py`, ~line 83)
```python
summary_id = 75  # Use a known valid summary_id
```
This is a foreign-key constraint value that exists only in the developer's local database. On any other installation, `create_action_item` will immediately raise an SQLite integrity error when inserting the new row. The comment even says "We know summary IDs 73, 74, 75 exist from our earlier check" — this is the developer's DB state embedded in production code. Manual action item creation is effectively broken for all users except one.

**Route shadowing: `GET /action-items/status/{status}` is unreachable** (`src/app/api/endpoints/action_items.py`)
FastAPI matches routes in registration order. The generic `GET /action-items/{action_item_id}` is declared before `GET /action-items/status/{status}`. A request to `GET /action-items/status/pending` will be captured by the first route with `action_item_id = "status"`, which then fails Pydantic's `int` coercion and returns a 422. The status filter endpoint is dead code.

**`tasks_list` passed to `NotionService.publish_summary` which does not accept it** (`src/controllers/DashboardController.py`)
```python
result = svc.publish_summary(
    title=publish_title,
    summary_markdown=summary.summary,
    tags=tags,
    recording_name=summary.recording_name,
    tasks=tasks_list,       # ← not in NotionService signature
)
```
`NotionService.publish_summary` signature has no `tasks` parameter. This raises `TypeError` for every Notion publish. It is swallowed by the outer `except Exception`, so callers receive `{"ok": False, "error": "Publish failed: ..."}` with no hint why. Obsidian publishing works because `ObsidianService.publish_summary` does accept `tasks`.

**ICalSyncService silently drops timezone information** (`src/services/ICalSyncService.py`, `_to_datetime_str`)
```python
if isinstance(dt_val, datetime):
    return dt_val.strftime("%Y-%m-%d %H:%M:%S")   # drops tzinfo
```
A UTC 14:00 event and a Europe/Paris 14:00 event are both stored as `14:00:00`. All synced calendar events from non-local timezones will display at wrong local times.

### High

**Non-atomic schema migration in `_ensure_action_items_table`** (`src/repositories/SqliteDBRepository.py`)
The migration reads the existing schema, creates a new table, copies data, drops the old table, and renames — all across multiple separate `conn.execute` calls without a transaction. Under FastAPI's async workers, two concurrent requests hitting this code path simultaneously could corrupt the table or raise "table already exists" errors.

**`_sync_team_manager` hardcodes `/opt/agendino/`** (`src/controllers/DashboardController.py`)
```python
exporter = "/opt/agendino/export_team_manager.py"
...
with open("/opt/agendino/team_manager_sync.log", "a") as logf:
```
The `os.path.exists(exporter)` check silently skips the sync on any machine not installed at that exact path, including all developer workstations. The feature silently does nothing everywhere except one deployment.

**`WhisperTranscriptionService` model is re-loaded on every transcription request** (`src/app/depends.py`)
`get_whisper_transcription_service()` creates a brand-new instance on every HTTP request. The `_model = None` lazy-load guard on the new instance means the ≥500 MB model is re-downloaded and re-initialized from disk on every call. The lazy load only helps within a single request's lifetime.

**Bare `except:` swallows `KeyboardInterrupt` and `SystemExit`** (`src/controllers/DashboardController.py`, `_extract_action_items_from_summary`)
```python
except:
    pass
```
Should be `except Exception`.

### Medium

**Personal data hardcoded in `export_team_manager.py`**
`ME = "Trent"`, `VAULT = "/home/git/obsidian-working"`, `DB = "/opt/agendino/settings/agendino.db"`, and the full `ROLE` dict (real names, titles, relationships including `"Frank": # Frank = interview candidate`) are committed to source. This is a privacy issue if the repo is public and makes the tool non-reusable without manual editing.

**`auto_commit.py` hardcodes `BRANCH = 'master'`**
Pushes silently fail on any repository using `main` or other branch names.

---

## 2. Performance Improvements

**N+1 queries on every dashboard page load** (`src/controllers/DashboardController.py`, `get_recordings_status`)
```python
"summary_count": len(self._sqlite_db_repository.get_summaries(bare_name)) if db_rec else 0,
```
For each recording, this fires a separate `JOIN` query to count summaries. Combined with `get_recordings()` already running `_hydrate_latest_summary_fields` per recording (another N queries), a 100-recording library triggers ~300 DB round-trips per page load. Both should be replaced by a single aggregating query:
```sql
SELECT recording_id, COUNT(*) AS cnt FROM summary GROUP BY recording_id
```

**`_ensure_action_items_table` and `_ensure_calendar_tables` are called on every DB operation**
Every method in `SqliteDBRepository` that touches action items calls `_ensure_action_items_table()`, which itself executes `SELECT sql FROM sqlite_master ...`. With a high-traffic dashboard this adds an extra round-trip to every action item read/write. These checks should run once at `__init__` time alongside `_ensure_recording_columns`.

**`VectorStoreRepository` creates a new `PersistentClient` on every request** (`src/app/depends.py`)
`get_vector_store_repository()` calls `chromadb.PersistentClient(path=...)` per request. ChromaDB opens/reads the HNSW index from disk each time. This should be a module-level singleton.

**`get_recordings_status` calls `len(get_summaries(bare_name))` even when `get_latest_summaries_map()` already has the data**
`latest_summaries = self._sqlite_db_repository.get_latest_summaries_map()` is already fetched. The count query is redundant — a summary map keyed by recording name can supply version counts without extra queries.

**`RAGController.load_transcripts` truncates long transcripts in-process** (`src/controllers/RAGController.py`)
```python
chunks = [transcript_text[i:i+4000] for i in range(0, len(transcript_text), 3000)]
transcript_text = chunks[0]
if len(chunks) > 1:
    transcript_text += "..." + chunks[1][:1000]
```
The overlap-based chunking is computed but then only the first 5000 chars are used. The subsequent chunks are discarded, defeating the purpose. Proper chunking (e.g., via ChromaDB's native chunking or LangChain's `RecursiveCharacterTextSplitter`) would make deep search useful for long transcripts.

---

## 3. Missing Error Handling

**No file size limit on `upload_recording`** (`src/app/api/endpoints/dashboard.py`)
```python
file_data = await file.read()
```
The entire file is read into memory with no size cap. Uploading a 1 GB WAV file would exhaust server memory. FastAPI supports `UploadFile` size validation via a dependency or middleware that should be added.

**`TranscriptionService.transcribe` never deletes the uploaded Gemini file** (`src/services/TranscriptionService.py`)
```python
uploaded = self._client.files.upload(file=path, ...)
response = self._client.models.generate_content(...)
return response.text
```
The uploaded file remains in Gemini's file storage indefinitely. With heavy use this will hit the Gemini Files API quota. `self._client.files.delete(uploaded.name)` should be called in a `finally` block.

**`_sync_team_manager` subprocess has no timeout** (`src/controllers/DashboardController.py`)
`subprocess.Popen` is fire-and-forget with no timeout. If the exporter script or git commit hangs, the subprocess is never cleaned up.

**`create_manual_action_item` with hardcoded `summary_id = 75` has no error boundary** (`src/controllers/ActionItemController.py`)
If the FK violation occurs it propagates as an unhandled `sqlite3.IntegrityError`, which FastAPI converts to a 500. There is no user-readable error message.

**`save_notion_url` creates a spurious empty summary record** (`src/repositories/SqliteDBRepository.py`)
```python
conn.execute(
    "INSERT INTO summary (recording_id, version, ..., notion_url) VALUES (?, ?, ?, ?, ?, ?, ?)",
    (int(recording["id"]), version, "", "", "", None, url),
)
```
When called by name for a recording with no summaries, it inserts a row with an empty `summary` body. This pollutes `get_latest_summaries_map()` and can cause the RAG system to index empty documents.

**`DailyNotificationService` scheduler swallows exceptions inside `_send_daily_notification`** (`src/services/DailyNotificationService.py`)
The outer `while self.running` loop has a catch for `asyncio.CancelledError` and `Exception`, but failures inside `_send_daily_notification` are only logged — the scheduler continues running even if the email infrastructure is permanently broken (e.g., wrong password). There is no dead-letter or alerting mechanism.

**`auto_commit.py` log rotation creates a new file but the old `FileHandler` still points to the renamed path** (`auto_commit.py`, `rotate_log_if_needed`)
After renaming `auto_commit.log`, the `logging.FileHandler` opened at startup still writes to the original path (the renamed backup). Python's `logging` module keeps a file descriptor open; rotation must call `handler.close()` and re-add a new handler, or use `RotatingFileHandler` from the start.

---

## 4. New Feature Ideas

**1. Configurable Team Manager (externalize `export_team_manager.py`)**
The script currently requires hardcoding personal names, roles, and vault paths. A YAML/JSON config file (e.g., `team_manager_config.yaml`) with vault path, `ME` name, and roster would make the feature usable by anyone without touching source code. The existing dashboard could expose a UI to manage this config.

**2. Recording deduplication and merge UI**
The `_reconcile_orphan_files` method in `DashboardController` silently renames files. Users have no visibility into what happened. A dedicated "Orphaned Files" panel showing unmatched local files and DB records with options to merge, rename, or delete them would prevent confusion when recordings appear as split rows.

**3. Persistent speaker name mappings per recording**
The transcript modal allows renaming "Speaker 1" → "Alice" but this is lost on page refresh. A `speaker_mapping` column in the `recording` table (JSON dict) with an endpoint to save/load it would let users build accurate speaker-labeled transcripts without redoing renames each time, and feed those names into action item assignment.

**4. Scheduled background transcription/summarization queue**
Currently users must manually click Transcribe → Summarize for each file. A lightweight background task queue (FastAPI lifespan event + asyncio.Queue) that processes newly synced recordings in order, with status visible in the UI, would transform the workflow from manual to automatic — especially valuable after a bulk sync.

**5. Export recordings index to CSV/Markdown**
A `GET /api/dashboard/recordings/export` endpoint returning all recordings with their transcripts, summaries, tags, and action items in CSV or a zip of Markdown files would satisfy backup, audit, and portability needs. The existing Obsidian export covers individual summaries but not bulk metadata export.

---

## 5. Code Quality Improvements

**`depends.py` creates expensive objects per-request rather than as singletons**
Every FastAPI request calling `get_dashboard_controller()` creates fresh instances of `SqliteDBRepository`, `LocalRecordingsRepository`, `ClaudeSummarizationService`, `WhisperTranscriptionService`, and all other services. These should be module-level singletons or use `functools.lru_cache` / FastAPI's `@lru_cache` pattern:
```python
@lru_cache(maxsize=1)
def get_sqlite_db_repository() -> SqliteDBRepository:
    ...
```
This is especially critical for `WhisperTranscriptionService` (model re-load) and `VectorStoreRepository` (ChromaDB client init).

**`_parse_recording_datetime` is duplicated verbatim** in `DashboardController` and `RAGController`. It should live once, ideally as a module-level utility function in a `utils.py` file.

**`get_summary` in `DashboardController` is a dead legacy wrapper** that delegates to `get_summaries` with extra complexity:
```python
def get_summary(self, name: str) -> dict:
    bare_name = self._bare_name(name)
    db_rec = self._sqlite_db_repository.get_recording_by_name(bare_name)
    if db_rec and db_rec.summary:
        ...
    result = self.get_summaries(name)
    ...
```
No code path in the API layer calls this method (the endpoint `get_summary_legacy` calls `get_summaries` directly). The method should be removed to avoid confusion.

**No input validation on `status` and `priority` values in action item endpoints**
`get_action_items_by_status(status: str)` accepts any string. `CreateActionItemDTO.priority` defaults to `"medium"` but accepts any string. `UpdateActionItemDTO` has optional unvalidated `status` and `priority`. These should use `Literal["pending", "in_progress", "completed"]` / `Literal["low", "medium", "high"]` Pydantic types to return 422 instead of silently storing invalid values in the DB.

**`ActionItemController.create_manual_action_item` duplicates recording-lookup logic** that also exists in `create_action_item` and `convert_task_to_action_item`. All three share the same pattern of `get_recording_by_name → get_summary_by_id → build DBActionItem → create_action_item`. This should be a private `_build_action_item_from_task` helper.

**Test coverage is narrow and misses all controllers except `DashboardController`**
`ActionItemController`, `RAGController`, `CalendarController`, and all service classes except `NotionService`, `SummarizationService`, and `ProactorService` have zero unit test coverage. The `migrate_action_items.py` migration script has no tests at all despite touching every recording in the DB. The integration tests in `tests/integration/` are minimal stubs that call `get_all()` and print the result with no assertions.

**`DashboardController` is overloaded with 15+ distinct responsibilities**
It handles USB sync, file upload, transcription (two engines), summarization, task generation, action item extraction, publishing (Notion/Obsidian), Team Manager export, and recording metadata management. These naturally split into `TranscriptionController`, `SummarizationController`, `PublishingController`, and `RecordingController`, which would make each testable and maintainable in isolation.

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
