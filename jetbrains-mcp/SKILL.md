---
name: jetbrains-mcp
description: >
  Comprehensive guidance for JetBrains MCP server integration. Use when working
  with a JetBrains IDE (IntelliJ IDEA, WebStorm, PyCharm, GoLand, etc.) open on
  a project. Covers all 21 MCP tools with best practices and workflow patterns.
  Triggers: (1) jetbrains_* tools are available in the environment, (2) need IDE
  code intelligence like symbol info or refactoring, (3) running inspections or
  fixing code problems, (4) executing run configurations or tests, (5) need
  project-aware file operations with IDE formatting.
---

# JetBrains MCP Server Integration

Use JetBrains MCP tools when the IDE is open on a project. These tools provide IDE-level intelligence unavailable through standard file operations.

## Prerequisites

- JetBrains IDE must be running with the project open
- MCP Server enabled in Settings | Tools | MCP Server
- Always pass `projectPath` parameter when known to avoid ambiguity

## When to Use MCP Tools vs Standard Tools

| Task | Use MCP Tool | Use Standard Tool |
|------|--------------|-------------------|
| Rename a symbol (variable, function, class) | `jetbrains_rename_refactoring` - updates all references | Never use text replace for symbols |
| Search for text/patterns | `jetbrains_search_in_files_by_*` - uses IDE indexes, faster | `grep` only if MCP unavailable |
| Find files by name | `jetbrains_find_files_by_name_keyword` - indexed, very fast | `glob` for pattern matching |
| Read file contents | `jetbrains_get_file_text_by_path` - respects project context | `read` if project context not needed |
| Edit file contents | `jetbrains_replace_text_in_file` - auto-saves, IDE-aware | `edit` for complex multi-edit operations |
| Check for errors | `jetbrains_get_file_problems` - full IDE inspections | No equivalent in standard tools |
| Format code | `jetbrains_reformat_file` - uses project code style | No equivalent in standard tools |
| Run tests/builds | `jetbrains_execute_run_configuration` - IDE run configs | `bash` for simple commands |
| Get symbol documentation | `jetbrains_get_symbol_info` - Quick Documentation | No equivalent in standard tools |

**Rule of thumb**: Prefer MCP tools for anything requiring code intelligence, project awareness, or IDE features.

## Tool Categories Quick Reference

### File Operations
| Tool | Purpose |
|------|---------|
| `jetbrains_create_new_file` | Create file with optional content, auto-creates parent dirs |
| `jetbrains_get_file_text_by_path` | Read file with truncation options |
| `jetbrains_replace_text_in_file` | Find/replace with regex and case options |
| `jetbrains_reformat_file` | Apply IDE code style formatting |
| `jetbrains_open_file_in_editor` | Open file in IDE for user visibility |

### Search & Discovery
| Tool | Purpose |
|------|---------|
| `jetbrains_find_files_by_name_keyword` | Fast indexed filename search (prefer this) |
| `jetbrains_find_files_by_glob` | Glob pattern matching for paths |
| `jetbrains_search_in_files_by_text` | Full-text search across project |
| `jetbrains_search_in_files_by_regex` | Regex pattern search across project |
| `jetbrains_list_directory_tree` | Tree view like `tree` command |

### Code Intelligence
| Tool | Purpose |
|------|---------|
| `jetbrains_get_symbol_info` | Get symbol docs, type, declaration |
| `jetbrains_rename_refactoring` | Safe symbol rename across project |
| `jetbrains_get_file_problems` | Get IDE inspection errors/warnings |

### Project Structure
| Tool | Purpose |
|------|---------|
| `jetbrains_get_project_modules` | List modules with types |
| `jetbrains_get_project_dependencies` | List project dependencies |
| `jetbrains_get_all_open_file_paths` | Currently open editor files |
| `jetbrains_get_repositories` | VCS roots in project |

### Execution
| Tool | Purpose |
|------|---------|
| `jetbrains_get_run_configurations` | List available run configs |
| `jetbrains_execute_run_configuration` | Run a specific configuration |
| `jetbrains_execute_terminal_command` | Run shell command in IDE terminal |

## Key Best Practices

1. **Always pass `projectPath`** - Reduces ambiguity, especially in multi-project setups
2. **Use indexed search first** - `find_files_by_name_keyword` is faster than glob
3. **Verify after changes** - Call `get_file_problems` after edits to catch issues early
4. **Format after edits** - Call `reformat_file` to maintain consistent code style
5. **Use refactoring for symbols** - Never use text replacement for renaming variables/functions
6. **Check open files** - `get_all_open_file_paths` shows what the user is working on

## Common Workflows

For detailed step-by-step workflows, see [references/workflows.md](references/workflows.md).

**Quick summaries:**

### Refactor a Symbol
```
get_symbol_info → rename_refactoring → get_file_problems (verify)
```

### Fix Code Problems
```
get_file_problems → get_file_text → replace_text → reformat_file → get_file_problems (verify)
```

### Search and Replace Across Project
```
search_in_files_by_text → replace_text_in_file (per file) → get_file_problems (verify)
```

### Run Tests and Fix Failures
```
get_run_configurations → execute_run_configuration → parse failures → fix → re-run
```

### Explore Unknown Codebase
```
list_directory_tree → get_project_modules → find_files_by_name_keyword → get_symbol_info
```

## Detailed Tool Reference

For complete parameter documentation and examples, see [references/tool-reference.md](references/tool-reference.md).
