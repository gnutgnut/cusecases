# Tool Wins — What Claude Code Can Actually Do

> A non-overlapping taxonomy of 15 end-result outcomes. Each item is a distinct category of value — no two items produce the same kind of result. Use this as a decision tree: "what am I trying to achieve?" then find the matching win.

---

## 1. Codebase Comprehension

**End result:** You understand how unfamiliar code works without reading it yourself.

- Answer "how does X work?" across any language or framework
- Trace execution flow across files, modules, and call chains
- Identify where a concept lives (config, routing, auth, state, etc.)
- Summarize architecture, patterns, and conventions in plain language
- Compare how two parts of the codebase handle the same concern differently

---

## 2. Targeted Code Mutation

**End result:** Existing code is changed precisely, with minimal blast radius.

- Bug fixes — isolate root cause, apply fix, preserve surrounding code
- Rename/refactor a symbol across every occurrence in a file or project
- Swap an implementation detail (e.g. replace one library call with another)
- Update config values, environment variables, feature flags
- Migrate syntax (e.g. class components to hooks, callback to async/await)

---

## 3. Greenfield Generation

**End result:** New files, functions, modules, or projects exist that didn't before.

- Scaffold new components, endpoints, scripts, tests, or entire project structures
- Generate boilerplate (CI configs, Dockerfiles, manifests, gitignore, etc.)
- Write one-off utility scripts for data processing, migration, or automation
- Produce code from a spec, pseudocode, or natural-language description
- Create Jupyter notebooks with working cells

---

## 4. Codebase-Wide Search & Audit

**End result:** A comprehensive answer to "where/how many/which?" across the entire repo.

- Find every usage of a deprecated API, insecure pattern, or hardcoded secret
- Inventory all files matching a structural pattern (e.g. all React components with local state)
- Surface TODO/FIXME/HACK annotations with surrounding context
- Identify dead code, unused exports, or orphan files
- Verify consistency (e.g. "do all API routes validate input?")

---

## 5. Knowledge Retrieval & Synthesis

**End result:** Up-to-date external information is fetched, filtered, and delivered in context.

- Look up current docs, changelogs, or release notes for a library/tool
- Research best practices, security advisories, or migration guides
- Fetch and summarize the content of a specific URL
- Cross-reference local code against external API documentation
- Answer "what's the latest on X?" for anything post-training-cutoff

---

## 6. Multi-Step Orchestration

**End result:** A complex workflow executes end-to-end without manual hand-holding.

- Plan an implementation, get approval, then execute across many files
- Run parallel sub-agents for independent research or validation tasks
- Chain operations: search → read → edit → verify → commit
- Delegate specialized work (exploration, architecture, testing) to purpose-built agents
- Coordinate changes across isolated worktrees for safe experimentation

---

## 7. Git & GitHub Workflow

**End result:** Version control operations are performed correctly without leaving the conversation.

- Stage, commit, and push with well-formed messages
- Create branches, PRs with structured descriptions, and link to issues
- Review diffs, resolve merge conflicts, cherry-pick changes
- Inspect PR comments, CI check status, and issue threads via `gh` CLI
- Manage release workflows and tag management

---

## 8. Automation & Scheduling

**End result:** Things happen on a timer or trigger without you being present.

- Set one-shot reminders ("in 2 hours, check if the deploy succeeded")
- Schedule recurring prompts (e.g. "every morning, summarize overnight CI failures")
- Create and manage remote triggers via the claude.ai API
- Run long commands in the background and get notified on completion

---

## 9. Interactive Decision Support

**End result:** You make a better-informed choice faster because options were structured for you.

- Present trade-off comparisons with pros/cons for architectural decisions
- Surface multiple valid approaches and let you pick before any code is written
- Ask clarifying questions mid-task to avoid wasted work
- Provide side-by-side previews of implementation alternatives
- Break ambiguous requests into concrete, reviewable sub-tasks

---

## 10. Environment & System Operations

**End result:** Your local machine, containers, or dev environment is configured/diagnosed.

- Run shell commands, inspect output, and act on results
- Install dependencies, run builds, execute test suites
- Debug runtime errors by reading logs, stack traces, and process output
- Manage files and directories (create, move, permission changes)
- Validate environment setup (ports, services, env vars, tool versions)

---

## 11. Persistent Context & Memory

**End result:** Future conversations start with relevant context instead of from zero.

- Remember user preferences, role, expertise level, and communication style
- Store project context (who's doing what, why, deadlines, decisions made)
- Record feedback so the same corrections aren't needed twice
- Maintain references to external systems (Linear boards, Slack channels, dashboards)
- Keep a living index of all stored knowledge for fast recall

---

## 12. Documentation & Technical Writing

**End result:** Prose artifacts exist that explain, describe, or instruct — separate from the code itself.

- Generate or update READMEs, changelogs, migration guides, and runbooks
- Write inline doc comments, JSDoc/docstrings, and API endpoint descriptions
- Produce architecture decision records (ADRs) or design docs from existing code
- Draft release notes by summarizing diffs and commit history
- Create onboarding docs that explain project structure for new contributors

---

## 13. Testing & Validation

**End result:** Confidence that code behaves correctly, backed by evidence.

- Write unit, integration, or end-to-end tests for existing or new code
- Generate edge-case test data, fixtures, and mocks
- Run test suites, interpret failures, and pinpoint the failing assertion
- Verify a fix actually resolves the reported bug (reproduce → fix → re-run)
- Check coverage gaps and suggest what's untested

---

## 14. Code Review & Quality Assessment

**End result:** Actionable evaluative feedback on specific code changes.

- Review a diff or PR for bugs, logic errors, race conditions, and security issues
- Flag performance concerns (N+1 queries, unnecessary re-renders, unbounded loops)
- Assess readability, naming, and adherence to project conventions
- Suggest concrete improvements with before/after examples
- Distinguish nitpicks from blocking issues so you can prioritize

---

## 15. Format Translation & Data Conversion

**End result:** The same information reshaped into a different structure or language.

- Convert between data formats (JSON ↔ YAML ↔ TOML ↔ CSV ↔ XML)
- Port logic from one language to another (Python → TypeScript, Bash → PowerShell)
- Transform API responses into type definitions, interfaces, or schemas
- Reshape log files, CLI output, or raw text into structured tables or objects
- Convert between equivalent config syntaxes (e.g. nginx ↔ Caddy, docker-compose v2 ↔ v3)

---

## How to Use This File

When starting a task, ask: **"Which win am I going for?"**

- If the answer maps cleanly to one category, you know which tools and approach to reach for.
- If it spans two or more, break the task into sub-tasks — one per win category.
- If it doesn't fit any, it's either trivial (just do it) or novel (plan first).
