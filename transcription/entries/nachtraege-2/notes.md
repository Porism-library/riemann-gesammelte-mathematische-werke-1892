# Notes: nachtraege-2 (II. Die Integrale einer linearen Differentialgleichung zweiter Ordnung in einem Verzweigungspunkt)

Printed pp. 67–68 of the Nachträge, PDF 649–650. The entry fills both pages: it begins at the heading on PDF 649 and ends with the rule after the Anmerkung on PDF 650 (nachtraege-3 begins on PDF 651). Nothing left out but the running head (PDF 650), the signature mark "5*" (PDF 649 foot) and a speck at the top of PDF 649; no left-out.yml needed.

## What was done
- Prose from `./scan pagetext`, checked against the page images; all mathematics read from zooms (256–286 dpi) of both pages.
- Line-end hyphens joined: Differential-/gleichung, posi-/tiven (PDF 649), Publika-/tionen (PDF 650).
- 6 numbered displays (1)–(6) with `number="yes"` and `Original` comments; 10 unnumbered displays. Count per page checked: PDF 649 6 displays, PDF 650 10, same in the file.
- The two references "Gleichung (3)" (PDF 649 foot, PDF 650) are `xref`s to `nachtraege-2-eq-3`.
- `./scan validate`: clean; every reference has its target.

## Judgments for the reviewer
- **Equation numbering** (PDF 649–650): following the job's rule for a book, (1)–(6) are `number="yes"`, so PreTeXt prints its own chapter-prefixed numbers. Some other entries (e.g. anhang-3) write printed labels with `\tag{}` instead; the book should settle one practice.
- **Equation (1)** (PDF 649): two lines with one label centred between them: one `md` holding an `aligned` environment, so that it has one number.
- **Subtitle line** "(Aus einer Vorlesung Wintersemester 1856/57.)" (PDF 649): PreTeXt allows no `subtitle` on a chapter, so it is the first paragraph, with a comment.
- **Anmerkung** (PDF 650): a `paragraphs` titled "Anmerkung"; the printed colon after the spaced head is replaced by PreTeXt's own title punctuation. The signature "W." (flush right in the print, presumably Wirtinger) ends the paragraph, with a comment.
- **Inline sum** "Form Σ_{−∞}^{+∞} b_n(x − a)^n darstellen lassen" (PDF 650) is set within the text line in the print, with limits above and below: `<m>` with `\displaystyle`, not a display.
- **a / α**: base of (x − a) is Latin a (the branch point), the exponents are α; coefficients a_n, a'_n, b_n are Latin. Checked on zooms (PDF 649–650).
- **l(x − a)** (PDF 650): the logarithm is printed as italic l; kept as `l`.
- **e^{−2πiα}** in the z_3 display but **e^{−2απi}** in the "Da nun" display (PDF 650): both as printed.

## Cross-references (XREF comments)
- "III, A" → nachtraege-3, part A (PDF 651).
- "Werke pag. 69, oben" → ch4, page 69 (PDF 85), end of Art. 1 (probably the assumptions on the exponents).
- "pag. 381 … ff." → ch21, page 381 (PDF 397).
- "(64 der 1. Aufl.)", "(359)" → first edition, not in this book.

## Renumbered divisions
None.

## Conventions to add
- An editors' note set as a single run-in "Anmerkung:" (not a numbered list of Anmerkungen) at the end of an entry: a `paragraphs` titled "Anmerkung".
- A parenthetical subtitle line under a chapter title: a first `p` with a comment.

## What looks wrong in the original
Nothing.
