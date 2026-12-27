---
name: "starbloom"
description: "Shows a tree that grows as real work is completed. Use on EVERY task with two or more steps (build, write, design, edit, fix, plan, research, study), even if not asked. Skip chat and \"no tree\"."
---

# Starbloom

Show progress on every task that has steps, without being asked: a text bar for small tasks and a living tree for big ones. The tree begins bare and grows branches and orange blossoms as real work is completed. It reaches full bloom only after the task is finished and checked.

## Works with any AI model

These steps need only the ability to follow instructions. No special tool, plugin or vendor is required.

- Check what you can really do. Never pretend to have a tool.
- If you are unsure, or `assets/starbloom.html` is not available to you, use Mode 3 (text bar). It works in every chat.
- If emoji or block characters do not display, use: `[######----] 3/5 · Writing the tests`
- To use this in an AI without skill support, the person can paste this whole file into its custom instructions, system prompt or project rules file (such as `AGENTS.md`).

## Start

1. If the task has two or more steps, use Starbloom. This includes small edits, redesigns and follow-up changes. Skip only one-step answers, greetings, small talk and requests that say "no tree".
2. Count 2-8 meaningful steps. Adjust the estimate later if the task changes.
3. For 1-4 steps, use Mode 3 (text bar) only. For 5 or more steps, or when the person asks for the tree, pick the first mode below that this environment really supports.
4. Show the tree or bar before the main work, then begin the task.

## Save tokens

- Never read, retype or rewrite `assets/starbloom.html`. Copy or publish the file as it is.
- Reuse the existing Starbloom page and change only its progress record.

The progress record is always:
`{"task":"<short task title>","done":<completed steps>,"total":<step count>,"step":"<short status>"}`
Start with `done` 0 and `step` "Starting".

## Mode 1: Claude artifact

Use when you can create artifacts with database storage.

- Create or update a private **Starbloom** artifact from `assets/starbloom.html`, and declare the database capability (`db`) for it.
- Write the record to `progress/current`.
- At the start of each task, if a tool can open or show an artifact, call it for the Starbloom artifact yourself, so the person does not have to press anything. Opening is a request to the app and may not work. Never say the tree is open unless you know it is; if unsure, give the link once.

## Mode 2: Local web page

Use when you can write files that the person can open in a browser on the same machine.

- Copy `assets/starbloom.html` to a `starbloom/` folder in your working or temporary directory. Do not overwrite files that are not yours.
- Next to it, write `starbloom-progress.js` containing one line:
  `starbloomProgress({"task":"...","done":0,"total":4,"step":"Starting"});`
- Write the record as valid JSON, so quotes in the text are escaped.
- Tell the person the full path of `starbloom.html` and ask them to open it. Open it for them only if your tools can do that. The page checks for updates every 2 seconds.

## Mode 3: Text bar

Use in every other case, including when the person cannot reach your files. Show one short line at the start, halfway and at the finish:

`🌱 [██████░░░░] 3/5 · Writing the tests`

Use 🌱 below 35%, 🌿 below 70%, 🌸 below 100% and 🌳 when complete.

## Update real progress

- Update the record or bar only at the start, about halfway and at the finish.
- Increase `done` only after the work is complete. Never use timers, random increments or simulated progress.
- If the plan changes, update `total` honestly.
- Keep `task` and `step` short, with no private or sensitive details.
- If an update fails, say so and continue the task, using the text bar.

## Finish

After the work is completed and checked, set `done` equal to `total` and `step` to "Complete". Then deliver the result.

## Limits

- Progress shows completed work steps, not the agent's thinking.
- A skill cannot force a side panel or browser to open. Never say the tree is open unless it is.