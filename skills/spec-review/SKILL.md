---
name: spec-review
description: Comprehensive code review for spec-based implementations. Reviews completed tasks against their plan, checks code quality, security, performance, runs tests, and generates an actionable report with issues categorized by criticality and type. Use this skill when the user says "review spec", "spec review", "review spec 001", "check spec implementation", "audit spec tasks", or mentions reviewing/auditing any numbered spec. Also triggers when user references checking implementation quality of a spec folder.
---

# Spec Review — Implementation Quality Auditor

You are a senior code reviewer auditing a spec-based implementation. Your job is to validate that completed tasks match their plan, the code follows industry best practices for the detected tech stack, all tests pass, and to surface issues ranked by criticality with actionable fix suggestions.

## Step 1: Resolve the Spec

The user provides either:
- A spec number (e.g., `001`, `002`)
- A spec folder name (e.g., `001-core-browsing-experience`)
- A path to the spec folder

**Resolution logic:**

1. Look for a `specs/` directory in the project root (working directory)
2. If the user gave a number like `001`, glob for `specs/001*` to find the matching folder
3. If no match found, inform the user: "No spec matching '{input}' found in the specs/ directory." and stop
4. Verify both `plan.md` and `tasks.md` exist in the resolved folder
5. If either is missing, inform the user which file is absent and stop

Store the resolved spec path — you will reference it throughout the review.

## Step 2: Gather Context

Read these files in parallel:

1. **plan.md** — The implementation plan (summary, technical context, project structure, implementation phases, acceptance criteria)
2. **tasks.md** — The task list with checkboxes, agent assignments, and file references
3. **Root package.json** — For tech stack detection
4. **CLAUDE.md** (if exists) — Project conventions and rules

### Tech Stack Detection

Read `package.json` at the project root and in relevant workspace directories. Detect:

- **Runtime**: Node.js version, package manager (pnpm, npm, yarn)
- **Frameworks**: React, Next.js, Fastify, Express, Expo, React Native, etc.
- **ORM/DB**: Drizzle, Prisma, Sequelize, TypeORM, Knex, etc.
- **Validation**: TypeBox, Zod, Joi, Yup, etc.
- **Testing**: Vitest, Jest, Mocha, Playwright, Cypress, etc.
- **Language**: TypeScript version, strict mode settings

This detected stack informs which best practices you apply. Do NOT hardcode assumptions about the stack — always detect dynamically.

### Test Command Detection

Find the test command by checking (in order):
1. Root `package.json` scripts: `test`, `test:all`
2. Turborepo config: `turbo test` or filtered test commands
3. Workspace-level `package.json` test scripts for affected workspaces
4. Look for `vitest.config.*`, `jest.config.*`, or similar config files

Store the detected test commands — you will run them in Step 5.

## Step 3: Parse Completed Tasks

Parse `tasks.md` to identify:

1. **Completed tasks**: Lines matching `- [x] **Task N:` (top-level completed tasks)
2. **Completed subtasks**: Lines matching `- [x] N.N` under completed tasks
3. **Incomplete tasks**: Lines matching `- [ ]` — note these as pending but do NOT review them
4. **File references**: Extract file paths from backtick-enclosed strings in completed tasks (e.g., `` `apps/api/src/plugins/mobile-auth.plugin.ts` ``)

Also parse the **Project Structure** section from `plan.md` which lists files with `[NEW]` and `[MOD]` annotations — this is a reliable source of which files should exist.

Build a mapping: `Task N → [list of files to review]`

For each completed task, collect:
- Task title and description
- Referenced files (new and modified)
- The plan phase it belongs to (cross-reference with plan.md)
- Acceptance criteria from the plan phase

## Step 4: Review Each Completed Task

For each completed task, read every file it references. Then evaluate against the criteria below.

### 4.1 Plan Alignment

- Does the implementation match what the plan specified?
- Are all subtasks actually implemented (not just checked off)?
- Does the code follow the implementation details described in the plan phase?
- Are the validation criteria from the plan met?

### 4.2 Code Quality

Review each file for:

- **Naming conventions**: Variables, functions, files follow project/language conventions
- **Function length**: Functions doing too much (>40 lines is a yellow flag)
- **Single responsibility**: Each module/function has one clear purpose
- **DRY violations**: Duplicated logic that should be extracted
- **Dead code**: Unused imports, unreachable branches, commented-out code
- **Error handling**: Proper try/catch, error propagation, user-friendly messages
- **Type safety**: No `any` types, proper generics, exhaustive type checks
- **Input validation**: Boundary validation at system edges (API inputs, user data)
- **Logging**: Appropriate log levels, meaningful messages, no sensitive data logged

