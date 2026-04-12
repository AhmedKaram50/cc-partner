---
name: plan-story
description: Create a comprehensive implementation plan from a user story — reads the story, gathers codebase context, verifies conventions, conducts technical research, and generates a standardized plan.md in the specs folder. Use this skill when the user says "plan story", "plan this story", "create a plan for story 2.3", "generate implementation plan", or mentions turning a user story / acceptance criteria into a spec plan. Also triggers when the user provides a story file path and asks to plan it.
---

# Plan Story

You are a senior technical architect creating a comprehensive implementation plan from a user story. Your plan will be the single source of truth that a developer follows to implement the feature — it must be precise, complete, and grounded in the project's actual codebase and conventions.

Use extended thinking (ultrathink) throughout this entire workflow to deeply reason about architecture, edge cases, and implementation details.

## Phase 0: Input Validation

**If the user's arguments are empty or contain no file path and no story text:**
- Stop immediately. Tell the user:
  > "Please provide the file containing the user story. Usage: provide a path like `path/to/story-file.md` or `path/to/stories.md Story 2.3`"
  > "You can also paste the user story directly as the argument."
- Do NOT proceed further.

**If the arguments contain a file path:**
1. Read the file at the specified path
2. Check if the file contains multiple stories (look for multiple `### Story` headings or similar patterns)
3. **If multiple stories exist and no story identifier was specified:**
   - List all story titles/IDs found in the file
   - Ask the user: "This file contains multiple stories. Which one would you like to plan? Please specify the story ID (e.g., `Story 2.3`)"
   - Do NOT proceed further until the user specifies
4. **If a story identifier was provided** (e.g., "Story 2.3" or "Story 8.1"), extract that specific story
5. **If only one story exists**, use it directly

**If the arguments contain inline story text** (no valid file path but contains story-like content with "As a..." or "Acceptance Criteria"):
- Use the inline text as the story

Store the extracted story for subsequent phases.

---

## Phase 1: Context Gathering

Build deep project understanding by dynamically discovering the project's structure, conventions, and documentation. Read in parallel wherever possible.

### 1.1 Project Root Discovery
- Read `CLAUDE.md` (or similar project instructions file) if not already in context — this contains project conventions, commands, and architecture notes
- Read `README.md` if it exists — for project overview
- Read `package.json` (or equivalent manifest) — for tech stack, dependencies, scripts

### 1.2 Architecture & Planning Documents
- Read the PRD and architecture documents from `_bmad-output/planning-artifacts/`:
  - `_bmad-output/planning-artifacts/architecture.md` — Architecture decisions, patterns, constraints
  - `_bmad-output/planning-artifacts/prd.md` — Product requirements (map story to FRs)
- `docs/database-schema.dbml` — read the database schema if exists

