# Claude Code Tools Reference

> Quick reference for a fresh pwsh session. Each section covers a unique capability.

---

## File Operations

- **Read** — Read any file (text, images, PDFs, Jupyter notebooks). Supports line ranges (`offset`/`limit`) and PDF page ranges.
- **Write** — Create new files or fully overwrite existing ones. Absolute paths only.
- **Edit** — Surgical find-and-replace edits in existing files. Supports `replace_all` for bulk renames. Preferred over Write for modifications.
- **NotebookEdit** — Insert, replace, or delete cells in `.ipynb` Jupyter notebooks by cell index.

## Search & Discovery

- **Glob** — Fast file-name pattern matching (e.g. `**/*.ts`, `src/**/*.ps1`). Returns paths sorted by modification time.
- **Grep** — Ripgrep-powered content search. Modes: `files_with_matches`, `content` (with context lines), `count`. Supports regex, multiline, file-type filters.

## Shell & Execution

- **Bash** — Run any shell command. Persistent working directory, 2-min default timeout (max 10 min). Supports `run_in_background` for long tasks.

## Task Management

- **TaskCreate** — Create structured task items with subject/description for tracking multi-step work.
- **TaskUpdate** — Update status (`pending` / `in_progress` / `completed` / `deleted`), set dependencies (`addBlocks`/`addBlockedBy`), reassign owner.
- **TaskGet** — Retrieve full details of a single task by ID.
- **TaskList** — List all tasks with status summary.
- **TaskOutput** — Read output from a background task (deprecated; prefer `Read` on the output file path).
- **TaskStop** — Kill a running background task by ID.

## Planning & Workflow

- **EnterPlanMode** — Switch to plan mode for non-trivial implementation tasks. Explore codebase, design approach, get user sign-off before coding.
- **ExitPlanMode** — Signal plan is ready for user review/approval.
- **EnterWorktree** — Create an isolated git worktree (separate branch + directory) for sandboxed work.
- **ExitWorktree** — Leave a worktree session. Options: `keep` (preserve on disk) or `remove` (delete).

## Scheduling

- **CronCreate** — Schedule prompts on a cron expression (local timezone). Supports recurring (auto-expires after 7 days) and one-shot reminders. Session-only.
- **CronList** — List all scheduled cron jobs in the current session.
- **CronDelete** — Cancel a scheduled cron job by ID.

## Web & External

- **WebSearch** — Search the web, returns result snippets with URLs. Good for current events, docs, anything beyond training cutoff.
- **WebFetch** — Fetch a URL, convert HTML to markdown, and process with a prompt. Read-only. 15-min cache. Cannot access authenticated pages.
- **RemoteTrigger** — Manage claude.ai remote triggers via API (list, get, create, update, run). OAuth handled automatically.

## Delegation & Agents

- **Agent** — Launch autonomous sub-agents for complex multi-step work. Types:
  - `general-purpose` — Full tool access, multi-step research/coding.
  - `Explore` — Fast codebase exploration (quick/medium/very thorough).
  - `Plan` — Software architect for designing implementation plans.
  - `claude-code-guide` — Answers questions about Claude Code, Agent SDK, and Claude API.
  - `statusline-setup` — Configure Claude Code status line settings.
- Agents can run in foreground (blocking) or background. Use `isolation: "worktree"` for repo-isolated work.

## User Interaction

- **AskUserQuestion** — Present 1-4 multiple-choice questions to the user mid-task. Supports multi-select, previews, and custom "Other" input.

## Skills

- **Skill** — Invoke user-configured skills (slash commands like `/commit`, `/review-pr`). Expands to full prompts.

## Tool Discovery

- **ToolSearch** — Fetch schemas for deferred/lazy-loaded tools by name or keyword search so they become callable.

---

## pwsh Quick Tips

```powershell
# In a fresh pwsh session talking to Claude Code:
# - Ask Claude to read/edit files by absolute path
# - Use Glob patterns for discovery: "find all *.ps1 files under ~/scripts"
# - Prefer Edit over Write for existing files (safer, shows diff)
# - Use Agent(Explore) for broad "where is X in this codebase?" questions
# - Use WebSearch for anything post-May-2025
# - Use CronCreate for "remind me in 30 min" or recurring checks
# - Tasks (TaskCreate/Update) help track multi-step work visibly
```
