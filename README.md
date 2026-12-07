# The Dani Conti Cozy Mysteries

Working manuscripts for Everett Allen's four-book cozy mystery series set in Knife River Cove, Minnesota, on Lake Superior's North Shore.

1. **Crime & Carpaccio** (Summer Harbor Festival)
2. **Specters & Spaghetti** (North Shore Halloween)
3. **Love & Linguini** (Valentine's wedding weekend)
4. **Mistletoe & Marinara** (Christmas Eve Feast of the Seven Fishes)

## How this repo works

Open a Claude Code session on this repo at claude.ai/code and pick **Opus**. That session is the project manager and follows `CLAUDE.md`. It writes a beat sheet for each chapter, hands drafting to the `chapter-writer` agent (Sonnet), updates the continuity log, and sends batches to the `line-editor` agent (Opus).

A good first message for a new session: *"Plan and draft Book 1, Chapter 2."*

## Layout

```
CLAUDE.md                     Project manager instructions
.claude/agents/
  chapter-writer.md           Drafting agent (Sonnet)
  line-editor.md              Editing agent (Opus)
bible/
  series-bible.md             Setting, cast, four-book arc
  style-guide.md              Voice, tone and format rules
  covers/                     Cover art for all four books
continuity/
  continuity-log.md           Everything established so far
templates/
  beat-sheet-template.md
book1-crime-and-carpaccio/
  outline.md                  12-chapter outline and open questions
  recipe.md                   Back-of-book recipe
  beats/                      One beat sheet per chapter
  chapters/                   One file per chapter
```
