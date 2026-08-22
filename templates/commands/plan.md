---
description: Execute the implementation planning workflow using the plan template to generate design artifacts.
handoffs:
  - label: Create Tasks
    agent: speckit.tasks
    prompt: Break the plan into tasks
    send: true
  - label: Create Checklist
    agent: speckit.checklist
    prompt: Create a checklist for the following domain...
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
  py: scripts/python/setup_plan.py --json
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Pre-Execution Checks

**Check for extension hooks (before planning)**:
- Check if `.specify/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_plan` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Wait for the result of the hook command before proceeding to the Outline.
    ```
    After emitting the block above you MUST actually invoke the hook and wait for it to finish before continuing. Run it the same way you would run the command yourself in this agent/session (the invocation may differ from the literal `{command}` id shown above, e.g. a skills-mode agent runs it as `/skill:speckit-...` or `$speckit-...`). Emitting the block alone does not run the hook.
- If no hooks are registered or `.specify/extensions.yml` does not exist, skip silently

## Outline

1. **Setup**: Run `{SCRIPT}` from repo root and parse JSON for FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH. For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

2. **Load context**: Read FEATURE_SPEC and `/memory/constitution.md`. Load IMPL_PLAN template (already copied).

3. **Execute plan workflow**: Follow the structure in IMPL_PLAN template to:
   - Fill Technical Context (mark unknowns as "NEEDS CLARIFICATION")
   - Fill Constitution Check section from constitution
   - Evaluate gates (ERROR if violations unjustified)
   - Phase 0: Generate research.md (resolve all NEEDS CLARIFICATION)
   - Phase 1: Generate data-model.md, contracts/, quickstart.md
   - Re-evaluate Constitution Check post-design

## Mandatory Post-Execution Hooks

**You MUST complete this section before reporting completion to the user.**

Check if `.specify/extensions.yml` exists in the project root.
- If it does not exist, or no hooks are registered under `hooks.after_plan`, skip to the Completion Report.
- If it exists, read it and look for entries under the `hooks.after_plan` key.
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue to the Completion Report.
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Mandatory hook** (`optional: false`) — **You MUST emit `EXECUTE_COMMAND:` for each mandatory hook**:
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    After emitting the block above you MUST actually invoke the hook and wait for it to finish before continuing. Run it the same way you would run the command yourself in this agent/session (the invocation may differ from the literal `{command}` id shown above, e.g. a skills-mode agent runs it as `/skill:speckit-...` or `$speckit-...`). Emitting the block alone does not run the hook.
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```

## Completion Report

Command ends after Phase 1 design. Report branch, IMPL_PLAN path, and generated artifacts.

## Phases

### Phase 0: Outline & Research

1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

### Phase 1: Design & Contracts

**Prerequisites:** `research.md` complete

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Define interface contracts** (if project has external interfaces) → `/contracts/`:
   - Identify what interfaces the project exposes to users or other systems
   - Document the contract format appropriate for the project type
   - Examples: public APIs for libraries, command schemas for CLI tools, endpoints for web services, grammars for parsers, UI contracts for applications
   - Skip if project is purely internal (build scripts, one-off tools, etc.)

3. **Create quickstart validation guide** → `quickstart.md`:
   - Document runnable validation scenarios that prove the feature works end-to-end
   - Include prerequisites, setup commands, test/run commands, and expected outcomes
   - **Validation environment (house convention)**: all end-to-end validation runs locally — iOS scenarios are driven via **XcodeBuildMCP** on a local Simulator (never raw `xcodebuild build`/`clean`, which the iOS repo forbids); backend is built and run locally against a **temporary database** (local Postgres/H2 for the Java backend, `supabase` local dev for Edge Functions). Cloud test/prod databases are strictly read-only; schema iteration happens only in the local temp DB, and migrations reach the test environment via human-executed scripts. State this environment explicitly in quickstart.md's prerequisites
   - Use links or references to contracts and data model details instead of duplicating them
   - Do not include full implementation code, model/service/controller bodies, migrations, or complete test suites
   - Keep this artifact as a validation/run guide; implementation details belong in `tasks.md` and the implementation phase

4. **Generate visual companion** → `plan-visual.html`:
   - Resolution order for the diagram design system: (1) project KB at `docs/_kb/diagram-design-system.html` with its `theme.css`; (2) bundled fallback at `.specify/templates/kb-visual-guide.html` with `.specify/templates/kb-theme.css`. If neither exists, skip silently
   - Create `plan-visual.html` next to `plan.md`, following the resolved design system exactly: link its stylesheet via a relative path from the output file, reuse its mermaid theme initialization, and only use diagram paradigms defined there
   - Recommended coverage: interface contracts as swimlane sequence diagrams, data model as ER diagram, key flows/branches as top-down flowcharts, phase/priority breakdown as stage-migration diagram
   - **Every diagram MUST pass the design system's pre-draw checklist before you write it.** If the resolved design system has no checklist of its own, apply these: (0) the diagram must show something the prose cannot — drop it otherwise, and use a table for anything with concrete values or a numbered list for linear steps; (1) it matches one named paradigm in the design system; (2) at most 12 nodes — split rather than cramming several items into one node's label; (3) one abstraction level per diagram; (4) every node names a real artifact (file, type, field, endpoint, component) that exists in the plan or codebase — never invent names; (5) every edge carries a verb label whose direction matches the arrow — an unlabeled edge is a defect, and filler verbs like "uses"/"calls" do not count; (6) one consistent flow direction per diagram; (7) avoid crossing edges; (8) color is never the sole encoding and every color used must be explainable; (9) any ID reference (`FR-018`, `R9`) is decoded in the caption; (10) the one-line caption states the diagram's conclusion, not a restatement of its nodes
   - **Mermaid syntax hard rules** (parser-level, not style): quote every node and edge label (`A["Settings (admin)"]`) — unquoted text containing `( ) : , / #`, full-width punctuation, or spaces fails to parse; never use lowercase `end` as a node id; never follow `--` with a bare `o` or `x`; pick one line-break convention per diagram; write subgraphs as `subgraph ID["Label"]`; escape `;` as `#59;` inside sequence messages; `box`/`rect` take `rgb()`/`rgba()`, not hex
   - Prefer the expressive syntax over cramming state into node text: `alt`/`opt`/`par` for sequence branches, `autonumber` for reviewable step numbers, `activate`/`deactivate` for processing spans, `<<choice>>`/`<<fork>>` in state diagrams, and `accTitle:`/`accDescr:` on every diagram
   - Link the companion from plan.md and vice versa

**Output**: data-model.md, /contracts/*, quickstart.md, plan-visual.html (when KB convention exists)

## Key rules

- Use absolute paths for filesystem operations; use project-relative paths for references in documentation
- ERROR on gate failures or unresolved clarifications

## Done When

- [ ] Plan workflow executed and design artifacts generated
- [ ] Extension hooks dispatched or skipped according to the rules in Mandatory Post-Execution Hooks above
- [ ] Completion reported to user with branch, plan path, and generated artifacts
