# JetBrains MCP Workflow Patterns

Step-by-step workflows for common development tasks using JetBrains MCP tools.

## Table of Contents

1. [Safe Symbol Refactoring](#1-safe-symbol-refactoring)
2. [Fix Code Problems](#2-fix-code-problems)
3. [Search and Replace Across Project](#3-search-and-replace-across-project)
4. [Run Tests and Fix Failures](#4-run-tests-and-fix-failures)
5. [Explore Unknown Codebase](#5-explore-unknown-codebase)
6. [Add New Feature](#6-add-new-feature)
7. [Code Review Preparation](#7-code-review-preparation)

---

## 1. Safe Symbol Refactoring

Rename a variable, function, class, or other symbol across the entire project.

### Steps

1. **Understand the symbol** (optional but recommended)
   ```
   jetbrains_get_symbol_info(
     filePath="src/services/UserService.ts",
     line=25,
     column=10
   )
   ```

2. **Perform the rename**
   ```
   jetbrains_rename_refactoring(
     pathInProject="src/services/UserService.ts",
     symbolName="getUserData",
     newName="fetchUserProfile"
   )
   ```

3. **Verify no new problems**
   ```
   jetbrains_get_file_problems(filePath="src/services/UserService.ts")
   ```

### Why use this workflow?
- `rename_refactoring` updates ALL references across the project
- Text replacement would miss usages and break code
- IDE understands scope and won't rename unrelated identifiers

---

## 2. Fix Code Problems

Identify and fix errors/warnings reported by IDE inspections.

### Steps

1. **Get problems in the file**
   ```
   jetbrains_get_file_problems(
     filePath="src/components/Form.tsx",
     errorsOnly=false
   )
   ```

2. **Read file context around each problem**
   ```
   jetbrains_get_file_text_by_path(
     pathInProject="src/components/Form.tsx"
   )
   ```

3. **Fix each issue**
   ```
   jetbrains_replace_text_in_file(
     pathInProject="src/components/Form.tsx",
     oldText="const x: any = ...",
     newText="const x: string = ..."
   )
   ```

4. **Format the file**
   ```
   jetbrains_reformat_file(path="src/components/Form.tsx")
   ```

5. **Verify fixes worked**
   ```
   jetbrains_get_file_problems(filePath="src/components/Form.tsx")
   ```

### Tips
- Process errors first, then warnings
- For multiple issues, fix one at a time and verify
- Always reformat after edits to maintain style

---

## 3. Search and Replace Across Project

Replace a string or pattern in multiple files.

### Steps

1. **Find all occurrences**
   ```
   jetbrains_search_in_files_by_text(
     searchText="oldApiEndpoint",
     fileMask="*.ts",
     maxUsageCount=100
   )
   ```

2. **Replace in each affected file**
   ```
   jetbrains_replace_text_in_file(
     pathInProject="src/api/client.ts",
     oldText="oldApiEndpoint",
     newText="newApiEndpoint",
     replaceAll=true
   )
   ```
   Repeat for each file.

3. **Verify no broken references**
   ```
   jetbrains_get_file_problems(filePath="src/api/client.ts")
   ```

### For regex patterns
Use `jetbrains_search_in_files_by_regex` instead:
```
jetbrains_search_in_files_by_regex(
  regexPattern="api/v[12]/",
  fileMask="*.ts"
)
```

### Warning
If replacing a symbol name (variable, function, class), use `rename_refactoring` instead - it's safer and handles all edge cases.

---

## 4. Run Tests and Fix Failures

Execute tests, analyze failures, and fix issues.

### Steps

1. **List available run configurations**
   ```
   jetbrains_get_run_configurations()
   ```

2. **Run the test configuration**
   ```
   jetbrains_execute_run_configuration(
     configurationName="All Tests",
     timeout=120000,
     truncateMode="END"
   )
   ```

3. **Parse output for failures**
   Look for test names, assertion errors, and stack traces in the output.

4. **Read the failing test file**
   ```
   jetbrains_get_file_text_by_path(
     pathInProject="src/__tests__/UserService.test.ts"
   )
   ```

5. **Read the implementation being tested**
   ```
   jetbrains_get_file_text_by_path(
     pathInProject="src/services/UserService.ts"
   )
   ```

6. **Fix the issue**
   ```
   jetbrains_replace_text_in_file(...)
   ```

7. **Re-run tests to verify**
   ```
   jetbrains_execute_run_configuration(
     configurationName="All Tests",
     timeout=120000
   )
   ```

### Tips
- Use `errorsOnly=true` in `get_file_problems` to focus on critical issues
- Check the test configuration name - it might be "Jest", "pytest", "Run Tests", etc.

---

## 5. Explore Unknown Codebase

Understand the structure and organization of an unfamiliar project.

### Steps

1. **Get project directory structure**
   ```
   jetbrains_list_directory_tree(
     directoryPath=".",
     maxDepth=3
   )
   ```

2. **Understand module organization**
   ```
   jetbrains_get_project_modules()
   ```

3. **Check dependencies**
   ```
   jetbrains_get_project_dependencies()
   ```

4. **Find key files by name**
   ```
   jetbrains_find_files_by_name_keyword(nameKeyword="config")
   jetbrains_find_files_by_name_keyword(nameKeyword="main")
   jetbrains_find_files_by_name_keyword(nameKeyword="index")
   ```

5. **See what the user is working on**
   ```
   jetbrains_get_all_open_file_paths()
   ```

6. **Search for patterns of interest**
   ```
   jetbrains_search_in_files_by_text(searchText="TODO:")
   jetbrains_search_in_files_by_regex(regexPattern="@Controller|@Service|@Repository")
   ```

7. **Get symbol info for key classes/functions**
   ```
   jetbrains_get_symbol_info(
     filePath="src/main.ts",
     line=10,
     column=15
   )
   ```

---

## 6. Add New Feature

Create new files and integrate them into the project.

### Steps

1. **Understand project structure**
   ```
   jetbrains_list_directory_tree(directoryPath="src", maxDepth=2)
   ```

2. **Find similar files for reference**
   ```
   jetbrains_find_files_by_name_keyword(nameKeyword="Service")
   ```

3. **Read an existing similar file**
   ```
   jetbrains_get_file_text_by_path(pathInProject="src/services/UserService.ts")
   ```

4. **Create the new file**
   ```
   jetbrains_create_new_file(
     pathInProject="src/services/OrderService.ts",
     text="import { Injectable } from '...';\n\n@Injectable()\nexport class OrderService {\n  // ...\n}"
   )
   ```

5. **Format the new file**
   ```
   jetbrains_reformat_file(path="src/services/OrderService.ts")
   ```

6. **Check for problems**
   ```
   jetbrains_get_file_problems(filePath="src/services/OrderService.ts")
   ```

7. **Open in editor for user to see**
   ```
   jetbrains_open_file_in_editor(filePath="src/services/OrderService.ts")
   ```

---

## 7. Code Review Preparation

Check code quality before submitting for review.

### Steps

1. **Get list of modified files** (from git or user)
   ```
   jetbrains_execute_terminal_command(command="git diff --name-only HEAD~1")
   ```

2. **Check each file for problems**
   ```
   jetbrains_get_file_problems(filePath="src/modified-file.ts")
   ```

3. **Format all modified files**
   ```
   jetbrains_reformat_file(path="src/modified-file.ts")
   ```

4. **Run tests**
   ```
   jetbrains_execute_run_configuration(configurationName="All Tests")
   ```

5. **Search for TODOs or FIXMEs**
   ```
   jetbrains_search_in_files_by_regex(
     regexPattern="TODO|FIXME|HACK",
     directoryToSearch="src"
   )
   ```

### Quality checklist
- [ ] No errors from `get_file_problems`
- [ ] All tests pass
- [ ] Code is formatted
- [ ] No leftover TODOs/FIXMEs
