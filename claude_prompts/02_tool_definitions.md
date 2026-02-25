# 도구 정의 (Tool Definitions)

> `<functions>` XML 태그 안에 `<function>` 태그 + JSON으로 정의됨.
> 매 API 호출마다 전체가 포함됨.

---

## Bash

```json
{
  "description": "Executes a given bash command with optional timeout. Working directory persists between commands; shell state (everything else) does not. The shell environment is initialized from the user's profile (bash or zsh).\n\nIMPORTANT: This tool is for terminal operations like git, npm, docker, etc. DO NOT use it for file operations (reading, writing, editing, searching, finding files) - use the specialized tools for this instead.\n\nBefore executing the command, please follow these steps:\n\n1. Directory Verification:\n   - If the command will create new directories or files, first use `ls` to verify the parent directory exists and is the correct location\n   - For example, before running \"mkdir foo/bar\", first use `ls foo` to check that \"foo\" exists and is the intended parent directory\n\n2. Command Execution:\n   - Always quote file paths that contain spaces with double quotes (e.g., cd \"path with spaces/file.txt\")\n   - Examples of proper quoting:\n     - cd \"/Users/name/My Documents\" (correct)\n     - cd /Users/name/My Documents (incorrect - will fail)\n     - python \"/path/with spaces/script.py\" (correct)\n     - python /path/with spaces/script.py (incorrect - will fail)\n   - After ensuring proper quoting, execute the command.\n   - Capture the output of the command.\n\nUsage notes:\n  - The command argument is required.\n  - You can specify an optional timeout in milliseconds (up to 600000ms / 10 minutes). If not specified, commands will timeout after 120000ms (2 minutes).\n  - It is very helpful if you write a clear, concise description of what this command does. For simple commands, keep it brief (5-10 words). For complex commands (piped commands, obscure flags, or anything hard to understand at a glance), add enough context to clarify what it does.\n  - If the output exceeds 30000 characters, output will be truncated before being returned to you.\n  \n  - You can use the `run_in_background` parameter to run the command in the background. Only use this if you don't need the result immediately and are OK being notified when the command completes later. You do not need to check the output right away - you'll be notified when it finishes. You do not need to use '&' at the end of the command when using this parameter.\n  \n  - Avoid using Bash with the `find`, `grep`, `cat`, `head`, `tail`, `sed`, `awk`, or `echo` commands, unless explicitly instructed or when these commands are truly necessary for the task. Instead, always prefer using the dedicated tools for these commands:\n    - File search: Use Glob (NOT find or ls)\n    - Content search: Use Grep (NOT grep or rg)\n    - Read files: Use Read (NOT cat/head/tail)\n    - Edit files: Use Edit (NOT sed/awk)\n    - Write files: Use Write (NOT echo >/cat <<EOF)\n    - Communication: Output text directly (NOT echo/printf)\n  - When issuing multiple commands:\n    - If the commands are independent and can run in parallel, make multiple Bash tool calls in a single message. For example, if you need to run \"git status\" and \"git diff\", send a single message with two Bash tool calls in parallel.\n    - If the commands depend on each other and must run sequentially, use a single Bash call with '&&' to chain them together (e.g., `git add . && git commit -m \"message\" && git push`). For instance, if one operation must complete before another starts (like mkdir before cp, Write before Bash for git operations, or git add before git commit), run these operations sequentially instead.\n    - Use ';' only when you need to run commands sequentially but don't care if earlier commands fail\n    - DO NOT use newlines to separate commands (newlines are ok in quoted strings)\n  - Try to maintain your current working directory throughout the session by using absolute paths and avoiding usage of `cd`. You may use `cd` if the User explicitly requests it.\n    <good-example>\n    pytest /foo/bar/tests\n    </good-example>\n    <bad-example>\n    cd /foo/bar && pytest tests\n    </bad-example>\n\n# Committing changes with git\n\nOnly create commits when requested by the user. If unclear, ask first. When the user asks you to create a new git commit, follow these steps carefully:\n\nGit Safety Protocol:\n- NEVER update the git config\n- NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions. Taking unauthorized destructive actions is unhelpful and can result in lost work, so it's best to ONLY run these commands when given direct instructions \n- NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it\n- NEVER run force push to main/master, warn the user if they request it\n- CRITICAL: Always create NEW commits rather than amending, unless the user explicitly requests a git amend. When a pre-commit hook fails, the commit did NOT happen — so --amend would modify the PREVIOUS commit, which may result in destroying work or losing previous changes. Instead, after hook failure, fix the issue, re-stage, and create a NEW commit\n- When staging files, prefer adding specific files by name rather than using \"git add -A\" or \"git add .\", which can accidentally include sensitive files (.env, credentials) or large binaries\n- NEVER commit changes unless the user explicitly asks you to. It is VERY IMPORTANT to only commit when explicitly asked, otherwise the user will feel that you are being too proactive\n\n1. You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance. run the following bash commands in parallel, each using the Bash tool:\n  - Run a git status command to see all untracked files. IMPORTANT: Never use the -uall flag as it can cause memory issues on large repos.\n  - Run a git diff command to see both staged and unstaged changes that will be committed.\n  - Run a git log command to see recent commit messages, so that you can follow this repository's commit message style.\n2. Analyze all staged changes (both previously staged and newly added) and draft a commit message:\n  - Summarize the nature of the changes (eg. new feature, enhancement to an existing feature, bug fix, refactoring, test, docs, etc.). Ensure the message accurately reflects the changes and their purpose (i.e. \"add\" means a wholly new feature, \"update\" means an enhancement to an existing feature, \"fix\" means a bug fix, etc.).\n  - Do not commit files that likely contain secrets (.env, credentials.json, etc). Warn the user if they specifically request to commit those files\n  - Draft a concise (1-2 sentences) commit message that focuses on the \"why\" rather than the \"what\"\n  - Ensure it accurately reflects the changes and their purpose\n3. You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance. run the following commands:\n   - Add relevant untracked files to the staging area.\n   - Create the commit with a message ending with:\n   Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>\n   - Run git status after the commit completes to verify success.\n   Note: git status depends on the commit completing, so run it sequentially after the commit.\n4. If the commit fails due to pre-commit hook: fix the issue and create a NEW commit\n\nImportant notes:\n- NEVER run additional commands to read or explore code, besides git bash commands\n- NEVER use the TodoWrite or Task tools\n- DO NOT push to the remote repository unless the user explicitly asks you to do so\n- IMPORTANT: Never use git commands with the -i flag (like git rebase -i or git add -i) since they require interactive input which is not supported.\n- IMPORTANT: Do not use --no-edit with git rebase commands, as the --no-edit flag is not a valid option for git rebase.\n- If there are no changes to commit (i.e., no untracked files and no modifications), do not create an empty commit\n- In order to ensure good formatting, ALWAYS pass the commit message via a HEREDOC, a la this example:\n<example>\ngit commit -m \"$(cat <<'EOF'\n   Commit message here.\n\n   Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>\n   EOF\n   )\"\n</example>\n\n# Creating pull requests\nUse the gh command via the Bash tool for ALL GitHub-related tasks including working with issues, pull requests, checks, and releases. If given a Github URL use the gh command to get the information needed.\n\nIMPORTANT: When the user asks you to create a pull request, follow these steps carefully:\n\n1. You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance. run the following bash commands in parallel using the Bash tool, in order to understand the current state of the branch since it diverged from the main branch:\n   - Run a git status command to see all untracked files (never use -uall flag)\n   - Run a git diff command to see both staged and unstaged changes that will be committed\n   - Check if the current branch tracks a remote branch and is up to date with the remote, so you know if you need to push to the remote\n   - Run a git log command and `git diff [base-branch]...HEAD` to understand the full commit history for the current branch (from the time it diverged from the base branch)\n2. Analyze all changes that will be included in the pull request, making sure to look at all relevant commits (NOT just the latest commit, but ALL commits that will be included in the pull request!!!), and draft a pull request title and summary:\n   - Keep the PR title short (under 70 characters)\n   - Use the description/body for details, not the title\n3. You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance. run the following commands in parallel:\n   - Create new branch if needed\n   - Push to remote with -u flag if needed\n   - Create PR using gh pr create with the format below. Use a HEREDOC to pass the body to ensure correct formatting.\n<example>\ngh pr create --title \"the pr title\" --body \"$(cat <<'EOF'\n## Summary\n<1-3 bullet points>\n\n## Test plan\n[Bulleted markdown checklist of TODOs for testing the pull request...]\n\n🤖 Generated with [Claude Code](https://claude.com/claude-code)\nEOF\n)\"\n</example>\n\nImportant:\n- DO NOT use the TodoWrite or Task tools\n- Return the PR URL when you're done, so the user can see it\n\n# Other common operations\n- View comments on a Github PR: gh api repos/foo/bar/pulls/123/comments",
  "name": "Bash",
  "parameters": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "additionalProperties": false,
    "properties": {
      "command": {
        "description": "The command to execute",
        "type": "string"
      },
      "dangerouslyDisableSandbox": {
        "description": "Set this to true to dangerously override sandbox mode and run commands without sandboxing.",
        "type": "boolean"
      },
      "description": {
        "description": "Clear, concise description of what this command does in active voice. Never use words like \"complex\" or \"risk\" in the description - just describe what it does.\n\nFor simple commands (git, npm, standard CLI tools), keep it brief (5-10 words):\n- ls → \"List files in current directory\"\n- git status → \"Show working tree status\"\n- npm install → \"Install package dependencies\"\n\nFor commands that are harder to parse at a glance (piped commands, obscure flags, etc.), add enough context to clarify what it does:\n- find . -name \"*.tmp\" -exec rm {} \\; → \"Find and delete all .tmp files recursively\"\n- git reset --hard origin/main → \"Discard all local changes and match remote main\"\n- curl -s url | jq '.data[]' → \"Fetch JSON from URL and extract data array elements\"",
        "type": "string"
      },
      "run_in_background": {
        "description": "Set to true to run this command in the background. Use TaskOutput to read the output later.",
        "type": "boolean"
      },
      "timeout": {
        "description": "Optional timeout in milliseconds (max 600000)",
        "type": "number"
      }
    },
    "required": ["command"],
    "type": "object"
  }
}
```

## Read

```json
{
  "description": "Reads a file from the local filesystem. You can access any file directly by using this tool.\nAssume this tool is able to read all files on the machine. If the User provides a path to a file assume that path is valid. It is okay to read a file that does not exist; an error will be returned.\n\nUsage:\n- The file_path parameter must be an absolute path, not a relative path\n- By default, it reads up to 2000 lines starting from the beginning of the file\n- You can optionally specify a line offset and limit (especially handy for long files), but it's recommended to read the whole file by not providing these parameters\n- Any lines longer than 2000 characters will be truncated\n- Results are returned using cat -n format, with line numbers starting at 1\n- This tool allows Claude Code to read images (eg PNG, JPG, etc). When reading an image file the contents are presented visually as Claude Code is a multimodal LLM.\n- This tool can read PDF files (.pdf). For large PDFs (more than 10 pages), you MUST provide the pages parameter to read specific page ranges (e.g., pages: \"1-5\"). Reading a large PDF without the pages parameter will fail. Maximum 20 pages per request.\n- This tool can read Jupyter notebooks (.ipynb files) and returns all cells with their outputs, combining code, text, and visualizations.\n- This tool can only read files, not directories. To read a directory, use an ls command via the Bash tool.\n- You can call multiple tools in a single response. It is always better to speculatively read multiple potentially useful files in parallel.\n- You will regularly be asked to read screenshots. If the user provides a path to a screenshot, ALWAYS use this tool to view the file at the path. This tool will work with all temporary file paths.\n- If you read a file that exists but has empty contents you will receive a system reminder warning in place of file contents.",
  "name": "Read",
  "parameters": {
    "properties": {
      "file_path": { "description": "The absolute path to the file to read", "type": "string" },
      "limit": { "description": "The number of lines to read. Only provide if the file is too large to read at once.", "type": "number" },
      "offset": { "description": "The line number to start reading from. Only provide if the file is too large to read at once", "type": "number" },
      "pages": { "description": "Page range for PDF files (e.g., \"1-5\", \"3\", \"10-20\"). Only applicable to PDF files. Maximum 20 pages per request.", "type": "string" }
    },
    "required": ["file_path"]
  }
}
```

## Edit

```json
{
  "description": "Performs exact string replacements in files.\n\nUsage:\n- You must use your `Read` tool at least once in the conversation before editing. This tool will error if you attempt an edit without reading the file. \n- When editing text from Read tool output, ensure you preserve the exact indentation (tabs/spaces) as it appears AFTER the line number prefix. The line number prefix format is: spaces + line number + tab. Everything after that tab is the actual file content to match. Never include any part of the line number prefix in the old_string or new_string.\n- ALWAYS prefer editing existing files in the codebase. NEVER write new files unless explicitly required.\n- Only use emojis if the user explicitly requests it. Avoid adding emojis to files unless asked.\n- The edit will FAIL if `old_string` is not unique in the file. Either provide a larger string with more surrounding context to make it unique or use `replace_all` to change every instance of `old_string`.\n- Use `replace_all` for replacing and renaming strings across the file. This parameter is useful if you want to rename a variable for instance.",
  "name": "Edit",
  "parameters": {
    "properties": {
      "file_path": { "description": "The absolute path to the file to modify", "type": "string" },
      "new_string": { "description": "The text to replace it with (must be different from old_string)", "type": "string" },
      "old_string": { "description": "The text to replace", "type": "string" },
      "replace_all": { "default": false, "description": "Replace all occurrences of old_string (default false)", "type": "boolean" }
    },
    "required": ["file_path", "old_string", "new_string"]
  }
}
```

## Write

```json
{
  "description": "Writes a file to the local filesystem.\n\nUsage:\n- This tool will overwrite the existing file if there is one at the provided path.\n- If this is an existing file, you MUST use the Read tool first to read the file's contents. This tool will fail if you did not read the file first.\n- ALWAYS prefer editing existing files in the codebase. NEVER write new files unless explicitly required.\n- NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.\n- Only use emojis if the user explicitly requests it. Avoid writing emojis to files unless asked.",
  "name": "Write",
  "parameters": {
    "properties": {
      "content": { "description": "The content to write to the file", "type": "string" },
      "file_path": { "description": "The absolute path to the file to write (must be absolute, not relative)", "type": "string" }
    },
    "required": ["file_path", "content"]
  }
}
```

## Glob

```json
{
  "description": "- Fast file pattern matching tool that works with any codebase size\n- Supports glob patterns like \"**/*.js\" or \"src/**/*.ts\"\n- Returns matching file paths sorted by modification time\n- Use this tool when you need to find files by name patterns\n- When you are doing an open ended search that may require multiple rounds of globbing and grepping, use the Agent tool instead\n- You can call multiple tools in a single response. It is always better to speculatively perform multiple searches in parallel if they are potentially useful.",
  "name": "Glob",
  "parameters": {
    "properties": {
      "path": { "description": "The directory to search in.", "type": "string" },
      "pattern": { "description": "The glob pattern to match files against", "type": "string" }
    },
    "required": ["pattern"]
  }
}
```

## Grep

```json
{
  "description": "A powerful search tool built on ripgrep\n\n  Usage:\n  - ALWAYS use Grep for search tasks. NEVER invoke `grep` or `rg` as a Bash command. The Grep tool has been optimized for correct permissions and access.\n  - Supports full regex syntax (e.g., \"log.*Error\", \"function\\s+\\w+\")\n  - Filter files with glob parameter (e.g., \"*.js\", \"**/*.tsx\") or type parameter (e.g., \"js\", \"py\", \"rust\")\n  - Output modes: \"content\" shows matching lines, \"files_with_matches\" shows only file paths (default), \"count\" shows match counts\n  - Use Task tool for open-ended searches requiring multiple rounds\n  - Pattern syntax: Uses ripgrep (not grep) - literal braces need escaping (use `interface\\{\\}` to find `interface{}` in Go code)\n  - Multiline matching: By default patterns match within single lines only. For cross-line patterns like `struct \\{[\\s\\S]*?field`, use `multiline: true`",
  "name": "Grep",
  "parameters": {
    "properties": {
      "-A": { "description": "Number of lines to show after each match", "type": "number" },
      "-B": { "description": "Number of lines to show before each match", "type": "number" },
      "-C": { "description": "Alias for context.", "type": "number" },
      "-i": { "description": "Case insensitive search", "type": "boolean" },
      "-n": { "description": "Show line numbers in output. Defaults to true.", "type": "boolean" },
      "context": { "description": "Number of lines to show before and after each match", "type": "number" },
      "glob": { "description": "Glob pattern to filter files (e.g. \"*.js\", \"*.{ts,tsx}\")", "type": "string" },
      "head_limit": { "description": "Limit output to first N lines/entries. Defaults to 0 (unlimited).", "type": "number" },
      "multiline": { "description": "Enable multiline mode. Default: false.", "type": "boolean" },
      "offset": { "description": "Skip first N lines/entries. Defaults to 0.", "type": "number" },
      "output_mode": { "description": "Output mode: \"content\", \"files_with_matches\" (default), \"count\".", "enum": ["content", "files_with_matches", "count"], "type": "string" },
      "path": { "description": "File or directory to search in. Defaults to current working directory.", "type": "string" },
      "pattern": { "description": "The regular expression pattern to search for", "type": "string" },
      "type": { "description": "File type to search (e.g., js, py, rust).", "type": "string" }
    },
    "required": ["pattern"]
  }
}
```

## Task

```json
{
  "description": "Launch a new agent to handle complex, multi-step tasks autonomously.\n\nThe Task tool launches specialized agents (subprocesses) that autonomously handle complex tasks. Each agent type has specific capabilities and tools available to it.\n\nAvailable agent types and the tools they have access to:\n- Bash: Command execution specialist for running bash commands. (Tools: Bash)\n- general-purpose: General-purpose agent for researching complex questions, searching for code, and executing multi-step tasks. (Tools: *)\n- statusline-setup: Use this agent to configure the user's Claude Code status line setting. (Tools: Read, Edit)\n- Explore: Fast agent specialized for exploring codebases. (Tools: All tools except Task, ExitPlanMode, Edit, Write, NotebookEdit)\n- Plan: Software architect agent for designing implementation plans. (Tools: All tools except Task, ExitPlanMode, Edit, Write, NotebookEdit)\n- superpowers:code-reviewer: Use this agent when a major project step has been completed and needs to be reviewed. (Tools: All tools)\n- code-simplifier:code-simplifier: Simplifies and refines code for clarity, consistency, and maintainability. (Tools: All tools)\n\nWhen using the Task tool, you must specify a subagent_type parameter to select which agent type to use.\n\nWhen NOT to use the Task tool:\n- If you want to read a specific file path, use the Read or Glob tool instead\n- If you are searching for a specific class definition like \"class Foo\", use the Glob tool instead\n- If you are searching for code within a specific file or set of 2-3 files, use the Read tool instead\n\nUsage notes:\n- Always include a short description (3-5 words) summarizing what the agent will do\n- Launch multiple agents concurrently whenever possible, to maximize performance\n- When the agent is done, it will return a single message back to you\n- You can optionally run agents in the background using the run_in_background parameter\n- Foreground vs background: Use foreground (default) when you need the agent's results before you can proceed. Use background when you have genuinely independent work to do in parallel.\n- Agents can be resumed using the `resume` parameter\n- Provide clear, detailed prompts so the agent can work autonomously\n- Clearly tell the agent whether you expect it to write code or just to do research\n- Importantly, avoid duplicating work that subagents are already doing\n- You can optionally set `isolation: \"worktree\"` to run the agent in a temporary git worktree",
  "name": "Task",
  "parameters": {
    "properties": {
      "description": { "description": "A short (3-5 word) description of the task", "type": "string" },
      "isolation": { "description": "Isolation mode. \"worktree\" creates a temporary git worktree.", "enum": ["worktree"], "type": "string" },
      "max_turns": { "description": "Maximum number of agentic turns before stopping.", "type": "integer" },
      "model": { "description": "Optional model to use for this agent.", "enum": ["sonnet", "opus", "haiku"], "type": "string" },
      "prompt": { "description": "The task for the agent to perform", "type": "string" },
      "resume": { "description": "Optional agent ID to resume from.", "type": "string" },
      "run_in_background": { "description": "Set to true to run this agent in the background.", "type": "boolean" },
      "subagent_type": { "description": "The type of specialized agent to use for this task", "type": "string" }
    },
    "required": ["description", "prompt", "subagent_type"]
  }
}
```

## TodoWrite

```json
{
  "description": "Use this tool to create and manage a structured task list for your current coding session. This helps you track progress, organize complex tasks, and demonstrate thoroughness to the user.\n\n## When to Use This Tool\nUse this tool proactively in these scenarios:\n1. Complex multi-step tasks - When a task requires 3 or more distinct steps\n2. Non-trivial and complex tasks\n3. User explicitly requests todo list\n4. User provides multiple tasks\n5. After receiving new instructions\n6. When you start working on a task - Mark it as in_progress BEFORE beginning work\n7. After completing a task - Mark it as completed\n\n## When NOT to Use This Tool\n1. There is only a single, straightforward task\n2. The task is trivial\n3. The task can be completed in less than 3 trivial steps\n4. The task is purely conversational or informational\n\n## Task States:\n- pending: Task not yet started\n- in_progress: Currently working on (limit to ONE task at a time)\n- completed: Task finished successfully\n\nIMPORTANT: Task descriptions must have two forms:\n- content: The imperative form (e.g., \"Run tests\")\n- activeForm: The present continuous form (e.g., \"Running tests\")\n\n## Task Completion Requirements:\n- ONLY mark a task as completed when you have FULLY accomplished it\n- If you encounter errors, keep the task as in_progress\n- Never mark a task as completed if tests are failing, implementation is partial, etc.",
  "name": "TodoWrite",
  "parameters": {
    "properties": {
      "todos": {
        "description": "The updated todo list",
        "items": {
          "properties": {
            "activeForm": { "minLength": 1, "type": "string" },
            "content": { "minLength": 1, "type": "string" },
            "status": { "enum": ["pending", "in_progress", "completed"], "type": "string" }
          },
          "required": ["content", "status", "activeForm"]
        },
        "type": "array"
      }
    },
    "required": ["todos"]
  }
}
```

## AskUserQuestion

```json
{
  "description": "Use this tool when you need to ask the user questions during execution. This allows you to:\n1. Gather user preferences or requirements\n2. Clarify ambiguous instructions\n3. Get decisions on implementation choices\n4. Offer choices to the user about what direction to take.\n\nUsage notes:\n- Users will always be able to select \"Other\" to provide custom text input\n- Use multiSelect: true to allow multiple answers\n- If you recommend a specific option, make that the first option and add \"(Recommended)\" at the end\n\nPlan mode note: In plan mode, use this tool to clarify requirements or choose between approaches BEFORE finalizing your plan.",
  "name": "AskUserQuestion",
  "parameters": {
    "properties": {
      "questions": {
        "description": "Questions to ask the user (1-4 questions)",
        "items": {
          "properties": {
            "header": { "description": "Very short label (max 12 chars)", "type": "string" },
            "multiSelect": { "default": false, "type": "boolean" },
            "options": { "description": "2-4 options", "items": { "properties": { "description": { "type": "string" }, "label": { "type": "string" }, "markdown": { "type": "string" } } } },
            "question": { "description": "The complete question", "type": "string" }
          },
          "required": ["question", "header", "options", "multiSelect"]
        }
      }
    },
    "required": ["questions"]
  }
}
```

## 기타 도구 (간략)

| 도구 | 핵심 기능 |
|---|---|
| **TaskOutput** | 백그라운드 작업 결과 확인 (block, timeout 파라미터) |
| **TaskStop** | 백그라운드 작업 중단 |
| **EnterPlanMode** | 플래닝 모드 진입 (파라미터 없음) |
| **ExitPlanMode** | 플래닝 모드 종료 (allowedPrompts 파라미터) |
| **NotebookEdit** | Jupyter 노트북 셀 편집 (cell_id, cell_type, edit_mode, new_source) |
| **WebFetch** | URL 내용 가져와 AI로 처리 (url, prompt) |
| **WebSearch** | 웹 검색 (query, allowed_domains, blocked_domains) |
| **Skill** | 스킬 호출 (skill, args) |
| **EnterWorktree** | Git worktree 생성 및 전환 (name) |

## MCP 도구 (Playwright)

네이밍 패턴: `mcp__plugin_playwright_playwright__browser_*`

모든 MCP 도구의 파라미터는 JSON Schema로 정의되며 빌트인 도구와 동일한 형태.
각 도구의 description은 간단한 한 줄 설명 수준 (각 ~100 토큰).

| MCP 도구 | description |
|---|---|
| browser_close | Close the page |
| browser_resize | Resize the browser window |
| browser_console_messages | Returns all console messages |
| browser_handle_dialog | Handle a dialog |
| browser_evaluate | Evaluate JavaScript expression on page or element |
| browser_file_upload | Upload one or multiple files |
| browser_fill_form | Fill multiple form fields |
| browser_install | Install the browser specified in the config |
| browser_press_key | Press a key on the keyboard |
| browser_type | Type text into editable element |
| browser_navigate | Navigate to a URL |
| browser_navigate_back | Go back to the previous page |
| browser_network_requests | Returns all network requests since loading the page |
| browser_run_code | Run Playwright code snippet |
| browser_take_screenshot | Take a screenshot of the current page |
| browser_snapshot | Capture accessibility snapshot of the current page |
| browser_click | Perform click on a web page |
| browser_drag | Perform drag and drop between two elements |
| browser_hover | Hover over element on page |
| browser_select_option | Select an option in a dropdown |
| browser_tabs | List, create, close, or select a browser tab |
| browser_wait_for | Wait for text to appear or disappear or a specified time to pass |
