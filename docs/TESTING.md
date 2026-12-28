# Testing Starbloom

This is a manual validation checklist for the Claude environment. It does not claim that the skill has been tested automatically or that every Claude account exposes the same artifact capabilities.

## Before testing

- Use a Claude environment that supports Skills and Artifacts.
- Install the complete `skills/starbloom` folder; do not separate `SKILL.md` from `assets/starbloom.html`.
- Confirm that the artifact database capability is available in the current environment if live updates are being tested.

## Test cases

### 1. Quick request is skipped

1. Start a fresh conversation with Starbloom enabled.
2. Ask a simple question that can be answered in one short response.
3. Confirm that Starbloom does not open.

**Pass:** The assistant answers normally without creating a progress artifact.

### 2. Substantial task starts the tree

1. Ask for a task that needs 5 or more steps, such as planning and implementing a small multi-file project.
2. Confirm that the assistant creates the Starbloom artifact before beginning the main work.
3. Confirm that the initial progress record uses a short task title, `done: 0`, and a positive `total`.

**Pass:** The tree opens and displays the initial state, or the assistant clearly reports that artifact creation is unavailable.

### 3. Progress reflects completed steps

1. Allow the task to proceed through multiple meaningful steps.
2. Check that progress increases only after each corresponding step is complete.
3. Confirm that the task title and current step remain readable.

**Pass:** The tree changes in response to confirmed progress updates, not elapsed time or simulated increments.

### 4. Completion is accurate

1. Let the assistant finish and verify the requested work.
2. Confirm that the final progress update sets `done` equal to `total` only after completion and checking.

**Pass:** Full bloom appears only at actual completion.

### 5. Database unavailable

1. Repeat a substantial-task test in an environment where artifact database access is unavailable, if possible.
2. Confirm that the assistant does not claim live updates are connected.
3. Confirm that it explains the limitation and continues the task normally.

**Pass:** No fake progress or false success message is shown.

### 6. Small task uses the text bar

1. Ask for a task with 2-4 steps.
2. Confirm that only a short text bar appears, at the start, about halfway and at the finish.

**Pass:** No tree page is created.

### 7. User opts out

1. Ask for a substantial task and include the phrase `no tree`.
2. Confirm that Starbloom is skipped for that request.

**Pass:** The assistant respects the opt-out.

## Reporting a bug

When opening an issue, include the test case, expected result, actual result, and whether Claude Artifacts and artifact database access were available. Do not include private prompts, personal data, API keys, or confidential task content.