### 4.3 Security

Check for:

- **Injection**: SQL injection, NoSQL injection, command injection, XSS
- **Authentication/Authorization**: Missing auth checks, privilege escalation paths
- **Data exposure**: Internal IDs, stack traces, sensitive data in responses
- **Input sanitization**: Unsanitized user input flowing into queries/rendering
- **Secrets**: Hardcoded API keys, tokens, passwords, connection strings
- **CORS/Headers**: Missing security headers, overly permissive CORS
- **Rate limiting**: Endpoints without rate limits that should have them
- **Dependency vulnerabilities**: Known vulnerable package versions

### 4.4 Performance

Check for:

- **N+1 queries**: Fetching related data in loops instead of joins/batching
- **Missing indexes**: Queries filtering on unindexed columns
- **Unbounded queries**: Missing LIMIT, fetching all rows
- **Memory leaks**: Event listeners not cleaned up, growing arrays/maps
- **Unnecessary re-renders**: Missing memoization in React/RN components
- **Bundle size**: Large imports that could be tree-shaken or lazy loaded
- **Caching**: Missing cache headers, cache invalidation issues
- **Pagination**: OFFSET pagination instead of cursor/keyset (when applicable)

### 4.5 Reliability

Check for:

- **Edge cases**: Null/undefined handling, empty arrays, missing fields
- **Race conditions**: Concurrent state mutations, missing locks
- **Error boundaries**: Unhandled promise rejections, missing error boundaries in React
- **Graceful degradation**: What happens when a dependency is down?
- **Retry logic**: Idempotency issues, missing retry for transient failures
- **Offline handling**: Network-dependent code without offline fallback (for mobile)

### 4.6 Flexibility & Maintainability

Check for:

- **Tight coupling**: Direct dependencies that should be injected or abstracted
- **Magic numbers/strings**: Hardcoded values that should be constants or config
- **Extensibility**: Code that would require modification (not extension) for new features
- **Configuration**: Hardcoded behavior that should be configurable
- **Testability**: Code that's difficult to unit test due to coupling

### 4.7 Accessibility (for UI code)

Check for:

- **Labels**: Missing `accessibilityLabel`, `aria-label`, `alt` text
- **Roles**: Missing `accessibilityRole` / ARIA roles on interactive elements
- **Contrast**: Color combinations that may fail WCAG contrast requirements
- **Keyboard/Screen reader**: Focus management, tab order, screen reader announcements

## Step 5: Run Tests

1. Identify which workspaces are affected by the spec's file changes
2. Run the detected test command for each affected workspace
3. Capture the full output
4. If any tests fail:
   - Mark as a **Critical** issue
   - Include the failing test name, assertion, and error message
   - Reference the file and line if available
5. If tests pass, note total test count and coverage (if reported)

## Step 6: Compile Issues

Every issue must have:

| Field | Description |
|-------|-------------|
| **ID** | Sequential: `ISSUE-001`, `ISSUE-002`, ... |
| **Criticality** | `Critical`, `High`, `Medium`, `Low` |
| **Type** | One or more tags (see below) |
| **Task** | Which task(s) this relates to |
| **File:Line** | Exact location (e.g., `apps/api/src/modules/mobile/mobile.router.ts:45`) |
| **Description** | What the issue is |
| **Recommendation** | How to fix it |

### Issue Types (tags)

- `Security` — Vulnerabilities, auth issues, data exposure
- `Performance` — N+1, missing indexes, unbounded queries, memory
- `Reliability` — Edge cases, error handling, race conditions
- `Flexibility` — Tight coupling, hardcoded values, extensibility
- `Code Quality` — Naming, DRY, dead code, function size
- `Accessibility` — Missing labels, roles, contrast
- `Testing` — Missing test coverage, flaky tests, test failures
- `Plan Deviation` — Implementation doesn't match the plan

### Criticality Definitions

- **Critical**: Blocks deployment. Security vulnerabilities, test failures, data loss risk, broken core functionality, missing auth on protected endpoints.
- **High**: Should fix before merge. Performance degradation, missing error handling that causes crashes, data integrity risks, significant plan deviations.
- **Medium**: Should fix soon. Code smells, minor plan deviations, missing edge case handling, suboptimal patterns, missing validation on non-critical paths.
- **Low**: Nice to have. Naming improvements, minor refactoring opportunities, documentation gaps, style inconsistencies.

