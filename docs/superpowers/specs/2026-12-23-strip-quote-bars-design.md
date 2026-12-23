# Strip Claude Code quote bars on paste

Status: approved 2026-12-23.

**Why:** Claude Code prints drafts (letters, messages) as quotes: a margin plus `▎ ` on every line. Removing these by hand after each paste takes a lot of time.

**Goal:** ⌘V gives text that is ready to send.

## Behaviour

- `▎` at the start of a line (after optional whitespace, followed by a space or the line's end) is by itself evidence of terminal text. No hard wrap or minimum width is needed.
- The bar, one space after it and the margin are removed. Blank lines, lists and nested indents stay.
- Hard-wrapped paragraphs inside the quote are joined by the existing rules.
- In a whole copied answer the bars go too; quoted text is never joined with the text around it.
- Fenced code and box drawings inside a quote lose only the bar and margin; their lines are not joined.
- Text that looks like code or data still loses its bars, but its lines are not joined.
- `>` stays (Markdown, mail), and so does `▎` in the middle of a line.
- Text without bars behaves exactly as before.
- One ⌘Z restores the text as copied. Edit ▸ Unwrap Pasted Text turns it off. Text ▸ Unwrap Lines strips bars too.
- The existing 256 KB limit for automatic changes stays.

## Approaches

1. **Extend `TextUnwrap` (picked):** works on plain ⌘V, reuses the undo step, setting and status message.
2. Separate "Remove quote bars" command: predictable, but still a manual step every time.
3. Separate setting: duplicates the existing switch and needs 25 translations.

## Scope

`Sources/EditorCore/TextUnwrap.swift`, core and paste tests (invented text only), one README line. No new UI strings.
