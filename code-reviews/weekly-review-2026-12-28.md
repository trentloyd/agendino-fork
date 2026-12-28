# Weekly Code Review — Agendino

**Date:** 2026-12-28  
**Model:** `claude-sonnet-4-6`  
**Files reviewed:** 158

> **Note:** some files were omitted from this review:
>
> - `src/static/style.css (too large: 354 KB)`

---

## 1. Potential Bugs & Issues

### Critical

**`get_recording_by_id` missing from `SqliteDBRepository`** (affects `src/controllers/ActionItemController.py` and `src/controllers/DashboardController.py`)

`ActionItemController.create_action_item`, `create_manual_action_item`, and `convert_task_to_action_item` all call `self.db_repo.get_recording_by_id(summary.recording_id)`. `DashboardController._create_action_item_from_task` calls `self._sqlite_db_repository.get_recording_by_id(summary.recording_id)`. `SqliteDBRepository` only has `get_recording_by_name`; there is no `get_recording_by_id` method. Every action-item creation flow from a task will throw `AttributeError` at runtime. This is the most severe defect in the codebase.

**Hardcoded `summary_id = 75` in `ActionItemController.create_manual_action_item`** (`src/controllers/ActionItemController.py`)

```python
# We know summary IDs 73, 74, 75 exist from our earlier check
summary_id = 75  # Use a known valid summary_id
```

This foreign-key workaround is coupled to one developer's database state. Any other install—or the same install after a DB reset—will violate the `summary_id` FK constraint and fail with an integrity error. The constraint itself should either be dropped for manual items or the code should query for a valid summary ID dynamically.

**`NotionService.publish_summary` called with an unexpected `tasks` keyword argument** (`src/controllers/DashboardController.py`)

```python
result = svc.publish_summary(
    title=publish_title,
    summary_markdown=summary.summary,
    tags=tags,
    recording_name=summary.recording_name,
    tasks=tasks_list,       # ← only ObsidianService accepts this
)
```

`NotionService.publish_summary` signature has no `tasks` parameter and no `**kwargs`. Passing `tasks=` raises `TypeError`, which is swallowed by the outer `except Exception` and surfaces to the user as `"Publish failed: ... unexpected keyword argument 'tasks'"`. Notion publishing is silently broken.

**Path-traversal in `SystemPromptsRepository.get_prompt_content`** (`src/repositories/SystemPromptsRepository.py`)

```python
prompt_path = self._prompts_dir / f"{prompt_id}.txt"
if not prompt_path.exists():
    return None
return prompt_path.read_text(encoding="utf-8")
```

`prompt_id` comes from an API request parameter. A value like `../../../etc/passwd` constructs a path outside `_prompts_dir`. There is no check that the resolved path is a child of `_prompts_dir`.

**Hardcoded `/opt/agendino/` paths in `DashboardController._sync_team_manager`** (`src/controllers/DashboardController.py`)

```python
exporter = "/opt/agendino/export_team_manager.py"
...
with open("/opt/agendino/team_manager_sync.log", "a") as logf:
```

Both the exporter script and the log file are hardcoded to `/opt/agendino/`. On a development machine or any non-standard install, `_sync_team_manager` silently does nothing (the `if not os.path.exists(exporter): return` guard) or fails to open the log. The path should come from configuration.

**ICalSyncService silently drops timezone information** (`src/services/ICalSyncService.py`)

```python
# Strip timezone info for naive storage
return dt_val.strftime("%Y-%m-%d %H:%M:%S")
```

Timezone-aware datetimes are truncated without first converting to a canonical timezone (e.g., UTC). Calendar events from non-local timezones will be stored and displayed with incorrect times.

### Medium

**`_ensure_action_items_table` schema migration race condition** (`src/repositories/SqliteDBRepository.py`)

The method checks for the old schema (`task_id INTEGER NOT NULL`) and runs a CREATE/INSERT/DROP/RENAME migration sequence. Because this is called on every single action-item DB operation, two concurrent requests on a first-run database can both enter the migration branch simultaneously and collide on `CREATE TABLE action_items_new`, leaving the table in a corrupt state.

**`auto_commit.py` commits the entire repository without an ignore filter**

`subprocess.run(['git', 'add', '-A'], ...)` stages everything, including `agendino.db` (with all meeting transcripts and summaries), and potentially a `.env` file if `.gitignore` is incomplete.

---

## 2. Performance Improvements

