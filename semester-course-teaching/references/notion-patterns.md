# Notion patterns for course note-taking

This reference covers the Notion API calls used by the semester-course-teaching skill. Read this when you need exact tool names, parameter shapes, math typesetting rules, or patterns for the course structure.

## Tool inventory

The relevant Notion tools (load via `tool_search` if not already in context):

- `notion-search` — find existing pages by query. Use at setup to check if a course page already exists.
- `notion-fetch` — read a page or database by URL. Use at session resume to read the progress tracker, and to inspect rendered output when debugging.
- `notion-create-pages` — create new pages under a parent. Use to build chapter sub-pages and the formula summary page.
- `notion-update-page` — append, replace, or update page content. Use after every teaching batch.

## Math typesetting in Notion (critical)

This is the most common source of broken notes. Read carefully.

### Inline math: `` $`...`$ `` NOT `$...$`

Notion's inline math syntax is **dollar sign + backtick + ... + backtick + dollar sign**:

```
$`\vec{R}_n`$
```

If you write `$\vec{R}_n$` (regular dollar signs only), Notion treats it as plain text. The backslashes get stripped and the user sees literal "vec{R}_n" — broken.

Verify by `notion-fetch`ing a page after writing math content: if you see escaped sequences like `\$vec\{R\}_n\$` in the fetched output, the syntax was wrong.

### Display math: `$$...$$` works as expected

Block-level equations use standard double-dollar:

```
$$
V = \dfrac{1}{2}\sum_{i,j} \mu_i \mu_j
$$
```

Notion renders these as full LaTeX. No special syntax needed.

### Always use `\dfrac`, never `\frac`

`\frac` shrinks fractions in inline contexts and makes them hard to read. `\dfrac` forces display-style sizing — fractions stay full-size everywhere. Use `\dfrac` in both chat and Notion.

`\tfrac` (text-style, intentionally small) is fine for genuinely compact inline fractions like `\tfrac{1}{2}` that should stay small.

### Common LaTeX commands that work in Notion

Standard KaTeX is supported: `\sum`, `\int`, `\partial`, `\nabla`, `\vec{}`, `\hat{}`, `\dot{}`, `\ddot{}`, `\sqrt{}`, `\boxed{}`, `\left( \right)`, `\langle \rangle`, Greek letters (`\alpha`, `\omega`, etc.), `\hbar`, `\to`, `\ldots`, `\cdots`, `\delta_{ij}`, etc.

## Setup: course structure

1. **Search first.** Call `notion-search` with the course name to avoid creating duplicates.
2. **Ask the user for the parent location** — a workspace page, an existing course directory, etc.
3. **Create the formula summary page first.** This is a sibling of (not child of) the chapter pages. Title it something like "公式汇总（考试速查）". Initial content is just an intro paragraph; chapters fill in as you teach.
4. **Create chapter pages lazily.** Don't create all chapter pages upfront — create each one the first time you teach from it. Set the icon to something relevant (e.g., 🔬 for physics, 📐 for math) for visual distinction in the sidebar.

## Per-chapter page structure

Each chapter page starts with:

```
本章主要内容（按 PDF 大节划分）：
- 章首引言：...
- 一、...
- 二、...
- ...

---

## 学习进度追踪
- **当前状态**：...
- **上次讲到**：...
- **下一步**：...

---

# 章首引言（如有 floating content）
...

# 一、[大节标题]
...
## 本节小结
...
## 本节公式汇总（考试用）
> 不含推导，纯结果。按本节讲解顺序排列。
1. ...
2. ...

# 二、[下一个大节]
...

## Q&A
*（学习过程中提出的问题与解答会记录在这里）*
```

## Updating after a teaching batch

The cleanest approach for a chapter page is often `replace_content` rather than `update_content`:

- `update_content` (search-and-replace): good for surgical changes (updating the progress tracker, fixing a typo). Brittle if the old content has been re-rendered by Notion in a different form than you wrote it.
- `replace_content` (whole-page rewrite): good when adding a substantial new section. Less error-prone because you're not pattern-matching against existing content. Cost: you need to include the full previous content in `new_str` to avoid losing it.

**Recommended workflow**:
1. `notion-fetch` the chapter page to get current content
2. Construct the new full content (existing + new section + updated tracker)
3. `notion-update-page` with `replace_content`

## Formula summary page maintenance

The course-level formula summary page is organized:

```
# 第一章 [title]
## 一、[大节]
### 1. [小节 / 公式组]
$$ formula $$
$$ formula $$
### 2. [小节]
$$ formula $$
## 二、[大节]
...

# 第二章 [title]
...
```

After teaching each section, append that section's formulas (same content as the chapter page's "本节公式汇总" block) into the correct chapter → 大节 → 小节 slot. Preserve teaching/derivation order within each slot.

## What to put in Notion vs what to put in chat

- **Chat**: the actual teaching — verbose, conversational, with the teacher voice. Includes back-and-forth with the user.
- **Notion chapter page**: the structured, distilled version of what was taught — organized by PDF section, optimized for later review. Slightly more compact than chat, but still full sentences, not just bullets. Includes formula summary at section end.
- **Notion formula summary page**: pure formulas with minimal labeling, organized for exam cramming.

The Notion notes are not a transcript of the chat. They are review material. Skip filler ("great question!", "let's move on"), keep substance.

## Failure modes to avoid

- **Inline math written as `$...$`**: silently broken in Notion. Always use `` $`...`$ ``.
- **`\frac` instead of `\dfrac`**: fractions render tiny in inline contexts, hard to read.
- **Don't sync after every paragraph.** Sync once per teaching batch (after a full section or set of sections), not per paragraph.
- **Don't silently fail.** If a Notion call errors, tell the user and ask whether to retry. Don't pretend the sync worked.
- **Don't forget to update the formula summary page.** Both the chapter page and the central summary page need the new formulas.

## Q&A section pattern

When the user asks a question mid-lecture, append it to a `## Q&A` section at the bottom of the current chapter page:

```
## Q&A

### Q (本章 第 N 次讨论，讲到 [section] 时): [User's question, lightly cleaned up]
[The answer, in full sentences]
```

These accumulate over the chapter and become some of the highest-value review material.
