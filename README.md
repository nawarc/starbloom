# 🌸 Starbloom

![Starbloom tree blooming](assets/starbloom.gif)

A skill that shows a living tree while Claude works on a big task.
The tree starts bare on a winter night, then lights up, blossoms and reaches full bloom as real steps are finished.

## What you see

| Progress | Tree |
|---|---|
| Start | Winter night |
| Under 35% | Light climbs the tree |
| 35% | Blossoms open |
| 60% | Fireflies arrive |
| 100% | Full bloom |

It skips quick questions. Say "no tree" to turn it off for a request.

## Requirements

Made for Claude with artifacts. Live progress needs artifact database support.
Without it, the tree can open but does not update. Other assistants are not supported or tested.

## Install

```bash
npx skills add nawarc/starbloom
```

Or zip the `skills/starbloom` folder and upload it as a skill in Claude.
Copy the whole folder: the skill needs `assets/starbloom.html`.

---

## بالعربي

سكل تعرض شجرة تكبر وتزهر ويا تقدم Claude بالمهمة الكبيرة.
