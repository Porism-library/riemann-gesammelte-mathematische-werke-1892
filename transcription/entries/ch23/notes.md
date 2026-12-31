# Notes: ch23, Sullo svolgimento del quoziente di due serie ipergeometriche ...

## What was done

- Pass 1: read PDF 440-446 (page images, OCR text), manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/ch23.ptx`, from the heading on PDF
  440 to the end rule on PDF 446 (ch24 begins on PDF 447). Prose from the OCR checked against
  the page images; every display read from zooms (300-900 dpi).
- Figure: cropped from PDF 444 as `assets/ch23-figure-1.pdf/.svg`, not redrawn.
- Pass 3: `./scan validate` clean; every reference has its target.
- Nothing left out: the OCR's "[set sideways on the page: ...]" lines on PDF 440, 444, 446
  are noise from the page edge, not text; no `left-out.yml` needed.

## Display count (page / scan / file)

440: 2/2; 441: 4/4 (incl. (1), (2)); 442: 3/3; 443: 4/4; 444: 2/2; 445: 4/4; 446: 4/4.
Multi-line groups set as one display with an `mrow` per line (one `md` with `aligned` where
the print gives a single label to several lines).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | 23.1 | ch23-section-1 |
| II. | 23.2 | ch23-section-2 |
| [III.] | 23.3 | ch23-section-3 |

The one reference to a division ("in I. angegebenen Form", PDF 446) is an `xref` to
`ch23-section-1` with custom text "I.".
Equations (1), (2) (PDF 441) become (23.1), (23.2); the references "equazioni (1) e (2)"
(PDF 441) and "equazioni (1)" (PDF 442) are `xref`s.

## Judgments for the reviewer

- PDF 440: the heading's footnote is hung on the first word "Avendo" (no footnote in a title).
- PDF 440, 446: the P-symbol prints a small superscript α on P (`P^{\alpha}`); in (1) on PDF
  441 P has none. Kept as printed. The x is set between the two rows, without a comma.
- PDF 441: reference to the memoir "[Beiträge zur Theorie ... Functionen]" is an `xref` to
  `ch4` whose link text is the printed title; the editor's brackets kept outside it.
- PDF 441: display a, b, c: the editor's bracket opens before the first line and closes after
  "c"; kept inside the display as printed.
- PDF 442: after "A questo scopo s(1−s)/(1−xs)" the page prints ". : ." (dot, colon, dot),
  marking the break; written as text ". : .".
- PDF 444: "so ist zu berechnen ∫₀¹ e^{nf(s)} φ(s) ds für n = ∞" is set in the text line,
  not on its own line: inline. Same for the integrals in the first lines of PDF 446.
- PDF 446: the second integral has limits 1 (below) and 1 (above), as printed (a path from 1
  round 1/x back to 1, per PDF 444).
- PDF 445: φ(σ) = σ^{a+b}(1−x)^{(b+c)/2}, exponent read "a+b" on a 500-dpi zoom.
- PDF 445: in "−n f''(σ)/2 h² = z²" the second prime of f'' is faint; read as f'' (900 dpi),
  as in every other line.
- Spaced "positiv" and "kleiner" (PDF 443) are `em`; spaced "Riemann" (442), "Gauss" (441),
  "Schwarz" (440) plain, per conventions.
- No definitions of terms found in the entry; no `term`.
- Italian apostrophes kept with the printed space ("dell' ordine", "all' espressione").

## Faint marks (not questions)

- PDF 441: speck over "ua" of "continuamente"; no accent.
- PDF 445: small dot after the exponent of e^{−z²} in the last line of the stack; speck,
  not transcribed.

## Looks wrong in the original (kept)

- PDF 441: "divieni" for "diviene" (As-printed comment).

## Conventions to add

- Riemann's P-symbol: `P\left(\begin{matrix} α & β & γ\\ α' & β' & γ'\end{matrix}\; x\right)`,
  with x after the matrix, no comma (book-wide choice still open).
- Editors' square brackets around inserted text are printed characters, kept even inside
  displays.
