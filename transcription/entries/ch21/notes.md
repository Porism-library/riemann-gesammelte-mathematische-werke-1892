# Notes: ch21 (XXI, PDF 395–406)

## What was done
- Pass 1: read every page image with the OCR text beside it. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/ch21.ptx`. Prose comes from the OCR, checked line by line against the page images. Every formula comes from 300–600 dpi zooms (in `zoom/`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No figures, no macros added, no `left-out.yml` (nothing on PDF 395 or 406 lies outside the entry).

## Structure
- The chapter's untitled opening text, up to the small-type passage, is an `introduction`. That covers PDF 395 to the middle of PDF 402. The one printed heading, "Bestimmung der Form der Differentialgleichung." (PDF 402), is an unnumbered `section`, `ch21-sec-form`, which runs to the end. PreTeXt numbers that section; the original does not.
- **Title.** The heading on PDF 395 prints "Zwei allgemeine **Sätze** über ...", but `job.yml`/`survey.yml` say "Lehrsätze". The title follows the page. The running heads also say "Sätze". The survey entry should be corrected.
- The date line "(20. Febr. 1857.)" is a plain paragraph at the head of the introduction.
- **Corollaries.** The two "Corollare" on PDF 400 are set in italic, between „ “, with no heading. They are marked up as `corollary` blocks (standing rule), with the quotation marks kept as `<q>`. The "und:" between them is a paragraph of its own.

## Small type (PDF 401 foot – PDF 402)
The three paragraphs from "Man hat dann nur nöthig scharf aufzufassen" to "… Periodicitätsmoduln darstellen." are printed in small type. This is the passage Weber's footnote says Riemann marked "von hier an nicht richtig". It is kept as ordinary paragraphs, with an `Original` comment marking where it starts. The book has no visible marking for small type yet (see "Conventions to add").

## Equation numbers
Two printed labels: (1) on PDF 396 and (2) on PDF 399. Following the job's rule for books, both are `number="yes"` (PreTeXt's chapter-prefixed numbers), with the printed label in an `Original` comment. Label (2) stands beside the second line of a four-line system, so the number is on that `mrow`.
References to them ("Gleichung (1)", "Bedingung (1)", "Gleichungen (2)") are `xref` with `text="global"`, so they do not print "Gleichung Gleichung".
**Reviewer check:** ch19 instead hand-tags its displays (`\tag{1}`) and cites them with custom text. Choose one practice for the book.

## Judgments for the reviewer (with PDF page)
- **ω vs ϖ** (PDF 403, 405): the letter for the product (x−a)(x−b)… is read as ω. At 600 dpi it has no bar over it. The OCR read it as "&"/"©".
- **X_t** (PDF 403, 405): the subscript is read as t, matching "um t höheren Potenzen" and r_t. It is small and could be mistaken for ι.
- **Bars** (PDF 399, 402): μ̄, ν̄, ϱ̄. The bars are printed slightly to the left of the letters; they are written `\bar{\mu}` and so on.
- **"n . n − 1"** (PDF 402, 403, 404, 405) and "1 . 2 . 3" (PDF 404): the point is on the line, not raised. It is kept as a point (`n \,.\, n - 1`), as ch19 does, rather than `\cdot`.
- **Σ vs ∑** (PDF 402, 405): the page uses a large ∑ in two displays ("∑ ± (y_1 y_2^{(1)} …) …", "∑(r_t + 1) − 1 − rn") and an italic Σ elsewhere. Both are kept as printed: `\sum` for the large one, `\Sigma` for the italic one.
- **Ellipses:** the page has both ". ." and ". . ." (and "· ·" between plus signs). All are written `\ldots` / `\cdots`; see "Conventions to add".
- **Matrices** (PDF 396, 397, 405): rows are transcribed with the commas the page prints. Rows of dots are a row of `\cdot`. The curly braces are `\left\{ … \right\}`.
- **Characteristic** (PDF 398): the column for g has (ϑ) and ϱ, not (γ)/γ-like letters. This was checked at 300 dpi.
- `<term>`: "Klasse" (PDF 396, "als zu einer Klasse gehörig sämmtliche Systeme") and "Charakteristik" (PDF 398, "zur genaueren Charakteristik des Systems … des Ausdrucks … bedienen"). The second is a judgment: the sentence introduces the expression that later text calls "seine Charakteristik".

## Faint or broken marks (kept at the sensible reading)
- PDF 398: in "z_1(x−a)^{−μ_1}, . ˙ ., z_n(…)" the middle dot of the ellipsis is raised. Read as `\ldots` (comment in source).
- PDF 401: the line "Y_n = k y_n + k_1 Y_n^{(1)} + · + k_m Y_n^{(m)}" shows a single dot. Read as `\cdots` (comment in source).
- PDF 397: there is a speck over the n of "nten Grades"; PDF 403 has a speck after "Gleichung", one after the n of "b_n μ", and one above a "+" in the PDF 405 display. Not transcribed.
- PDF 405, matrix first row: "y_1 ," with a worn comma, read as a comma.
- PDF 406: "mn²·" has a speck after the exponent. Not transcribed.

## What looks wrong in the original (kept as printed, with an "As printed" comment)
- PDF 400: "(y_1, y_2, .. y_n)" has no comma before y_n.
- PDF 403: "X_n y + ωX_{n−1}y' + ⋯ ω^n X_0 y^{(n)} = 0" has no plus sign before the last term.
- PDF 405: the matrix's second row "y_2, y_2 … y_2^{(n)}" lacks the prime on its second entry (y_2' is meant).
- Not flagged as misprints, but worth a reviewer's look: PDF 404, "Es werden also zwei Linearfactoren von a_n = 0" (one might expect X_0); and the inequality "s ≦ n − 1" (PDF 406), which follows from "n − s ≥ 1". Both are transcribed as printed.

## Renumbered divisions
None. The only division, the unnumbered section "Bestimmung der Form der Differentialgleichung", gets a PreTeXt number (21.1) that the original does not print. Nothing refers to it.

## Conventions to add
- **Small type** (editorial or "nicht richtig" passages): no visible mark yet. Here it is an `Original` comment before the passage (as anhang-2 does).
- **Two-dot ellipses** ".." and "· ·" are written `\ldots` and `\cdots`, the same as three-dot ones.
- **A point on the line used as a product** ("n . n − 1", "1 . 2 . 3") is kept as a point, `\,.\,`, as ch19 writes it. It is not `\cdot`, which the standing rule keeps for raised points.
- **Editor's footnotes signed "W."** keep the signature inside the `fn` text.
