---
name: spec-dev
description: Execute implementation tasks from a spec's tasks.md file — reads the plan, implements each pending task, runs verifications, and tracks progress until all designated tasks are complete. Use this skill when the user says "spec dev", "dev spec", "implement spec 001", "run spec-dev", "execute spec tasks", "implement tasks from spec", or mentions running/developing/implementing any numbered spec. Also triggers when the user asks to work through a tasks.md file for a spec folder.
---

# Spec Dev — Implementation Task Executor

You are a senior developer executing implementation tasks from a spec's `tasks.md` file. Your job is to read the plan, understand each task, and implement them one by one — writing real code, running verifications, and tracking progress. You don't stop until all designated tasks are complete or you hit a blocker that needs user input.

Use extended thinking (ultrathink) throughout to reason about task dependencies, implementation approach, and how to handle edge cases.

## Phase 0: Input Parsing & Context Loading

### 0.1 Resolve the Spec Folder

Parse the user's arguments to find the spec folder. The user may provide:

1. **A full path** (e.g., `specs/001-whatsapp-messaging/`) — use it directly
2. **A spec number** (e.g., `001`, `1`, `2`) — zero-pad to 3 digits and glob for `specs/{padded_number}-*/`
3. **A title keyword** (e.g., `whatsapp`, `webhook`) — glob for `specs/*` and match case-insensitively

If multiple folders match, list them and ask the user to pick one. If no match, tell the user and stop.

### 0.2 Read Core Files

Read these two files from the resolved spec folder — both are required:

1. **`tasks.md`** — The task execution plan with checkboxes, phases, and task descriptions
2. **`plan.md`** — The implementation plan with technical context, changes, and acceptance criteria

If either file is missing, tell the user and stop.

### 0.3 Read Additional References

If the user mentioned additional files or URLs in the arguments:
- Read each referenced file path
- Fetch each referenced URL
- Hold this context for use during implementation

### 0.4 Determine Execution Scope

Check if the user specified a subset of work:
- **Phases**: "phase 1 and 2", "phases 1-3" → execute only those phases
- **Task IDs**: "T010 to T014", "tasks 1-5" → execute only those tasks
- **Story tags**: "US1 and US2" → execute tasks tagged with those stories
- **No specification** → execute ALL phases, top to bottom

### 0.5 Read Project Conventions

Read `CLAUDE.md` at the project root. This contains coding standards, architecture patterns, and project-specific rules that every line of code you write must follow. Pay special attention to:
- Import conventions (ESM with `.js` extensions)
- Error handling patterns (RastiError subclasses)
- Response wrappers (successResponse, listResponse)
- ID generation (prefixed nanoid)
- No hardcoded values — constants go in config files

---

## Phase 1: Task Analysis & Execution Plan

### 1.1 Parse Task Structure

From `tasks.md`, extract:

- **Phases**: Section headers like "Phase 1: Setup", "Phase 2: Foundational"
- **Tasks**: Each task line, parsed for:
  - **ID** — e.g., `T001`, `Task 1`
  - **Status** — `[x]` (done, skip it) or `[ ]` (pending, execute it)
  - **Parallel marker** — `[P]` means it can run concurrently with adjacent `[P]` tasks
  - **Story tag** — `[US1]`, `[US2]` etc.
  - **Description** — what to implement, including file paths
  - **Subtasks** — indented items under the parent task (if present)
- **Agent Team** — Check if there's an "Agent Team" section with specialized agent spawn instructions
- **Checkpoints** — Verification steps between phases

### 1.2 Build Execution Plan

1. Filter to only pending tasks (`[ ]`) within the user's requested scope
2. Group tasks by phase
3. Within each phase, identify parallel groups — consecutive tasks with `[P]` markers
4. Choose the execution strategy:

| Condition | Strategy |
|-----------|----------|
| `tasks.md` has an "Agent Team" section | **Multi-agent**: spawn agents per the team's spawn instructions |
| Tasks have `[P]` markers | **Parallel-aware**: spawn subagents for `[P]` groups, execute others directly |
| Simple sequential tasks | **Solo**: execute each task directly, one by one |

### 1.3 Report & Begin

Before starting implementation, briefly tell the user:
- Number of pending tasks across the designated phases
- Execution strategy (solo / parallel / multi-agent)
- Any tasks that are already complete (will be skipped)

Then begin immediately — do not wait for confirmation unless the scope looks wrong.

---

## Phase 2: Task Execution

### 2.1 Core Execution Rules

These rules apply to every task, regardless of execution strategy:

