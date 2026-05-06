# Infinite: Parallel Context Window System for AI

## The Vision

Create a unified, persistent memory system that prevents AI context loss by maintaining a searchable, automatically-enriched audit log. This system captures EVERYTHING (conversations, tool calls, file operations, shell commands) and makes it permanently accessible and citable.

**Core Concept:** Two-tiered memory:
- **Internal Context Window** (fast, immediate, limited)
- **External Persistent Database** (large, searchable, permanent)

When the internal window fills and context is lost, the external window preserves everything and provides automatic context-aware enrichment.

---

## What to Build

### File Structure
```
persistent-memory-system/
├── action_logger.py              (Core logging class)
├── query_builder.py              (Search interface)
├── context_aware_responder.py    (Context detection & enrichment)
├── integration_bridge.py         (End-to-end pipeline)
├── README.md                     (User guide & API reference)
├── ARCHITECTURE.md               (Technical documentation)
├── CONTRIBUTING.md               (Open source guidelines)
├── LICENSE                       (MIT license)
├── setup.py                      (PyPI distribution)
└── .gitignore                    (Git configuration)
```

### Core Components

#### 1. ActionLogger (action_logger.py)
A class that logs all types of actions with rich metadata:

**Features:**
- Log user messages: `log_user_message(text, metadata)`
- Log Claude responses: `log_claude_response(text, token_count)`
- Log tool calls: `log_tool_call(tool_name, params, result, duration_ms)`
- Log bash commands: `log_bash_command(command, exit_code, stdout, stderr, duration_ms)`
- Log file operations: `log_file_operation(operation, file_path, content_snippet)`
- Log system events: `log_system_event(event_type, description, metadata)`
- Search: `search(query, limit)` using FTS5
- Get statistics: `get_stats()`

**Database Schema:**
- Table: `action_log` with columns: id, timestamp, session_id, conversation_id, action_type, actor, content, metadata, result_status, duration_ms
- FTS5 virtual table: `action_log_fts` for full-text search
- Triggers: Auto-sync FTS5 index when records change
- Indexes: On timestamp, session_id, action_type, actor for fast queries

**Database Choice:** SQLite with FTS5 (no external dependencies, sub-millisecond searches)

#### 2. QueryBuilder (query_builder.py)
Interface for searching and retrieving context:

**Methods:**
- `search_text(query, limit)` — FTS5 full-text search
- `search_by_action_type(type, limit)` — Filter by action type
- `search_by_time_range(start, end, limit)` — Temporal queries
- `search_combined(text, action_type, limit)` — Combined filters
- `get_context_around(action_id, context_lines)` — Surrounding actions
- `format_citation(result)` — Format for response inclusion
- `format_results(results, show_context)` — Pretty-print for display

**Search Performance:** Target < 1ms for typical queries via FTS5

#### 3. ContextAwareResponder (context_aware_responder.py)
Automatic context detection and response enrichment:

**Pattern Detection:**
- **Memory References:** "remember when", "we discussed", "previously"
- **Uncertainty:** "not sure", "don't recall", "what was"
- **Entity Mentions:** Project names, technical terms
- **Technical Operations:** SSH, database, API operations

**Methods:**
- `analyze_content_for_context_needs(text)` — Detect what context is needed
- `extract_search_keywords(text)` — Pull keywords for FTS5
- `search_for_context(text, keywords)` — Find relevant historical records
- `format_context_for_response(results)` — Format citations
- `should_search_context(text)` — Smart triggering (no false positives)
- `create_context_aware_response(input, draft)` — Full pipeline

**Confidence Levels:**
- HIGH: Memory references, uncertainty (always search)
- MEDIUM: Entity mentions (search if 2+ found)
- LOW: Generic terms (only in combinations)

#### 4. IntegrationBridge (integration_bridge.py)
The main entry point for transparent logging + context enrichment:

**Core Methods:**
- `log_user_input(text, metadata)` — Log start of turn
- `enrich_response(draft)` — Search & cite if needed
- `finalize_response(draft, token_count)` — Full pipeline: enrich + log + return
- `log_tool_call(tool, params, result, duration)` — Log tool invocation
- `get_session_stats()` — Statistics

**Usage:**
```python
bridge = AuditBridge()
bridge.log_user_input("What about voice demo?")
final = bridge.finalize_response(draft_response, token_count=22)
# → Searches audit log, appends citations, logs everything
```

---

## Data Model

### Action Types Captured
- `user_message` — User input
- `claude_response` — AI response
- `tool_call` — Tool invocation (Read, Write, Bash, etc.)
- `bash_cmd` — Shell command
- `file_op` — File operations
- `fossil_op` — Version control
- `system_event` — Errors, warnings, state changes
- `conversation_transcript` — Full conversation records

### Metadata Structure
JSON fields storing action-specific data:
- For `tool_call`: tool_name, parameters
- For `bash_cmd`: command, exit_code, output line counts
- For `file_op`: operation type, file path
- For `user_message`: source, original_timestamp
- For `claude_response`: model, token_count, search metadata

### FTS5 Full-Text Search
- Indexed: content (main text), action_type, timestamp, actor
- Query syntax: AND, OR, phrases supported
- Performance: < 1ms typical query time
- Automatic indexing via triggers

