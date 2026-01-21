# JetBrains MCP Tool Reference

Complete documentation for all 21 JetBrains MCP tools.

## Table of Contents

1. [File Operations](#file-operations)
2. [Search & Discovery](#search--discovery)
3. [Code Intelligence](#code-intelligence)
4. [Project Structure](#project-structure)
5. [Execution](#execution)

---

## File Operations

### jetbrains_create_new_file

Create a new file at the specified path. Parent directories are created automatically.

**Parameters:**
- `pathInProject` (required): Path relative to project root
- `text`: Content to write into the file
- `overwrite`: If `false`, throws error if file exists (default: false)
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_create_new_file(
  pathInProject="src/utils/helpers.ts",
  text="export function formatDate(d: Date): string { ... }",
  projectPath="/path/to/project"
)
```

---

### jetbrains_get_file_text_by_path

Read file contents with truncation options for large files.

**Parameters:**
- `pathInProject` (required): Path relative to project root
- `truncateMode`: `START`, `MIDDLE`, `END`, or `NONE`
- `maxLinesCount`: Maximum lines to return
- `projectPath`: Project path for disambiguation

**Returns:** File content as text. Binary files return an error. Large files are truncated with `<<<...content truncated...>>>` marker.

**Example:**
```
jetbrains_get_file_text_by_path(
  pathInProject="src/main.ts",
  maxLinesCount=500,
  truncateMode="END"
)
```

---

### jetbrains_replace_text_in_file

Find and replace text with flexible matching options. File is auto-saved after modification.

**Parameters:**
- `pathInProject` (required): Path relative to project root
- `oldText` (required): Text to find
- `newText` (required): Replacement text
- `replaceAll`: Replace all occurrences (default: true)
- `caseSensitive`: Case-sensitive matching (default: true)
- `projectPath`: Project path for disambiguation

**Returns:** `ok` on success, or error message (`file not found`, `no occurrences found`, etc.)

**Example:**
```
jetbrains_replace_text_in_file(
  pathInProject="src/config.ts",
  oldText="DEBUG = true",
  newText="DEBUG = false",
  replaceAll=true
)
```

---

### jetbrains_reformat_file

Apply IDE code formatting rules to a file. Uses project's configured code style.

**Parameters:**
- `path` (required): Path relative to project root
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_reformat_file(path="src/utils/helpers.ts")
```

---

### jetbrains_open_file_in_editor

Open a file in the IDE editor. Useful when you want the user to see a file.

**Parameters:**
- `filePath` (required): Path relative to project root (or absolute)
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_open_file_in_editor(filePath="src/components/Button.tsx")
```

---

## Search & Discovery

### jetbrains_find_files_by_name_keyword

Fast indexed search for files by name substring. **Prefer this over glob for speed.**

**Parameters:**
- `nameKeyword` (required): Substring to search in filenames (case-insensitive)
- `fileCountLimit`: Maximum files to return
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Note:** Searches only filenames, not paths. Does not support glob patterns.

**Example:**
```
jetbrains_find_files_by_name_keyword(
  nameKeyword="Controller",
  fileCountLimit=20
)
```

---

### jetbrains_find_files_by_glob

Search for files matching a glob pattern recursively.

**Parameters:**
- `globPattern` (required): Glob pattern relative to project root (e.g., `src/**/*.java`)
- `subDirectoryRelativePath`: Limit search to subdirectory
- `addExcluded`: Include excluded/ignored files
- `fileCountLimit`: Maximum files to return
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_find_files_by_glob(
  globPattern="src/**/*.test.ts",
  fileCountLimit=50
)
```

---

### jetbrains_search_in_files_by_text

Full-text search across project files. Results highlight matches with `||` markers.

**Parameters:**
- `searchText` (required): Text substring to search
- `directoryToSearch`: Limit to directory (relative to project root)
- `fileMask`: File pattern filter (e.g., `*.java`)
- `caseSensitive`: Case-sensitive search
- `maxUsageCount`: Maximum results to return
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_search_in_files_by_text(
  searchText="TODO:",
  fileMask="*.ts",
  maxUsageCount=100
)
```

---

### jetbrains_search_in_files_by_regex

Regex pattern search across project files. Results highlight matches with `||` markers.

**Parameters:**
- `regexPattern` (required): Regex pattern to search
- `directoryToSearch`: Limit to directory
- `fileMask`: File pattern filter
- `caseSensitive`: Case-sensitive search
- `maxUsageCount`: Maximum results to return
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_search_in_files_by_regex(
  regexPattern="function\\s+\\w+Async",
  fileMask="*.ts"
)
```

---

### jetbrains_list_directory_tree

Get tree representation of directory structure (like `tree` command).

**Parameters:**
- `directoryPath` (required): Path relative to project root
- `maxDepth`: Maximum recursion depth
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Example:**
```
jetbrains_list_directory_tree(
  directoryPath="src",
  maxDepth=3
)
```

---

## Code Intelligence

### jetbrains_get_symbol_info

Get documentation and declaration info for a symbol at a specific position. Equivalent to IDE's Quick Documentation feature.

**Parameters:**
- `filePath` (required): Path relative to project root
- `line` (required): 1-based line number
- `column` (required): 1-based column number
- `projectPath`: Project path for disambiguation

**Returns:** Symbol name, signature, type, documentation, and declaration code snippet.

**Example:**
```
jetbrains_get_symbol_info(
  filePath="src/services/UserService.ts",
  line=45,
  column=12
)
```

---

### jetbrains_rename_refactoring

Safely rename a symbol across the entire project. Updates all references automatically.

**Parameters:**
- `pathInProject` (required): Path relative to project root
- `symbolName` (required): Exact current name of the symbol
- `newName` (required): New name for the symbol
- `projectPath`: Project path for disambiguation

**Important:** Always use this instead of text replacement for renaming variables, functions, classes, etc.

**Example:**
```
jetbrains_rename_refactoring(
  pathInProject="src/services/UserService.ts",
  symbolName="getUserData",
  newName="fetchUserProfile"
)
```

---

### jetbrains_get_file_problems

Run IDE inspections to find errors and warnings in a file.

**Parameters:**
- `filePath` (required): Path relative to project root
- `errorsOnly`: Only return errors (exclude warnings)
- `timeout`: Timeout in milliseconds
- `projectPath`: Project path for disambiguation

**Returns:** List of problems with severity, description, line, and column.

**Example:**
```
jetbrains_get_file_problems(
  filePath="src/main.ts",
  errorsOnly=false
)
```

---

## Project Structure

### jetbrains_get_project_modules

Get list of all modules in the project with their types.

**Parameters:**
- `projectPath`: Project path for disambiguation

**Returns:** Module names and types.

---

### jetbrains_get_project_dependencies

Get list of all dependencies defined in the project.

**Parameters:**
- `projectPath`: Project path for disambiguation

**Returns:** Library/package names.

---

### jetbrains_get_all_open_file_paths

Get paths of all files currently open in the IDE editor.

**Parameters:**
- `projectPath`: Project path for disambiguation

**Returns:** List of relative paths for open files.

---

### jetbrains_get_repositories

Get list of VCS roots (git repositories) in the project.

**Parameters:**
- `projectPath`: Project path for disambiguation

**Returns:** List of repository paths.

---

## Execution

### jetbrains_get_run_configurations

List all available run configurations in the project.

**Parameters:**
- `projectPath`: Project path for disambiguation

**Returns:** Configuration names, command lines, working directories, and environment variables.

**Example:**
```
jetbrains_get_run_configurations(projectPath="/path/to/project")
```

---

### jetbrains_execute_run_configuration

Execute a specific run configuration and wait for completion.

**Parameters:**
- `configurationName` (required): Name of the run configuration
- `timeout`: Timeout in milliseconds
- `maxLinesCount`: Maximum output lines to return
- `truncateMode`: `START`, `MIDDLE`, `END`, or `NONE`
- `projectPath`: Project path for disambiguation

**Returns:** Exit code, output, and success status.

**Example:**
```
jetbrains_execute_run_configuration(
  configurationName="Run Tests",
  timeout=120000,
  truncateMode="END"
)
```

---

### jetbrains_execute_terminal_command

Run a shell command in the IDE's integrated terminal.

**Parameters:**
- `command` (required): Shell command to execute
- `executeInShell`: Run in user's default shell (bash/zsh)
- `reuseExistingTerminalWindow`: Reuse existing terminal
- `timeout`: Timeout in milliseconds
- `maxLinesCount`: Maximum output lines
- `truncateMode`: `START`, `MIDDLE`, `END`, or `NONE`
- `projectPath`: Project path for disambiguation

**Note:** Requires user confirmation unless "Brave Mode" is enabled in IDE settings.

**Example:**
```
jetbrains_execute_terminal_command(
  command="npm run build",
  executeInShell=true,
  timeout=60000
)
```
