---
name: "starbloom"
description: Automatically opens a live Starbloom tree in Claude's artifact side panel for substantial multi-step tasks, then grows it as real work is completed. Use for meaningful build, write, plan, research, fix, or analysis tasks. Skip greetings, small talk, quick one-line answers, and requests that say "no tree".
---

# Starbloom

Give the person a living tree to watch while a substantial task is underway. The tree begins bare and gradually grows branches and orange blossoms as real work is completed. It reaches full bloom only after the task is finished and checked.

## Start immediately

Make Starbloom the first action for every substantial multi-step request. Do not spend time planning in depth, searching, reading files, or loading other skills before starting the tree.

1. Decide whether the request genuinely needs multiple steps. For a quick answer, skip Starbloom and answer normally.
2. Estimate 3–8 meaningful steps. The estimate may be adjusted later if the task changes.
3. Create or update the **Starbloom** artifact in the current conversation using `assets/starbloom.html` as its content. Keep it private. Do this as the first action, before the main task work. Prefer reusing the existing Starbloom artifact when it is available in the current conversation.
4. Create the artifact directly in the conversation so Claude's normal artifact behavior opens it in the side panel automatically. Do not ask the person to open the Artifacts tab, click an artifact card, or press a button. Do not rely on a made-up `open_artifact` or artifact-list tool. If the current Claude environment cannot create an artifact or cannot open it automatically, say so plainly; never pretend it opened.
5. If the artifact database capability is supported in this environment, connect the page to its database and write the initial record to `progress/current`:
   `{"task":"<short task title>","done":0,"total":<step count>,"step":"Starting"}`
   Use the artifact's supported database API. Do not claim the database is connected or a write succeeded unless the environment confirms it.
6. Once the tree is created and the initial progress record is successfully written, begin the actual task.

## Update real progress

After each meaningful step is actually completed, update the same `progress/current` record with:
`{"task":"<short task title>","done":<completed steps>,"total":<step count>,"step":"<short current status>"}`

- Increase `done` only after the corresponding work is complete.
- If the plan changes, update `total` honestly. Do not make progress jump just to look active.
- Keep `task` and `step` short and free of private or sensitive details.
- Do not use timers, random increments, the demo button, or simulated progress.
- If a database update fails, leave the last confirmed progress visible and report the failure honestly.
- If database storage is unavailable, do not invent another live connection. Tell the person that the tree can open but live progress updates are unavailable in this Claude environment, then continue the task normally.

## Finish

After the work is completed and checked, write `done` equal to `total` and set the step to `Complete`. Only then deliver the result.

## Important limitations

- Starbloom is a side-panel artifact, not a replacement for Claude's native Thinking indicator.
- The artifact can appear automatically when Claude creates it in the conversation, but a Skill cannot override Claude's interface or guarantee the side panel opens before Claude begins responding.
- Progress represents completed work steps, not token-by-token internal thinking.
- Never tell the person to click the artifact to make Starbloom start. If automatic artifact creation/opening is unavailable, explain that limitation instead.