**`_ensure_action_items_table` and `_ensure_calendar_tables` called on every DB operation** (`src/repositories/SqliteDBRepository.py`)

Every method that touches action items calls `self._ensure_action_items_table()`, which queries `sqlite_master` and may execute DDL. For a request that creates 10 action items, this runs 10 schema-check queries. Both methods should run once at startup (e.g., in `__init__`).

**N+1 query in `get_recordings_status`** (`src/controllers/DashboardController.py`)

```python
"summary_count": len(self._sqlite_db_repository.get_summaries(bare_name)) if db_rec else 0,
```

For each of *N* recordings in the dashboard, `get_summaries` issues a separate `SELECT … JOIN …` query. With 100 recordings this is 100 extra round-trips. A `COUNT(*) GROUP BY recording_id` subquery in the main fetch would eliminate all of them.

**New service instances created per request in `depends.py`**

Every FastAPI request instantiates a new `SqliteDBRepository`, `LocalRecordingsRepository`, `ClaudeSummarizationService`, `WhisperTranscriptionService`, etc. `WhisperTranscriptionService` lazy-loads a ~500 MB model on first use; if a new instance is ever created after the first, the model is loaded again. All the dependency functions in `depends.py` should use `@lru_cache()` or FastAPI `Depends` with `use_cache=True` (the default) to scope singletons to the app lifetime.

**`ActionItemController.sync_meeting_titles` loads all recordings to find one** (`src/controllers/ActionItemController.py`)

```python
recordings = self.db_repo.get_recordings()
recording = next((r for r in recordings if r.id == recording_id), None)
```

This fetches every recording row just to find one by integer ID. The fix is adding `get_recording_by_id` to the repository (which is already needed to fix the AttributeError above).

**`get_recordings_status` calls `_reconcile_orphan_files` on every dashboard load** (`src/controllers/DashboardController.py`)

The reconciliation lists all local files and all DB rows, normalizes both sides, and may rename files. This is a potentially slow filesystem operation triggered on every page refresh. It should run only when a sync or upload occurs, or on a background schedule.

---

## 3. Missing Error Handling

**`ObsidianService.publish_summary` runs subprocess with no timeout** (`src/services/ObsidianService.py`)

```python
result = subprocess.run(
    ['/bin/bash', self.auto_commit_script],
    capture_output=True, text=True, check=False   # no timeout=
)
```

If the git commit/push hangs (e.g., waiting for SSH key passphrase), the HTTP request thread blocks indefinitely. A `timeout=60` argument should be added.

**`NotionService._append_blocks` silently drops content beyond the first 100 blocks** (`src/services/NotionService.py`)

```python
except httpx.HTTPError:
    pass
```

If appending the second (or later) chunk of blocks fails, the exception is swallowed with no logging and no indication to the caller. The Notion page is silently truncated.

**`DashboardController.upload_recording` has no maximum file size** (`src/controllers/DashboardController.py`)

```python
file_data = await file.read()
```

The entire file is read into memory before writing to disk. A large upload (or a malicious one) can exhaust server memory. A `Content-Length` check or a streaming write should be used.

**`CalendarController.create_shared_calendar` swallows initial sync exceptions without logging** (`src/controllers/CalendarController.py`)

```python
except Exception:
    pass  # Don't fail creation if initial sync fails
```

The failed sync goes unrecorded in the calendar's `last_error` column and in application logs. A log call and a `set_shared_calendar_error` call should be inside this except block.

**`SqliteDBRepository._initialize_db` has no error handling** (`src/repositories/SqliteDBRepository.py`)

If `init_sql_script` doesn't exist or contains invalid SQL, an unhandled exception propagates all the way to the startup request. The error message is opaque. The method should wrap the `open` and `executescript` in a `try/except` and raise with a helpful message.

**`ClaudeTaskGenerationService.generate_tasks` returns an empty list on JSON parse failure without surfacing the error** (`src/services/ClaudeTaskGenerationService.py`)

When Claude returns non-JSON, the method logs a warning and returns `[]`. `DashboardController.generate_tasks` then returns `{"ok": False, "error": "AI returned no tasks"}`, which is indistinguishable from Claude genuinely having found nothing to do. The actual parse error should be included.

---

## 4. New Feature Ideas

**Webhook / push integrations for action items**  
Add a configurable webhook URL so that when an action item is created or reaches "completed", Agendino POSTs a payload to Slack, Microsoft Teams, or a generic endpoint. This would let teams see meeting outcomes without polling the dashboard.

