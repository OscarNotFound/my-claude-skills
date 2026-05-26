# My Claude Skills

Personal collection of Claude skills for long-term learning and study.

---

## 📚 semester-course-teaching

A skill for teaching semester-length university courses based on PDF lecture slides, with full Notion integration for note-taking and formula summaries.

### What it does

- **Slow, complete teaching** — covers every bullet point, formula, diagram, and footnote in the PDF. Never summarizes when it should explain.
- **Self-adjusting pace** — Claude evaluates its own context capacity before each batch. It teaches as many sub-sections as it can cover *without quality loss*, then pauses. Never rushes through content.
- **Structured Notion notes** — after each teaching batch, syncs structured notes to Notion organized by the PDF's own heading hierarchy (not slide numbers). Each section gets a summary and a formula reference.
- **Exam-ready formula summaries** — every section ends with a numbered formula list in teaching order. A separate course-level "公式汇总（考试速查）" page aggregates all formulas across the whole course, organized by chapter → section → sub-section.
- **Cross-session continuity** — progress is tracked in Notion. At the start of every new conversation, Claude reads the progress tracker and resumes exactly where you left off.

### File structure

```
semester-course-teaching/
├── SKILL.md                        # Core rules and teaching logic
└── references/
    └── notion-patterns.md          # Notion API patterns, math typesetting rules
```

### Key rules baked in

- **Notion inline math syntax**: uses `` $`...`$ `` (not `$...$`) to avoid broken rendering
- **Always `\dfrac` not `\frac`**: fractions render full-size everywhere
- **Formula summaries in teaching order**: numbered sequentially so you can follow along
- **Floating content rule**: chapter intros, transitions, and other content not under any heading are never skipped

### How to install

1. Download `semester-course-teaching.skill` from this repo
2. Go to Claude settings → Skills → Upload
3. Done — Claude will auto-activate this skill whenever you ask it to teach a course from PDF slides

### How to trigger

In a new conversation, say something like:

> "继续我们的固体物理课程。"

> "按这个 PDF 慢慢教我，一节一节来。"

> "教我这门课，不要讲太快，内容不要遗漏。"

Claude will activate the skill, fetch your Notion progress tracker, and resume from where you left off.

### Tested on

- 固体物理学（黄昆著）— 第三章 晶格振动与晶体的热学性质

---

*Skills are personal Claude configurations. This repo contains no private data.*