---

## Architecture Overview

```
User Input → ActionLogger.log_user_message()
    ↓
[Claude/AI processes]
    ↓
Draft Response
    ↓
IntegrationBridge.finalize_response()
├─→ ContextAwareResponder.create_context_aware_response()
│   ├─→ analyze_content_for_context_needs()
│   ├─→ extract_search_keywords()
│   └─→ search_for_context() [FTS5 Query]
├─→ format_context_for_response()
└─→ ActionLogger.log_claude_response()
    ↓
Enhanced Response (logged + cited)
    ↓
SQLite FTS5 Database
```

---

## Implementation Details

### Database Initialization
Create SQLite database with:
1. `action_log` table with proper columns and types
2. `action_log_fts` virtual FTS5 table
3. Indexes on timestamp, session_id, action_type, actor
4. Triggers for automatic FTS5 sync

### No External Dependencies
- Use Python standard library only
- SQLite3 (built-in with Python)
- JSON (built-in for metadata)
- datetime (built-in for timestamps)

### Default Configuration
- Database path: `"audit.db"` (relative, current directory)
- Session ID format: `YYYYMMDD_HHMMSS`
- Conversation ID: Optional, for grouping related messages
- FTS5 search limit: 10 results by default

### Error Handling
- Graceful handling of missing database
- Auto-initialization on first use
- SQL error handling with informative messages
- No silent failures

---

## API Examples

### Basic Logging
```python
from action_logger import ActionLogger

logger = ActionLogger()
logger.log_user_message("What is persistence?")
logger.log_claude_response("Persistence means...", token_count=25)
logger.log_bash_command('ls -la', 0, 'output', '', 45)
results = logger.search('persistence', limit=10)
```

### Search & Citation
```python
from query_builder import AuditLogQuery

query = AuditLogQuery()
results = query.search_text('voice demo', limit=5)
for r in results:
    citation = query.format_citation(r)
    print(citation)
```

### End-to-End Integration
```python
from integration_bridge import AuditBridge

bridge = AuditBridge()
bridge.log_user_input("Remember the voice demo?")
final = bridge.finalize_response("Sure! Let me recall...", token_count=10)
print(final)
# Output includes automatic citations from audit log
```

---

## Testing Strategy

### Unit Tests
- Test each ActionLogger method
- Test each QueryBuilder search
- Test ContextAwareResponder patterns
- Test IntegrationBridge pipeline

### Integration Tests
- End-to-end: input → search → context → response → logged
- Database consistency
- FTS5 index synchronization

### Performance Tests
- Search speed (target: < 1ms)
- Database size growth
- Memory usage with large record counts

### Test Coverage
- Aim for > 80% code coverage
- Test success and error paths
- Test edge cases (empty results, large queries, etc.)

---

## Documentation Requirements

### README.md (550+ lines)
- Quick start (5-minute setup)
- Complete API reference with examples
- Architecture overview
- Installation instructions
- Troubleshooting FAQ
- Contributing guidelines
- Performance metrics

### ARCHITECTURE.md (500+ lines)
- System overview with diagrams
- Three-layer design explanation
- Data flow walkthrough
- Performance characteristics
- Extension points for future work
- Design decision rationale
- Security considerations

### CONTRIBUTING.md (350+ lines)
- Code of conduct
- Bug reporting guide
- Pull request workflow
- Development setup
- Testing guidelines
- Code quality standards
- Review process

---

## Open Source Requirements

### MIT License
- Include full MIT license text
- No warranty/liability
- Minimal conditions

### setup.py for PyPI
- Package metadata
- Dependencies: None (uses stdlib only)
- Optional dev dependencies (pytest, black)
- Python 3.7+ support
- Console script entry point

### .gitignore
- Database files (*.db)
- Python artifacts (__pycache__, *.pyc)
- IDE files
- Test coverage
- Environment files

---

## Key Design Principles

1. **No External Dependencies** — Uses only Python stdlib + SQLite
2. **Fast Search** — FTS5 provides < 1ms queries
3. **Rich Metadata** — JSON fields for flexibility
4. **Automatic Logging** — Zero manual work
5. **Smart Context Detection** — No false positives
6. **Transparent Integration** — Works seamlessly in response pipeline
7. **Extensible** — Easy to add new action types

---

## Success Criteria

✅ Complete three-layer architecture works
✅ All action types captured and searchable
✅ FTS5 search performs < 1ms for typical queries
✅ Context detection triggers appropriately
✅ Response enrichment works end-to-end
✅ Zero external dependencies required
✅ Comprehensive documentation included
✅ MIT licensed and open source ready
✅ All tests pass with > 80% coverage

---

## The Vision

This system solves a fundamental problem: **AI context loss.**

By capturing everything and making it searchable, we create a parallel memory system that never forgets. When the AI's internal context window fills and knowledge disappears, this system provides permanent, searchable access to everything that came before.

**This is the future of AI systems:** Infinite memory through parallel context windows.

---

**Use this prompt in Claude Code CLI to generate the complete persistent-memory-system from scratch, with all code, tests, and documentation included.**