**Recording analytics page**  
A dedicated "Insights" view showing: recordings per week/month, average meeting duration by tag, action-item completion rate over time, and which participants generate the most tasks. All data is already in SQLite; this is purely a new API endpoint + chart view.

**Full-text search across transcripts**  
Currently the Knowledge Base uses vector/semantic search. Add a SQLite `LIKE`/FTS5 endpoint at e.g. `GET /api/search?q=...` that returns ranked verbatim matches from `recording.transcript`. This is fast to implement and complements vector search for precise keyword lookups.

**Per-recording speaker glossary / name correction UI**  
Whisper and Gemini label speakers as "Speaker 1", "Speaker 2". The dashboard already has a transcript editor with inline speaker renaming; persist the final name mappings as a JSON blob on the recording row. Future transcriptions of recordings from the same device calendar period could auto-suggest the same names.

**Automated device polling / background sync**  
Add an optional background task (using `asyncio` with a configurable interval) that probes any paired WebUSB device via a small server-side USB helper, downloads new files, and runs them through the pipeline automatically—mirroring how shared calendars currently auto-sync.

---

## 5. Code Quality Improvements

**`get_config()` in `depends.py` is never consumed** (`src/app/depends.py`)

```python
def get_config():
    items = os.environ.items()
    for item in items:
        config[item[0]] = item[1]
    return config
```

This function is called inside `get_dashboard_controller()` as `_config = get_config()` but `_config` is never used; every configuration value elsewhere is read via `os.getenv()` directly. The function and the module-level `config = {}` dict are dead code and should be removed to avoid confusion.

**`SummarizationService` is effectively dead code** (`src/services/SummarizationService.py`)

`depends.get_summarization_service()` returns a `ClaudeSummarizationService`, not a `SummarizationService`. Both classes expose `summarize()` with the same contract, but `SummarizationService` (Gemini-based) is never injected anywhere. If Gemini summarization is intentionally retired, the class and its imports should be removed; if it is intended as an alternative, the docs and factory should reflect that.

**`print()` statements in repository and controller production code**

```python
# SqliteDBRepository._ensure_action_items_table
print("Updating action_items table schema to allow NULL task_id...")
print("✅ action_items table schema updated successfully")

# DashboardController._create_action_item_from_task
print(f"Warning: Failed to create action item for task '{task.title}': {e}")

# DashboardController._extract_action_items_from_summary
print(f"Created action item from summary: {created_item.title}")
```

There are over a dozen `print()` calls throughout controllers and repositories where `logging.getLogger(__name__)` should be used. Output goes to stdout, is never captured by the application's log handlers, and mixed with the Uvicorn access log.

**`_ensure_action_items_table` schema migration logic is fragile and misplaced** (`src/repositories/SqliteDBRepository.py`)

The 50-line migration that checks for `task_id INTEGER NOT NULL`, creates a shadow table, copies data, and renames — is embedded inside a method called on every read/write. Schema migrations belong in a migration script or a startup hook (`_ensure_recording_columns` already shows the right pattern for simpler column additions). The complex table-recreation should be a one-time migration.

**No tests for `ActionItemController`, `CalendarController`, `RAGController`, or any service making external API calls**

The test suite covers `DashboardController`, `NotionService`, `ProactorService`, `SummarizationService`, and the two repositories. The action-item subsystem (which has the most bugs) has zero unit tests. At minimum, the `ActionItemController` logic should be tested with a mock repository so the missing `get_recording_by_id` would have been caught before reaching production.

**Inconsistent error response contract across the API**

Some endpoints raise `HTTPException(status_code=404, ...)` while others return `{"ok": False, "error": "..."}` with HTTP 200. For example, `get_action_item` raises a 404 HTTPException, while `get_transcript` returns `{"ok": False, "error": "No transcript found"}` with 200. Clients cannot rely on HTTP status codes for error detection. The convention should be standardised—either always raise `HTTPException`, or use a Pydantic response model with consistent status codes.

**`export_team_manager.py` hardcodes personal roster and record IDs** (`export_team_manager.py`)

The `ROLE` dict, `NONPERSON` set, `ALIAS` dict, `ME` constant, and preview record IDs `(235, 227, 230)` are all specific to one user's real meeting history. These should be loaded from a config file (YAML/TOML) adjacent to the script rather than hard-coded in source, so the script can be shared without manually editing Python before each use.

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
