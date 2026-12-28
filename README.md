# 🌸 Starbloom

<p align="center">
  <img src="assets/starbloom.gif" alt="Starbloom tree gradually growing and blooming" width="720">
</p>

<p align="center">
  <strong>A living progress tree for substantial tasks in Claude.</strong><br>
  Watch a bare winter tree grow branches, glow, and blossom as meaningful work is completed.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#requirements-and-limitations">Requirements</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#العربية">العربية</a>
</p>

---

## Why Starbloom?

Long-running AI tasks can feel like a black box. Starbloom adds a calm, visual progress companion: a tree that changes as the task moves forward.

It is designed to make progress easier to follow—not to replace Claude's status indicator, expose private reasoning, or simulate activity.

## How it works

1. **Picks a size:** tasks with 1-4 steps show a short text bar. Tasks with 5 or more steps, or a request for the tree, open a bare tree on a winter night.
2. **Grows with completed work:** branches and warm light appear as meaningful steps are actually finished.
3. **Comes into bloom:** blossoms and fireflies appear at later progress milestones.
4. **Finishes honestly:** the tree reaches full bloom only when the task is complete and checked.

The visual demo above illustrates the tree's stages.

### Progress stages

| Stage | Visual |
|---|---|
| Task begins | Bare tree on a winter night |
| Early progress | Light travels up the branches |
| 35% | Blossoms begin to open |
| 60% | Fireflies appear |
| 100% | Full bloom |

Starbloom skips greetings, small talk, quick answers, and other tasks that do not need multiple steps. You can also say **“no tree”** to skip it for a request.

## Install

Install with the Skills CLI:

```bash
npx skills add nawarc/starbloom
```

Or upload the complete `skills/starbloom` folder as a skill in Claude.

**Important:** keep the folder structure intact. The skill uses the companion asset at `skills/starbloom/assets/starbloom.html`.

## Requirements and limitations

- Three modes: a Claude artifact tree, a local web page tree, or a text bar that works in any chat.
- To save tokens, progress updates only at the start, about halfway and at the finish.
- Live updates in the Claude artifact require the artifact database capability. Without it, the skill uses another mode and never pretends it is connected.
- Starbloom is an artifact shown alongside the conversation. It does not replace Claude's native Thinking indicator.
- Progress reflects completed task steps, not token-by-token internal reasoning.
- Other assistants can follow the instructions, but the animated tree may not appear there.

## Testing

Use the [manual validation checklist](docs/TESTING.md) to check quick-request skipping, artifact startup, real progress updates, completion, database-unavailable behavior, and the `no tree` opt-out in a Claude environment.

## Project structure

```text
starbloom/
├── docs/
│   └── TESTING.md
├── skills/
│   └── starbloom/
│       ├── SKILL.md
│       └── assets/
│           └── starbloom.html
├── assets/
│   └── starbloom.gif
└── README.md
```

## Contributing

Ideas, bug reports, and improvements are welcome. When reporting an issue, include:
- What you expected to happen.
- What happened instead.
- Whether Claude artifacts and artifact database access were available.

Please avoid including private prompts, personal data, or confidential task content in issue reports.

## License

See the repository's license file for usage terms.

---

## العربية

**Starbloom** سكل لـ Claude تعرض شجرة حيّة ترافق المهام الكبيرة متعددة الخطوات.

تبدأ الشجرة عارية في ليلة شتوية، وبعد إنجاز خطوات حقيقية تبدأ الفروع بالإضاءة والزهور بالتفتح، إلى أن تصل إلى الإزهار الكامل عند اكتمال المهمة والتحقق منها.

### شلون تشتغل؟

- تتخطى الأسئلة السريعة والمحادثات البسيطة.
- المهام من خطوة إلى 4 خطوات يظهر لها شريط نصي، والشجرة للمهام من 5 خطوات فأكثر أو عند طلبها.
- تبدأ عند وجود مهمة تحتاج عدة خطوات فعلية.
- يتغير شكل الشجرة بعد إنجاز الخطوات، مو لمجرد مرور الوقت.
- الشجرة داخل Claude تحتاج دعم Artifacts وقاعدة بياناتها، وبدونها تستخدم صفحة محلية أو شريطاً نصياً.

**ملاحظة:** Starbloom ما تعرض التفكير الداخلي ولا تستبدل مؤشر Thinking الأصلي في Claude؛ هي وسيلة بصرية لمتابعة تقدم المهمة.