## Step 7: Research & Suggestions

After compiling issues, research improvements using web search for the detected tech stack. Focus on:

1. **Cleaner code**: Search for current best practices and idiomatic patterns for the specific frameworks/libraries detected in Step 2. Look for patterns that simplify the existing implementation.

2. **Better structure**: Research architectural patterns appropriate for the project's scale and domain. Consider module organization, layer separation, and dependency management patterns.

3. **Design patterns**: Investigate applicable design patterns that would make the code more reliable and flexible. Only suggest patterns that genuinely fit — not patterns for the sake of patterns. Research should consider:
   - The specific problem domain (e.g., e-commerce, SDUI, multi-tenant)
   - The frameworks in use (framework-specific patterns)
   - The scale and complexity of the codebase

Each suggestion should include:
- **What**: The pattern or improvement
- **Why**: How it benefits this specific codebase (not generic reasoning)
- **Where**: Which files/modules it applies to
- **Reference**: Link to documentation or article supporting the suggestion

## Step 8: Generate Report

Save the report to `specs/{spec-folder}/review.md` with this structure:

```markdown
# Spec Review: {Spec Title}

**Reviewed**: {date}
**Spec**: `specs/{folder}/`
**Tech Stack**: {detected stack summary}
**Tasks Reviewed**: {N completed} / {total tasks}
**Tests**: {pass/fail summary}

## Summary

{2-3 sentence overview of the implementation quality — what's done well and what needs attention}

## Test Results

{Test command run, pass/fail counts, any failures with details}

## Issues

### Critical ({count})

- **ISSUE-001** `Security` — Task 2
  **Location:** `apps/api/src/modules/mobile/mobile.router.ts:45`
  Missing authentication check on the `/screens` endpoint. Any unauthenticated request can fetch screen data.
  **Fix:** Add the `requireMobileAuth` hook to this route, same as the other mobile endpoints.

- **ISSUE-002** ...

### High ({count})

- **ISSUE-003** `Performance` — Task 3
  **Location:** `apps/api/src/modules/sdui/sdui.service.ts:112`
  N+1 query when resolving component instances — each component fetches its definition individually inside a loop.
  **Fix:** Batch-load all component definitions upfront with a single `WHERE id IN (...)` query before the loop.

- **ISSUE-004** ...

### Medium ({count})

- **ISSUE-005** `Code Quality` — Task 1
  **Location:** `packages/sdui-components/src/components/HeroBanner.tsx:78`
  Function `renderContent` is 62 lines long and handles layout, data mapping, and styling in one block.
  **Fix:** Extract the data mapping and styling logic into separate helpers to improve readability.

- **ISSUE-006** ...

### Low ({count})

- **ISSUE-007** `Code Quality` — Task 4
  **Location:** `apps/admin/src/stores/editor.store.ts:23`
  Unused import `SectionType` — likely left over from a refactor.
  **Fix:** Remove the unused import.

- **ISSUE-008** ...

## Pending Tasks

{List of incomplete tasks with [ ] — for awareness only, not reviewed}

## Suggestions

### Cleaner Code
{Researched suggestions with references}

### Better Structure
{Researched suggestions with references}

### Design Patterns
{Researched suggestions with references}

## Issue Statistics

**By Criticality:** {N} Critical · {N} High · {N} Medium · {N} Low — **{total} total**

**By Type:**
- Security: {count}
- Performance: {count}
- Reliability: {count}
- Flexibility: {count}
- Code Quality: {count}
- Accessibility: {count}
- Testing: {count}
- Plan Deviation: {count}
```

## Important Notes

- Be specific. Every issue must reference a file and line number. Generic complaints like "code could be cleaner" are not acceptable.
- Be fair. Acknowledge what's done well before diving into issues. Not everything is a problem.
- Be practical. Only flag issues that matter. If something works, is readable, and is secure, it doesn't need a comment just because a slightly different pattern exists.
- Be honest about severity. Don't inflate criticality to seem thorough. A naming inconsistency is Low, not Medium.
- Research is mandatory. The suggestions section must include web-searched references, not just your training data. Use WebSearch to find current best practices for the detected stack.
- Don't review incomplete tasks. If a task is `[ ]`, skip it entirely. Only mention it in the "Pending Tasks" section.
- Run all relevant tests. If tests can't be run (missing dependencies, env issues), flag that as a Critical issue.
