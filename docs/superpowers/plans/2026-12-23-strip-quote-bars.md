# Strip Quote Bars Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** ⌘V of a quoted Claude Code draft gives clean text, without `▎` and margins.

**Architecture:** `TextUnwrap.Block` strips the bars while parsing lines and remembers each line's quote depth, so quoted and unquoted text never join. Bars alone are enough for `unwrapIfWrapped` to return a result. The paste path in `PlainTextView` stays as it is.

**Tech Stack:** Swift, Swift Testing (core), XCTest (UI).

**Spec:** `docs/superpowers/specs/2026-12-23-strip-quote-bars-design.md`

## Global Constraints

- Test texts are invented, never copied from the user's letters.
- No new UI strings, settings or menu items.
- Text without `▎` behaves exactly as before.
- Leave the user's uncommitted App Store paragraph in `README.md` out of the commit.

## Review Focus

1. Selection starts after the first bar (`Ciao…⏎  ▎ …`): the first line still joins its paragraph.
2. Only one quoted line is copied: its bar goes.
3. A code fence in the quote: bars go, code lines and indents stay.
4. CRLF text: line endings stay.
5. `▎` in the middle of a line, or directly followed by a character: left alone.

### Task 1: Strip bars in `TextUnwrap`

**Files:**
- Modify: `Sources/EditorCore/TextUnwrap.swift`, `README.md` (paste bullet)
- Test: `Tests/EditorCoreTests/TextUnwrapTests.swift`, `Tests/EditorUITests/PasteUnwrapTests.swift`

**Interfaces:** `unwrapIfWrapped(_:) -> String?` and `unwrap(_:) -> String` keep their signatures. Private additions: `Line.quoteDepth: Int`, `Block.hasBars: Bool`.

- [ ] **Step 1: Write the failing tests**

| Test | Input → `unwrapIfWrapped` result |
|---|---|
| `quotedLetterLosesItsBars` | `"  ▎ Hello,\n  ▎\n  ▎ - one;\n  ▎   - nested;\n  ▎\n  ▎ Bye,\n  ▎ Sam"` → `"Hello,\n\n- one;\n  - nested;\n\nBye,\nSam"` |
| `wrappedQuoteIsJoined` | `sentence` wrapped at 80 with indent `"  ▎ "` → `sentence` |
| `selectionStartingAfterTheFirstBar` | the same, with the first line's `"  ▎ "` dropped → `sentence` |
| `singleQuotedLine` | `"  ▎ Hello"` → `"Hello"` |
| `quoteIsNotJoinedWithTextAround` | wrapped `sentence`, then the quoted one, no blank line between → `sentence + "\n" + sentence` |
| `fenceInsideQuoteKeepsItsLines` | `"▎ ```\n▎ let a = 1\n▎     let b = 2\n▎ ```"` → the same lines without `"▎ "` |
| `codeInsideQuoteIsNotJoined` | the existing two-line shell sample, each line prefixed `"  ▎ "` → the two commands on two lines |
| `quoteKeepsWindowsLineEndings` | `"  ▎ One\r\n  ▎ Two"` → `"One\r\nTwo"` |
| `otherBarsAreLeftAlone` | `"a ▎ b"`, `"▎▎▎ 40%"`, `"> quoted\n> text"` → `nil` |

Extend the `wrap` helper so an indent containing `▎` counts as fresh. In `claudeCodeAnswerWithListsQuotesAndMarkerIsUnwrapped`, remove the bars from `expected`. Add `commandStripsBars` (`unwrap("  ▎ Hello")` → `"Hello"`).

UI, `testQuotedPasteLosesItsBarsAndUndoRestoresThem`: paste a short quoted letter; the text is clean; one undo gives the exact original.

- [ ] **Step 2: Run** `swift test --filter 'TextUnwrapTests|PasteUnwrapTests'`. Expected: the new tests and the updated one fail, except `otherBarsAreLeftAlone`.

- [ ] **Step 3: Implement**

  - In `Block.init`, after the margin: drop leading whitespace, `▎` and one space while `▎` is followed by a space or the line's end; count the drops as `quoteDepth`. Measure `width` before stripping, because the bar took up terminal columns.
  - Detect fences on the stripped text. A change of depth closes an open fence. Inside a fence opened outside a quote, bars are content and stay.
  - A first line with no bar, no margin and no `⏺` takes the depth of the second line.
  - `wrapPoints` joins only lines of equal `quoteDepth`; `>` marks are compared as before.
  - `unwrapIfWrapped`: with `hasBars`, skip the two-line minimum and never return nil for lack of wraps. Join only if the width, code and evidence checks pass (one wrap point is enough); otherwise render with no joins.

- [ ] **Step 4: Run** `swift test`. Expected: all pass.
- [ ] **Step 5: README.** In the paste bullet, add that the `▎` bars of quoted Claude Code text are removed.
- [ ] **Step 6: Commit** the spec, plan, code, tests and only that README line: `Strip Claude Code quote bars on paste`.

### Task 2: Check and hand over

- [ ] Run `./scripts/build-app.sh`, paste a quoted sample into the built app, then ⌘Z.
- [ ] Independent review of the branch diff; fix confirmed findings.
- [ ] Open the PR.
