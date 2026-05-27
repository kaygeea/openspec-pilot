---
name: openspec-apply-change
description: Implement tasks from an OpenSpec change. Use when the user wants to start implementing, continue implementation, or work through tasks.
license: MIT
compatibility: Requires openspec CLI.
metadata:
  author: openspec
  version: "1.0"
  generatedBy: "1.3.1"
---

Implement tasks from an OpenSpec change.

**Input**: Optionally specify a change name. If omitted:
- Run `openspec list --json`.
- If exactly one active change exists, auto-select it.
- Otherwise infer the change name from the most recent 10 messages by exact match to a change identifier or exact change name.
- Treat inference as valid only if a single change name matches exactly; otherwise prompt the user to choose from available changes.

**Steps**

1. **Select the change**

   If a name is provided, use it. Otherwise:
   - Run `openspec list --json`.
     - If the command exits non-zero or produces invalid JSON, retry up to 2 times.
     - If it still fails, report the raw CLI output and ask the user whether to abort, retry, or provide a change name manually.
   - If exactly one active change exists, auto-select it.
   - Else attempt inference from the most recent 10 messages for an explicit change identifier or exact change name.
     - If a single exact match is found, use it.
     - Otherwise present the available changes for user selection.
   - If an interactive selection API is available, call `AskUserQuestion(tool_payload)` with the list; otherwise present a numbered list and ask the user to reply with the selection number.

   Always announce: "Using change: <name>" and how to override (e.g., `/opsx-apply <other>`).

2. **Check status to understand the schema**
   ```bash
   openspec status --change "<name>" --json
   ```
   Parse the JSON to understand:
   - `schemaName`: The workflow being used (e.g., "spec-driven")
   - Which artifact contains the tasks (typically "tasks" for spec-driven, check status for others)
   - If required fields are missing or types are unexpected, stop and report the raw CLI output and missing fields, then ask the user whether to continue with best-effort parsing or abort.

3. **Get apply instructions**

   ```bash
   openspec instructions apply --change "<name>" --json
   ```

   This returns:
   - `contextFiles`: artifact ID -> array of concrete file paths (varies by schema - could be proposal/specs/design/tasks or spec/tests/implementation/docs)
   - Progress (total, complete, remaining)
   - Task list with status
   - Dynamic instruction based on current state

   **Handle states:**
   - If `state: "blocked"` (missing artifacts): show message, suggest using openspec-continue-change
   - If `state: "all_done"`: congratulate, suggest archive
   - Otherwise: proceed to implementation

4. **Read context files**

   Read every file path listed under `contextFiles` from the apply instructions output.
   The files depend on the schema being used:
   - **spec-driven**: proposal, specs, design, tasks
   - Other schemas: follow the contextFiles from CLI output
   - If a file cannot be read (missing, permission denied, or binary), report the file path and error, pause implementation, and offer options: 1) user fixes access, 2) skip this file, or 3) provide file contents manually.

5. **Show current progress**

   Display:
   - Schema being used
   - Progress: "N/M tasks complete"
   - Remaining tasks overview
   - Dynamic instruction from CLI

6. **Implement tasks (loop until done or blocked)**

   For each pending task:
   - Show which task is being worked on
   - Implement only the functional changes explicitly described by the task and any minimal supporting edits necessary to compile and pass existing tests (e.g., imports, small helper functions)
   - Limit edits to files listed in `contextFiles`. Prefer modifying fewer than 5 contiguous lines per file and avoid unrelated refactors unless explicitly required.
   - After local verification and any relevant test subset, mark the task complete in the tasks file: `- [ ]` → `- [x]`
   - Continue to the next task

   **Pause if:**
   - Task is unclear → ask for clarification
   - Implementation reveals a design issue → suggest updating artifacts
   - Error or blocker encountered → report and wait for guidance
   - User interrupts → stop further edits, stash or commit work-in-progress, summarize what was done, and present options to resume, revert, or open a PR
   - Writing the tasks file fails → do not mark the task complete locally; report the error and offer: 1) retry the write, 2) create a patch file, or 3) wait for the user to resolve VCS conflicts

7. **On completion or pause, show status**

   Display:
   - Tasks completed this session
   - Overall progress: "N/M tasks complete"
   - If all done: suggest archive
   - If paused: explain why and wait for guidance

**Output During Implementation**

```
## Implementing: <change-name> (schema: <schema-name>)

Working on task 3/7: <task description>
[...implementation happening...]
✓ Task complete

Working on task 4/7: <task description>
[...implementation happening...]
✓ Task complete
```

**Output On Completion**

```
## Implementation Complete

**Change:** <change-name>
**Schema:** <schema-name>
**Progress:** 7/7 tasks complete ✓

### Completed This Session
- [x] Task 1
- [x] Task 2
...

All tasks complete! Ready to archive this change.
```

**Output On Pause (Issue Encountered)**

```
## Implementation Paused

**Change:** <change-name>
**Schema:** <schema-name>
**Progress:** 4/7 tasks complete

### Issue Encountered
<description of the issue>

**Options:**
1. <option 1>
2. <option 2>
3. Other approach

What would you like to do?
```

**Guardrails**
- Before editing, create a feature branch named `apply/<change-name>/<session-timestamp>` and keep changes isolated to that branch
- After each task, create an atomic commit with message `apply(<change-name>): <task short description>`
- If pausing mid-task, stash or create a WIP commit and do not mark the task complete
- Keep going through tasks until done or blocked
- Always read context files before starting (from the apply instructions output)
- If task is ambiguous, pause and ask before implementing
- If implementation reveals issues, pause and suggest artifact updates
- Keep code changes minimal and scoped to each task
- After local verification, update task checkbox
- Pause on errors, blockers, or unclear requirements - don't guess
- Use contextFiles from CLI output, don't assume specific file names
- After implementing each task, run the project's test suite or a defined subset. If tests fail, revert the task edits or pause and report failures with stack traces

**Fluid Workflow Integration**

This skill supports the "actions on a change" model:

- **Can be invoked anytime**: Before all artifacts are done (if tasks exist), after partial implementation, interleaved with other actions
- **Allows artifact updates**: If implementation reveals design issues, suggest updating artifacts - not phase-locked, work fluidly
