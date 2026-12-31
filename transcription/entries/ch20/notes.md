# Notes: ch20, XX. Neue Theorie des Rückstandes in electrischen Bindungsapparaten

PDF 383–394 (printed 367–378). The whole entry, from the heading "XX." to the end of PDF 394, is in
`source/entries/ch20.ptx`. `./scan validate`: clean, every reference has a target.

## What was done

- Pass 1: read every page image with the OCR text (and the library text for PDF 385, where the OCR
  was bad); manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images line by line (the OCR's
  "Electrieität", "konımenden", "Capaeität", "6)" for "3)" in the key, etc. are its errors, not
  the printer's). Every display read from zooms at 300 dpi, doubtful marks at 450–600 dpi.
- Eight numbered articles → sections `ch20-art-1` … `ch20-art-8`, titled as printed. Article
  numbers agree with PreTeXt's (20.1–20.8), so nothing is renumbered.
- Display count checked per page against the scan (see manifest): all match.
- One figure cropped (PDF 389) → `assets/ch20-figure-1.pdf/.svg`, not redrawn.

## Looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 384, Laplace equation in art. 2: third term printed `∂²u/dz²` (upright d), against ∂ in
  the other two terms and in the same equation on PDF 385 and 387.
- PDF 389: "= u_a, u_{−α}, im Innern": the second subscript is a Greek α (compared at 600 dpi with
  the italic a of u_a beside it); u_{−a} is meant.

## Faint marks, kept at their sensible reading (comments in the file)

- PDF 385: a faint speck after "= −ϱ" in the Laplace display before "und": no period written.
- PDF 388: a speck between "eine" and "blosse".
- PDF 390: a raised speck after the closing bracket of the first series ("]·,").
- PDF 391: the ∂ of ∂²u in the first display is broken (looks like a dotted c).
- PDF 393: a raised speck after "Coulomb'sche Gesetz".

## Judgments for the reviewer

1. **Footnote with displays (PDF 385).** The footnote *) to art. 2 sets four formulas as centred
   displays. PreTeXt allows no display in `fn`, so (following ch19's precedent) each is an inline
   `<m>` in `\displaystyle`, with a comment. The footnote mark stands at the end of a display
   ("= 0*)"); the `fn` hangs on the word "oder" that follows the display, with a comment.
2. **Title footnote** moved to the first words of art. 1 ("Herrn Professor Kohlrausch").
3. **"Coulomb-schen" (PDF 384, art. 2)** is split at a line end ("Coulomb-" / "schen"). Written
   "Coulomb'schen", after the entry's mid-line spelling "Coulomb'sche Gesetz" (PDF 393). The
   same split recurs on PDF 393 ("Coulomb-" / "schen Gesetz"), written the same way. Please check.
4. **Small type**: art. 3 is set entirely in small type (Riemann crossed it out in the manuscript,
   as the editors' footnote says). Marked only by a comment.
5. **Results list on PDF 394**: indented lines, each a label in words with its formula on the same
   line, are paragraphs with inline formulas; the two formulas centred on lines of their own are
   `md`.
6. **Fractions in words on PDF 388 and 393** ("(= electromotorische Kraft / Stromintensität)",
   "antelectrische Kraft / Leitungswiderstand") are set within the text lines, so they are inline
   `\dfrac{\text{…}}{\text{…}}`.
7. **Terms**: `antelectrische Kraft` (PDF 386, "(seine antelectrische Kraft)"), `Spannung`
   (PDF 387, art. 3, "in einen Zustand, Spannung, vermöge dessen…", and again PDF 387, art. 4,
   "das Maass einer Ursache, Spannung"), `Spannungscurve` (PDF 388, "d. h. der Curve, deren
   Ordinate … gleich u ist"). Kohlrausch's terms (Gesammtladung, disponible Ladung, Rückstand)
   are given by formulas, not defined in words, and are left plain.
8. **Spaced type**: names (Kohlrausch, Poggendorff, Gauss, Coulomb, Franklin, Jacobi, Weber,
   Ampère, Riess) plain; "erstens", "zweitens" (PDF 390) and "absolutem" (PDF 393) as `em`.
9. **Figure key**: the four lines under the figure are its caption, run on into one line; the ditto
   marks („) of lines 2) and 3) are kept as printed. The panels A, B in the text ("Curve von der
   Form A", "die Form B") are plain `<m>A</m>`, `<m>B</m>`, not links.
10. **Sum limits on PDF 390**: the first series prints Σ with n above and "1, ∞" below, written
    `\sum_{1,\infty}^{n}` as printed; the other sums have no limits.
11. **Integrals written with ∂x** (PDF 388, 389: ∫ϱ ∂x, ∫ϱx ∂x) kept as printed; no comment needed.
12. **ββ, aa, ππ, λλ** written doubled as printed (not squared).
13. ± is printed as + over a bar (PDF 390–392); written `\pm`.

## Conventions to add

- Ditto mark in a figure key or table: kept as the printed glyph „ (no `q`).

## Renumbered divisions

None.

## Left out

Nothing (no `left-out.yml` needed): the entry fills PDF 383–394 exactly.
