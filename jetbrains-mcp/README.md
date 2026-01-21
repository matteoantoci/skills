# JetBrains MCP Skill

A comprehensive skill for AI agents to effectively use the [JetBrains MCP Server](https://www.jetbrains.com/help/idea/mcp-server.html) tools when working with JetBrains IDEs (IntelliJ IDEA, WebStorm, PyCharm, GoLand, etc.).

## What This Skill Does

This skill provides AI agents with:

- **Tool Selection Guidance** — When to prefer JetBrains MCP tools over standard file operations
- **Complete Tool Reference** — Documentation for all 21 MCP tools with parameters and examples
- **Best Practices** — Patterns for efficient IDE integration
- **Workflow Templates** — Step-by-step patterns for common development tasks

## Prerequisites

1. **JetBrains IDE** (2025.2+) with the [MCP Server plugin](https://plugins.jetbrains.com/plugin/26071-mcp-server) enabled
2. **MCP Client** configured to connect to the JetBrains MCP server (Claude Desktop, Cursor, VS Code, etc.)

### Enable MCP Server in Your IDE

1. Go to **Settings | Tools | MCP Server**
2. Click **Enable MCP Server**
3. Click **Auto-Configure** for your client (or copy the config manually)
4. Restart your client

## Installation

### Option 1: Clone to Skills Directory

```bash
git clone https://github.com/YOUR_USERNAME/jetbrains-mcp-skill.git ~/.claude/skills/jetbrains-mcp
```

### Option 2: Download the .skill Package

Download `jetbrains-mcp.skill` from the releases page and extract it:

```bash
unzip jetbrains-mcp.skill -d ~/.claude/skills/
```

## Supported Tools

The skill covers all 21 JetBrains MCP tools:

| Category | Tools |
|----------|-------|
| **File Operations** | `create_new_file`, `get_file_text_by_path`, `replace_text_in_file`, `reformat_file`, `open_file_in_editor` |
| **Search & Discovery** | `find_files_by_name_keyword`, `find_files_by_glob`, `search_in_files_by_text`, `search_in_files_by_regex`, `list_directory_tree` |
| **Code Intelligence** | `get_symbol_info`, `rename_refactoring`, `get_file_problems` |
| **Project Structure** | `get_project_modules`, `get_project_dependencies`, `get_all_open_file_paths`, `get_repositories` |
| **Execution** | `get_run_configurations`, `execute_run_configuration`, `execute_terminal_command` |

## Included Workflows

The skill includes step-by-step patterns for:

1. **Safe Symbol Refactoring** — Rename variables/functions across the entire project
2. **Fix Code Problems** — Identify and fix IDE inspection errors
3. **Search and Replace** — Project-wide text replacement
4. **Run Tests and Fix Failures** — Execute test configurations and debug failures
5. **Explore Unknown Codebase** — Understand project structure and key files
6. **Add New Feature** — Create files following project conventions
7. **Code Review Preparation** — Quality checks before submitting PRs

## When the Skill Triggers

The skill activates when:

- `jetbrains_*` tools are available in the environment
- You need IDE code intelligence (symbol info, refactoring)
- Running inspections or fixing code problems
- Executing run configurations or tests
- Performing project-aware file operations

## File Structure

```
jetbrains-mcp/
├── SKILL.md                    # Core instructions for AI agents
├── README.md                   # This file (for humans)
└── references/
    ├── tool-reference.md       # Complete tool documentation
    └── workflows.md            # Step-by-step workflow patterns
```

## License

MIT License - See [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Related Links

- [JetBrains MCP Server Documentation](https://www.jetbrains.com/help/idea/mcp-server.html)
- [MCP Server Plugin](https://plugins.jetbrains.com/plugin/26071-mcp-server)
- [Model Context Protocol](https://modelcontextprotocol.io/introduction)