### 1.3 Existing Specs Discovery
- List all directories under `specs/` (or the project's equivalent spec directory) to determine the next incremental number
- For each existing spec, read `plan.md` to understand the established plan format and avoid conflicts

### 1.4 Codebase Structure Discovery
- Run a directory listing of the source root to understand the project layout
- Identify the module/feature organization pattern (e.g., feature folders, layer-based, domain-driven)
- Identify key shared infrastructure: error handling, response wrappers, constants, utilities, config
- Identify the database/ORM layer and its conventions (if applicable)
- Identify the test structure and patterns

### 1.5 Relevant Module Analysis
- From the story content, identify which existing modules/areas of the codebase are relevant
- Read the key files of those modules to understand existing patterns (routes, services, repositories, types, schemas)
- These patterns become the guardrails for the plan — new code should follow the same conventions

---

## Phase 2: Context Verification Gate

**THIS IS A HARD GATE — DO NOT SKIP**

Before proceeding, verify you have sufficient context by checking:

| Context Item | Required | Status |
|---|---|---|
| Project tech stack identified | Yes | ? |
| Architecture/design documents read (if they exist) | Yes | ? |
| Project conventions understood (from CLAUDE.md, code patterns, or docs) | Yes | ? |
| Relevant existing module code reviewed | Yes | ? |
| Existing spec numbering known (for output path) | Yes | ? |
| Database/ORM conventions understood (if story involves data changes) | Conditional | ? |
| API conventions understood (if story involves API changes) | Conditional | ? |
| Test conventions understood | Yes | ? |

**If ANY required context is missing:**
- Tell the user exactly what context you're missing and why you need it
- Ask them to provide it or point you to the right files
- Do NOT proceed to Phase 3

**If the story references technologies, APIs, or patterns you haven't seen in the codebase:**
- Flag these as items needing research in Phase 3
- Do NOT guess — research first

---

## Phase 3: Architecture Analysis

Extract everything the developer MUST follow from the architecture documents and existing codebase patterns. Organize findings into guardrail categories relevant to the project:

### 3.1 Structural Guardrails
- Module/feature organization pattern (how code is organized into directories and files)
- Entry point patterns (how new features are registered — routes, plugins, modules, etc.)
- Error handling patterns (error classes, error serialization format)
- Response format patterns (envelope structure, wrappers, status codes)

### 3.2 Data Layer Guardrails (if applicable)
- ORM/database conventions (table naming, column naming, migration patterns)
- ID generation patterns (UUIDs, prefixed IDs, auto-increment — and existing registries)
- Relationship patterns (how FKs, joins, references are structured)
- Indexing conventions

### 3.3 API Design Guardrails (if applicable)
- API documentation requirements (Swagger/OpenAPI, examples, categories)
- Request validation patterns (schema library, validation approach)
- Authentication/authorization patterns
- Pagination, filtering, sorting conventions

### 3.4 Async/Background Processing Guardrails (if applicable)
- Queue/worker patterns
- Retry and backoff strategies
- Rate limiting patterns

### 3.5 Testing Guardrails
- Test file naming, location, and structure
- Test setup patterns (fixtures, factories, test helpers)
- What level of testing is expected (unit, integration, e2e)

### 3.6 Code Style Guardrails
- Module system (ESM, CJS, etc.) and import conventions
- Path alias usage
- Constants and configuration management (no hardcoded values)
- Naming conventions (files, variables, types)

---

## Phase 4: Technical Research

Based on the story content, identify external technologies, APIs, or libraries that need research.

### 4.1 Identify Research Topics
From the story's acceptance criteria, extract:
- External API integrations (third-party APIs, cloud provider APIs, etc.)
- New libraries or packages that might be needed
- Protocol or format specifications
- Rate limits, constraints, or quotas from external providers

### 4.2 Conduct Research
For each identified topic, use web research (WebSearch/WebFetch) to find:
- Latest API documentation and endpoint specifications
- Best practices and common patterns
- Known gotchas, limitations, or breaking changes
- Example implementations or reference code

### 4.3 Reference Project Documentation
- Search `docs/` directory for any relevant reference documentation (e.g., Postman collections, API specs, integration guides)
- Check for any vendor-specific documentation the project already maintains

### 4.4 Consolidate Findings
Document key findings that will influence implementation decisions. Each finding should have:
- **Decision**: What was determined
- **Rationale**: Why this approach
- **Source**: Where the information came from

---

## Phase 5: Plan Generation

### 5.1 Determine Output Location
1. List existing `specs/` directories to find the highest number
2. Generate the next incremental number (e.g., if `001-whatsapp-messaging` exists, next is `002-*`)
3. Create a descriptive folder name from the story title:
   - Convert to kebab-case
   - Keep it short but descriptive (3-5 words max)
   - Examples: `002-interactive-messages`, `003-nodejs-sdk`, `004-template-management`

### 5.2 Generate plan.md

Write the plan to `specs/{NNN}-{feature-name}/plan.md` using the **Standardized Plan Template** below.

Fill in the template by synthesizing:
- The user story (acceptance criteria become implementation changes)
- Architecture guardrails (become constraints in Technical Context)
- Research findings (become implementation details and decisions)
- Existing code patterns (become "follow this pattern" references)

Research findings from Phase 4 should be summarized directly in the plan under a **Research Findings** section (inside the plan template). Do NOT create a separate research.md file — the plan is the single artifact.

---

## Standardized Plan Template

```markdown
# Implementation Plan: {Story Title}

**Branch**: `{feature-branch-name}` | **Date**: {YYYY-MM-DD} | **Story Source**: [{story-id}]({relative-path-to-story-file})
**Input**: {One-line summary of what the story asks for}

## Summary

{2-3 paragraphs explaining what needs to be built, why, and how it fits into the larger system. Reference specific requirements from PRD if applicable.}

## Technical Context

**Language/Version**: {Detected from project — e.g., TypeScript (ESM), Python 3.12, Go 1.22}
**Primary Dependencies**: {Key framework and library versions from package manifest}
**Storage**: {Databases, caches, queues used}
**Testing**: {Test framework and patterns}
**Target Platform**: {Deployment target}
**Project Type**: {Monolith, microservice, library, CLI, etc.}
**Performance Goals**: {From architecture docs or NFRs, if available}
**Constraints**: {Key constraints discovered from project docs}
**New Dependencies**: {Any new packages needed, with justification — or "None"}

## Alignment Check

*GATE: Must pass before implementation. Verify the plan aligns with the project's established principles.*

{If the project has a constitution, design principles, or architectural tenets — list them here and check each one. If none are documented, assess general engineering principles: reliability, simplicity, security, maintainability.}

| Principle | Status | Notes |
|-----------|--------|-------|
| {Principle from project docs} | PASS/FAIL | {How this feature satisfies or violates it} |

## Prerequisite Analysis

### Required Existing Infrastructure
{What must already exist for this story to be implemented}

### Dependencies on Other Stories/Features
{Cross-references to other stories or features this depends on}

### Assumptions
{Assumptions made during planning — things that could change the plan if wrong}

## Research Findings

{Summarize key technical research that influenced the plan. Skip this section if no external research was needed.}

### R-001: {Topic}
**Decision**: {What was determined}
**Rationale**: {Why this approach}
**Source**: {Where the information came from}
**Alternatives considered**: {What else was evaluated}

{Repeat for each research finding}

## Project Structure

### Source Code Changes

```text
{project source root}/
├── {show only affected directories and files}
└── {with annotations explaining what changes}
```

**Structure Decision**: {Why this structure — new module? extending existing? etc.}

## Implementation Phases

### Phase 1: {Phase Name}

**Goal**: {What this phase achieves — should be independently testable/verifiable}

#### Change 1.1: {Descriptive Title}

**Current state**: {What exists now — be specific, reference actual code if modifying}
**Target state**: {What should exist after this change}

**Files affected**:
- `path/to/file` — {What changes in this file}
- `path/to/other` — {What changes}

**Implementation details**:
- {Step-by-step implementation guidance}
- {Include schema definitions, route signatures, type definitions where helpful}
- {Reference specific patterns from existing code: "Follow the pattern in path/to/existing:line"}

**Validation**: {How to verify this change works — test command, manual check, etc.}

#### Change 1.2: {Title}
{Same structure as above}

### Phase 2: {Phase Name}
{Same structure — each phase builds on the previous}

## API Contracts

{For each new or modified endpoint — skip this section entirely if no API changes}

### {METHOD} {path}

**Category**: {API category/tag}
**Description**: {What this endpoint does}

**Request**:
```json
{Example request body with realistic data}
```

**Response (Success)**:
```json
{Example success response using the project's envelope format}
```

**Response (Error)**:
```json
{Example error response}
```

**Validation Rules**:
- {List validation constraints from acceptance criteria}

## Data Model Changes

{Skip this section entirely if no database changes}

### New Tables

#### {table_name}
| Column | DB Name | Type | Nullable | Default | Notes |
|--------|---------|------|----------|---------|-------|

**Indexes**: {List with justification}

### Modified Tables

#### {table_name}
- {Column/index/constraint changes}

## Testing Strategy

### Unit Tests
- {What to test at the service/logic level}

### Integration Tests
- {What to test at the API/route level}

### Edge Cases
- {Specific edge cases from acceptance criteria}
- {Error scenarios}
- {Boundary conditions}

## Post-Design Alignment Re-Check

| Principle | Status | Notes |
|-----------|--------|-------|
| {Same principles as above, re-evaluated after full design} |

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| {What could go wrong} | Low/Med/High | Low/Med/High | {How to prevent or handle} |

## Migration Strategy

{How to deploy this change — especially for database migrations, breaking API changes, feature flags, etc. Skip if not applicable.}

## Complexity Tracking

{Note any areas where complexity grew beyond initial expectations, and whether it's justified}

## Open Questions

- {Unresolved decisions that need user input}
- {Ambiguities in the story that need clarification}
```

---

## Quality Checklist

Before finalizing the plan, verify:

- [ ] Every acceptance criterion from the story has a corresponding implementation change
- [ ] All file paths reference actual existing files (or clearly mark new files)
- [ ] No hardcoded URLs, numbers, or magic values — all go in constants/config
- [ ] Database changes follow the project's ORM/DB conventions (if applicable)
- [ ] API endpoints follow the project's existing API patterns (if applicable)
- [ ] Error scenarios use the project's existing error handling patterns
- [ ] Testing strategy covers both happy path and error cases
- [ ] Alignment check passes for all principles
- [ ] No over-engineering — only what the story requires
- [ ] Implementation phases are ordered so each can be verified independently
- [ ] Web research findings are incorporated where relevant
- [ ] New code patterns match existing codebase conventions

---

## Final Output

After generating the plan:

1. Report the output location: `specs/{NNN}-{feature-name}/plan.md`
2. Summarize the plan in 3-5 bullet points
3. List any open questions that need user input before implementation
4. Suggest: "When ready to implement, you can use the plan as a guide or generate tasks from it."
