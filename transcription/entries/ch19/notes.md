# Notes: ch19, XIX. Versuch einer allgemeinen Auffassung der Integration und Differentiation

Printed pages 353-366, PDF 369-382. File: `source/entries/ch19.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 369 382`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; all mathematics read from
  zooms (in `zoom/`), 600 dpi where a glyph was in doubt. The entry has no divisions: one
  chapter of paragraphs with displays and seven footnotes. Page comments for pages 353-366.
- Pass 3: `./scan validate`: clean, every reference has its target.
- PDF 369 has only this entry's heading and text, and PDF 382 ends with this entry's last
  paragraph, so nothing was left out and there is no `left-out.yml`.

## Structure and numbering

- No byline (Nachlass; the survey lists no authors), recorded in a comment.
- The editors' footnote *) on the title is hung on the first words of the first paragraph
  ("In dem folgenden Aufsatze"), as the skill says, with a comment.
- Two runs of display labels, all written by hand, none `number="yes"` (as ch10 and ch17
  of this book do): `(1)`-`(7)` with `\tag{n}`, `(α)`, `(β)` with `\tag{$\alpha$}`,
  `\tag{$\beta$}`, and `1.`-`14.` with `\tag*{n.}` (no brackets, as printed). References to
  them are `xref text="custom"` with the printed label ("Formel 12.", "Regeln 7 bis 10",
  "Ausdrucks 1.", "Reihe 2." in a footnote, "(4)" etc.). The "(3)" inside the bracket
  "[vermöge (3)]" in display (β), PDF 375, is in the mathematics and cannot be an xref
  (comment in the file).
- Labels 4. and 5. (PDF 380) are one display of two lines, and so are 7.-10.: no words
  stand between them on the page.
- Renumbered divisions: none.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 369, footnote: "Quart. Journ. 1. VI. p. 45—47." The "1." is a digit 1 on a 600-dpi
  zoom; "t. VI." (tome) may be meant.
- PDF 376: "leichstesten" ("leichtesten" is meant).
- PDF 377, last display: the inner denominator is Π(ν − n), where Π(−ν − n) is expected.
  The 600-dpi zoom shows no minus before ν. The bar of that small fraction is too faint to
  see, and is read as a fraction.
- PDF 378: "Entwicklnng" (the u is turned).
- PDF 381, second display: Π(μ − ϱ). The glyph has the closed bowl and descender of ϱ;
  Π(μ − ν) is meant. **Reviewer: please confirm the glyph** (it could be a badly printed ν).
- PDF 382, first display, third line: "∫₀¹ (y^{μ−ν} − y)/(1 − y) dt": dt, where the
  variable is y.
- PDF 382: "wennn".

## Faint or broken marks, kept at their sensible reading (not questions)

- The superscript μ (x^μ, y^{μ−α} …) often prints without its tail, so that it looks like
  a u (e.g. PDF 371, dz/dx = μx^{μ−1}). It is read as μ everywhere, as the text ("die
  Function x^μ") and the coefficient μ beside it require. Comment on PDF 371.
- PDF 370: the h of "nämlich" is broken. PDF 378: a speck over the n of "bezeichnen".
- Specks inside formulas (a dot after b^{μ−α} in (3), PDF 374; a point in "zx^{−μ}.=",
  PDF 373; a dot over the minus in x^{μ−ν}, PDF 381; a dot after the 1 in formula 12.,
  PDF 382) are left out.
- The integral signs of this font have a dot at each end. In formula 2. (PDF 380) the
  integral has the upper limit (n) and no lower limit (the dot at the foot is the glyph's).

## Judgments for the reviewer

- PDF 373: "wenn nur einer derselben ≶ μ/−1 ist". A less-than sign over a greater-than
  sign, then μ set above −1. Written as `\lessgtr \substack{\mu \\ -\,1}`, with a comment.
- PDF 372: "+ ··," (two dots) at the end of the second line of the p x^{−μ} display is
  written `+ \cdot\cdot,` as printed. The four-line display of the two integrals and the
  five-line display after "Substituirt man hierin" are each one `md`, aligned at "=".
- PDF 377 and 378: the big brackets that open on one line and close on the next are
  `\Big(`/`\Bigg(` … `\Bigg)`, since `\left`/`\right` cannot span lines.
- PDF 379, footnote **): the formula is centred as a display in the footnote. PreTeXt
  allows no `md` in a `fn`, so it is an inline `<m>` with `\displaystyle`, with a comment.
  This breaks the rule that every display is an `md`, which cannot be followed here.
- PDF 382, formula 13.: its label stands on a line of its own above the formula. Written as
  a tag on the formula.
- Sums are written with their printed limits, including the reversed ones
  (`\sum_{m=\infty}^{m=1}`, `\sum_{n=\infty}^{n=1}`, `\sum_{n=m}^{n=1}`).
- The inline Σ in "Σk_ν∂_x^ν z h^ν" (PDF 374) is a capital sigma letter, `\Sigma`, not a
  `\sum` operator, as printed.
- PDF 374: "für alle ganzen positiven Werthe von ν = 1/(1 . 2 … ν)" is transcribed as
  printed (k_ν = … is meant by the sense, but the page has "von ν =").
- PDF 376: "Eine Entwicklung", and on PDF 374 "Eine Entwicklung", "Ein System", are
  capitalized but not spaced, so they are plain text. The spaced "Ein" (PDF 377), "Einer"
  (PDF 380), "alle" (PDF 371, 374) and "soll" (PDF 374) are `em`.
- Terms: "Ableitung" (PDF 370, "… Ableitung benennen wollen"), "System von Werthen"
  (PDF 378, spaced "System", "wollen wir … nennen"), "correspondirende Werthe" (PDF 380,
  "sollen … heissen").
- The title footnote: "Note on Riemann's paper „Versuch . . ."" is an `articletitle`
  holding `<q>Versuch <ellipsis/></q>`. „On a doubly infinite Series" is in `<q>`, since
  the page prints its quotation marks. "Mathematische Annalen" and "Quart. Journ." are
  `pubtitle`.
- "fonctions dérivées" (PDF 370): accents read on a zoom (the OCR dropped them).

## Conventions to add

- The product "1 . 2 … p" with a period on the line (PDF 370, 374, 378) is written
  `1\,.\,2\ldots p`. The book has no rule yet for a multiplying point on the baseline (only
  for a raised one).
- Display labels of the form "1." (no brackets) are written `\tag*{1.}`, which keeps them
  apart from a "(1)" run in the same entry.
