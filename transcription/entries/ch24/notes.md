# Notes: ch24, XXIV. Ueber das Potential eines Ringes

Printed pages 431-436, PDF 447-452. The entry fills these pages from the heading "XXIV." at
the top of PDF 447 down to the closing rule on PDF 452. Nothing on them belongs to another
entry, so there is no `left-out.yml`.

## What was done

- Pass 1: read the six page images beside `./scan pagetext`, and wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the images. Read every display from
  zooms at 270–300 dpi, and the doubtful ε on PDF 449 at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page against the file: 3, 2, 12, 10, 9, 2 (PDF 447–452), all present.

## Structure

- The untitled opening text (PDF 447–448) is the chapter's `introduction`. The articles "1.",
  "2." and "3." are sections with empty titles: `ch24-section-1` to `-3`, which print as 24.1–24.3.
- Equations: the printed (1) is `number="yes"` and shows as (24.1), per the book rule. (I) on
  PDF 449 and (II) on PDF 451 are hand-tagged `\tag{I}` and `\tag{II}` on the `mrow`s
  `ch24-eq-I` and `ch24-eq-II`, and cited by `xref text="custom"`. The page prints no other
  labels: the "(2)" in the OCR of PDF 451 is not on the page.
- Two footnotes on PDF 452: `ch24-fn-1` (*), the editor's, signed "W.") and `ch24-fn-2` (**)).

## Renumbered divisions

- 1. → 24.1 (`ch24-section-1`); 2. → 24.2 (`ch24-section-2`); 3. → 24.3 (`ch24-section-3`).
  No reference in the entry points at them.

## Looks wrong in the original (kept as printed)

- PDF 449, the display for a + r + zi: the denominator prints `1 + ϱ ε^{ψi}`, with ε where
  e is meant (it should be `1 + ϱ e^{ψi}`, as in the line before). Confirmed at 600 dpi.
  It has an "As printed" comment.
- PDF 452: "(Comm. Gott. rec. Vol. II*),)": after the footnote mark the page prints a comma
  and then the closing bracket. Kept as printed, with a comment.

## Judgments for the reviewer

- PDF 447: "Potentials" and "Potentialfunction" are marked `<term>`, since the text gives these
  names ("welche den Namen des Potentials oder der Potentialfunction ... führt").
- PDF 452: the formula for P^{n,m} is set flush left on a line of its own. I made it a display
  (`md`).
- PDF 451: the stacked "cos over sin" before mψ and nφ is `\genfrac{}{}{0pt}{1}{\cos}{\sin}`.
  The build should be checked to see that it renders.
- PDF 450: the three-line display for ∂²V/∂r² + ∂V/(r∂r) is aligned on "=". The second line,
  which starts with "+", is indented with `\qquad`.
- Specks I read as dust, which do not change the meaning: a dot after the second line of the
  μ display and a dot before the last ∂U on that display (PDF 450); a dot after "d²P" in the
  numerator of d²P/d log ϱ² (PDF 451).
- "Einer gegebenen Richtung" (PDF 447) and "Einen anzuführen" (PDF 452) are capitalised on
  the page and kept that way. The spaced names "Fourier'sche" and "Euler" (PDF 451) are plain
  text, per the conventions.
- The editor's initial "W." at the end of footnote *) is set flush right. I appended it to the
  footnote text, as ch21 does.

## Cited works

- `<pubtitle>Comm. Gott. rec.</pubtitle> Vol. II` (PDF 452) and, in the footnote,
  `<pubtitle>Gauss' Werke</pubtitle> Bd. III. S. 131.`

## Conventions to add

- None needed. The relevant existing conventions were applied: ϱ `\varrho`, φ `\varphi`,
  and ε `\varepsilon` for the misprinted epsilon.

## Unreadable

- Nothing.
