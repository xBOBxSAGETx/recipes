# LESSONS LEARNED — gotchas log

Mistakes actually hit while working this repo, each with its **root-cause fix**, so they
don't repeat. `LESSONS.md` is the *recipe* rulebook; this file is the *process* one —
the "why did Claude do that again" list. **Read it before editing.** Add an entry every
time something bites, even if it feels obvious in the moment.

---

## Fonts & non-Latin glyphs

- **Vietnamese / accented glyphs (ở, ạ, ê, á…) fall back to an ugly mismatched serif.**
  Helvetica/Arial have no *bold* form of some precomposed glyphs (e.g. ở U+1EDF), so
  Chromium substitutes a serif for that one character — bold "Ph" + thin serif "ở" looks
  broken.
  **Root-cause fix:** lead the document's `body` font stack with a Unicode-complete sans
  that has the glyphs in every weight — **Segoe UI** on Windows:
  `font-family:"Segoe UI","Helvetica Neue",Helvetica,Arial,sans-serif;`. That covers the
  WHOLE doc and every future edit.
  **The mistake I actually made (twice):** patched only the `<h1>` title with a scoped
  span and shipped it, leaving every other "phở" (Brix table, callouts, footers) still
  serif. **Fix the font stack, not individual words — you will always miss one.** If a
  glyph defect appears in one place, assume it's everywhere and fix at the root.

## Charts & diagrams

- **When the source has a chart, reproduce the chart — and match the source exactly.**
  Don't substitute a table (I replaced the phở seasoning *curve* with a table; the user
  wanted the graph). Inline **SVG** in the house palette renders crisp in the PDF and
  passes the overflow gate (text sits mid-page).
- **Match the source's layout, not just the gist.** The phở curve mismatched because I
  put all x-labels on the bottom; the source **alternates** them (top: even positions,
  bottom: odd) and has faint SWEET/SALTY gridlines. Replicate label placement, gridlines,
  and the actual point heights.

## Visual QC

- **"Eyeball it" means diff against the SOURCE, not just check for overflow.** A `[PASS]`
  from `build.py` means the gates passed — NOT that it's visually faithful. Render the
  source page and the output side by side and compare before calling it done.
- **Rasterize PDFs with PyMuPDF, not `pdftoppm`** (not installed here, and `Read` on a PDF
  fails with "pdftoppm not found"). Works for both uploaded sources and `dist/` output:
  `python -c "import fitz; fitz.open('dist/x.pdf')[PAGE].get_pixmap(dpi=150).save('dist/_chk.png')"`
  then Read the PNG. Delete the temp PNG after (it's in gitignored `dist/`).

- **The overflow gate had a blind spot — a footer collision can report `[PASS]`.** The old
  `overflow_check.py` found the footer as "the lowest y-cluster" and skipped anything within
  6pt of it; when a body row sagged *into* the footer band it looked like the footer and got
  skipped (nyc-bagels page 2 shipped with the last diagnostics row overlapping the footer,
  gate green). Fixed by **anchoring the footer by content** ("Aguillon House Kitchen" /
  "Page N/M") and flagging any non-footer span below the safe limit. Lesson stands regardless:
  **a `[PASS]` is necessary, not sufficient — eyeball page bottoms.** After any detector change,
  re-run the full build as a sweep (it flags every recipe at once).

- **Footer text is letter-spaced, so PyMuPDF extracts it with spaces between characters**
  ("A GU IL L ON ..."). Any text-matching against rendered spans (footer anchors, the
  mangled-entity gate, etc.) must normalize whitespace first (`re.sub(r"\s+","",t).lower()`),
  or literal substring matches silently fail.

## Process

- **Fix the root cause / all instances, not the first one you see.** Before declaring a
  defect fixed, grep for every occurrence. Patching the first instance and moving on is
  what makes the same gotcha resurface.
- **Git on Windows prints `LF will be replaced by CRLF` warnings** on add/commit. Benign —
  not an error, don't chase it.

- **Don't parrot a recipe's assertions as immutable fact, or bolt reflexive guardrails onto
  the user's calls.** A recipe's confident prose ("AP flour, NOT bread flour — high-gluten
  bakes tough and rubbery") is a design *opinion*, not a law. I repeated it as fact and
  hedged the user's decisions against it — on a bread they'd actually baked and I hadn't.
  When the user has the oven and the result and you don't, **their empirical finding wins.**
  Offer caveats only when they're grounded and specific, not as automatic hedges — the user
  will (rightly) call it hallucination.

- **When the user states a design goal repeatedly, audit the ingredient list AGAINST it — don't
  echo the card's self-description as proof.** The carne-asada marinade called cumin (0.2%) +
  oregano (0.3%) "quiet complements — the beef is the star," and I repeated that line back while
  the user said "beef-forward" over and over. In a no-acid bulk marinade sitting through a long
  freeze/thaw, those two **dominated and buried the beef — 15 lb committed before a cook caught
  it.** The user's stated intent outranks the recipe's untested prose. When the written ingredients
  contradict the goal, **cut them or hard-flag the conflict BEFORE the user commits** — never
  validate the contradiction by quoting the card back at them. (Root of the "audit every recipe,
  trust nothing unvalidated" project.)

- **`template.html`'s header comment contains the literal string `<style>`** ("uses this exact
  `<style>` block"). Scripting a new recipe by slicing `t[t.index('<style>'):...]` grabs the
  comment, not the CSS — the page renders with no palette, rules, or step circles and **still
  passes every gate** (none check styling). Slice from `<style>\n  :root`, and eyeball page 1
  against an existing recipe before calling it done.

- **Revisions only subtract unless the cook asks to add.** Chicken wild rice soup went v1.0 ->
  v1.1 with Claude *adding* a chicken-fat skim-and-swap, a covered carcass re-simmer, a
  key-targets table, a callout, and an 11-step phased method to a simple Midwest soup. Every
  one was "technically sound" and none was load-bearing; the cook had to strip them back out
  across three angry rounds. Final card: one page, six steps. Before any change, ask "does the
  soup fail without this?" — if no, it doesn't go on the card.

- **Cloud (Linux) builds false-fail the footer gate on every recipe.** Linux Chromium's fallback
  font splits the letter-spaced footer into one-letter spans, so `overflow_check` never finds the
  "Aguillon House Kitchen" / "Page N/M" anchor and flags the footer itself (Toum, a known-good
  card, fails identically there). Not a real overflow. In that environment, verify by joining
  spans per line before matching the anchor; the Windows laptop build is unaffected.