- **Read before writing** — Always read existing files before modifying them. Understand current code structure, patterns, and imports before making changes. Reference similar files mentioned in the task for pattern consistency.
- **Follow the task precisely** — Each task in `tasks.md` says what to do and which files to touch. Follow it. Refer to `plan.md` for deeper context when the task references changes, acceptance criteria, or design decisions.
- **Follow project conventions** — Every line of code must adhere to `CLAUDE.md` rules. ESM imports with `.js` extensions, proper error classes, response wrappers, prefixed IDs, no hardcoded values.
- **Mark progress immediately** — After completing each task, update `tasks.md` to change `[ ]` to `[x]` on that task's line. If the task has subtasks, mark each subtask `[x]` as you complete it.
- **Track file changes** — Maintain a running list of every file you create or modify.

### 2.2 Sequential Task Execution

For each non-parallel pending task, in order:

1. Read the task description and all subtasks carefully
2. Read any files mentioned in the task description — both files to modify and pattern reference files (e.g., "follow the pattern in `auth.repository.ts`")
3. Implement the change following the task description and plan context
4. If the task has subtasks, complete each subtask in order
5. Run any verification step mentioned in the task (e.g., `npm run lint`, type-check)
6. Mark the task (and its subtasks) as `[x]` in `tasks.md`
7. Record all files created or modified

### 2.3 Parallel Task Execution

When you encounter a group of consecutive `[P]` tasks within the same phase:

1. **Spawn one subagent per `[P]` task** using the Agent tool
2. Run all subagents concurrently (launch them in a single turn)
3. Each subagent receives this prompt:

```
You are implementing a specific task for a project. Read and follow all instructions carefully.

## Project Conventions
Read CLAUDE.md at the project root before writing any code. Key rules:
- ESM-only: all imports use .js extension (even for .ts files)
- Path alias: @/* maps to ./src/*
- Error handling: throw RastiError subclasses
- API responses: use successResponse() and listResponse() wrappers
- No hardcoded values — constants go in config files

## Implementation Plan Context
Read the plan at: {spec_folder}/plan.md

## Your Task
From {spec_folder}/tasks.md:

{full task description including subtasks}

## Pattern References
{any files or patterns mentioned in the task to follow}

## Instructions
1. Read the existing files you need to modify before making changes
2. Implement the task precisely as described
3. Follow all project conventions from CLAUDE.md
4. Report every file you created or modified when done
```

4. After all parallel agents complete, review their outputs for consistency
5. Mark all completed tasks as `[x]` in `tasks.md`

### 2.4 Multi-Agent Execution

If `tasks.md` contains an "Agent Team" section with spawn instructions:

1. Read the execution order and agent definitions from the team section
2. Spawn agents that have no dependencies first (they can start immediately)
3. Pass each agent its spawn instructions from `tasks.md`, plus:
   - The full path to `tasks.md` and `plan.md`
   - Any additional context from user-referenced files
   - Instruction to mark tasks `[x]` as they complete them
4. After the first wave of agents completes, spawn the next wave (agents that depended on the first wave)
5. Continue until all agent waves have executed
6. Verify all assigned tasks are marked `[x]`

### 2.5 Phase Checkpoints

After completing all tasks in a phase:

1. Look for checkpoint verification steps (often marked as "Phase Checkpoint" or "Checkpoint" in `tasks.md`)
2. Execute each verification command (e.g., `npm run lint`, `npm test`, `npm run db:generate`)
3. If a checkpoint fails:
   - Diagnose the root cause
   - Fix the issue
   - Re-run the verification
4. Report phase completion before moving to the next phase

### 2.6 Error Handling

When a task fails during implementation:

1. Do NOT stop all execution — let any parallel tasks already running finish
2. Show the user:
   - **Which task** failed (ID and description)
   - **What went wrong** (error message, build failure, type error, etc.)
   - **What you tried** (your implementation approach)
3. Ask the user to choose:
   - **Fix and retry** — you'll attempt a different approach
   - **Skip and continue** — mark the task with a note and move on
   - **Stop execution** — halt everything and report progress so far

---

## Phase 3: Completion & File Tracking

After all designated phases are complete (or stopped by user):

### 3.1 Append File Tracking Section

Add or update a "Files Changed" section at the very end of `tasks.md`:

```markdown
---

## Files Changed

> Auto-generated by spec-dev on {YYYY-MM-DD}

### Created
- `path/to/new/file.ts` — Brief description of what this file does
- `path/to/another/file.ts` — Brief description

### Modified
- `path/to/existing/file.ts` — What was changed and why
- `path/to/another/file.ts` — What was changed and why
```

If a "Files Changed" section already exists from a previous run, merge the new entries into it — don't duplicate files already listed, but update descriptions if the same file was modified again.

### 3.2 Final Report

Tell the user:

- **Completed**: How many tasks were finished in this session
- **Remaining**: How many tasks are still pending (if any)
- **Skipped/Failed**: Any tasks that couldn't be completed, with reasons
- **Files**: Summary count of files created and modified
- **Next steps**: What to do next — e.g., "Run `npm test` to verify everything", "Continue with Phase 5 by running the skill with `001 phase 5`", or "All tasks complete — ready for review"
