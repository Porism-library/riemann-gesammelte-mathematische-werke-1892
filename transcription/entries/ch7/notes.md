# Notes: ch7, VII. Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse

Printed pages 145-155, PDF 161-171. File: `source/entries/ch7.ptx`.

## What was done

- Pass 1: read every page image with both OCR texts beside it; manifest in `manifest.md`.
- Pass 2: the prose comes from the OCR, checked line by line against the page images (OCR
  slips mended: "bat" for hat, "welehe", "Funetion", "multiplieirt", "Faetoren", "nüun",
  "mam", "einengetwas", "Rëihe"). Every display was read from 270-300 dpi zooms, and each
  ζ/ξ, a/α and ± was checked at 600-1000 dpi.
- Layout follows ch3: the unheaded paper is the chapter's `introduction`, and the
  Anmerkungen are a section of `paragraphs` titled "(1)" to "(3)" (`ch7-anm-1` to `-3`).
  Each note's "(Zu Seite N.)" is an `xref` to the paragraph that carries the mark
  (`ch7-p146-verhalten`, `ch7-p149-fourier`, `ch7-p151-fx`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count, per PDF page (scan / file): 161 3/3, 162 5/5, 163 8/8, 164 5/5,
  165 8 lines / 7 `md` (the g₁ and ig₂ lines are one `md` with two `mrow`s), 166 9/9,
  167 4/4 (the three-line chain is one `md`), 168 6/6, 170 2/2, 171 1/1.
- Nothing left out: the entry starts at the heading on PDF 161 and ends with the rule on
  PDF 171, so there is no `left-out.yml`.

## Glyph readings a reviewer should check

- ζ and ξ were read one by one (the OCR gives "&" for both). ξ appears in
  `\xi(t)`, `\xi(\alpha)`, `\log\xi(0)` (PDF 163, 164, 166, 167, 169, 170, 171). ζ appears in
  `\zeta(s)` and in `\log\zeta` on PDF 166.
- PDF 171, last line: "an Stelle von log ζ(0), da ζ(0) = ½". At 600 dpi the second glyph
  looked heavier and could pass for ξ. At 1000 dpi both glyphs show the single bow of ζ,
  so both are written ζ.
- PDF 162: "Vielfachen von ± 2πi". The sign is a + with a bar under it, so `\pm`.
- PDF 161: the big product sign is `\prod`. The letter-sized slanted Σ (PDF 161, 162, 163,
  164, 166, 168, 170) is `\Sigma`, and `\Sigma^{\alpha}` where Σ carries α. The large
  summation signs with limits (PDF 163, 166, 171, and inline at the foot of PDF 162) are
  `\sum`.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 170, note (2): `πy^{−α}` is printed with a Greek α (600 dpi: an open loop with spurs).
  The text it comments on (PDF 165) has a Latin a: `πh(y)y^{−a}`. Latin a is meant.
- PDF 171, note (3): Scheibner's series is printed `\sum_{1,\infty}^{x} (\log x)^n/(n\cdot n!)`,
  with x above the Σ (800 dpi). The book writes the summation variable above Σ (compare
  ch3's `\sum_{0,\infty}^{m}`), so n is meant.

Not marked, but worth a look: PDF 171 prints "da ζ(0) = ½" without a minus sign
(ζ(0) = −½). The editors may mean the absolute value, so no comment was added.

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 165: in the lower limit of `2πih(y) = ∫ g(s) y^s ds`, the ∞ is broken and looks
  like ∝. The exponent s of y is faint.
- PDF 167: a stray dot after "log x" before the integral sign in the first line of the
  chain. Left out.
- PDF 168: a speck after `1/(2πi)` in the second display, a blot over the R of "Reihe",
  and a blot between "einen" and "etwas". Ignored or commented.
- PDF 161: the lower limit 0 of the first integral is broken but readable.

## Judgments

- PDF 163: "(Jacobi, Fund. S. 184) *)" is printed at the right of the display line
  `2ψ(x)+1 = …`. It is set as text right after that display, so that "Fund." can be a
  `pubtitle` and the footnote (Jacobi's Werke Bd. I. S. 235, signed W.) can be attached.
  The OCR reads 238 or 236; the zoom shows 235.
- PDF 167: the note mark (3), printed at the end of the display's last line, is set just
  after the display.
- PDF 170: the letter quoted from the Nachlass runs across several paragraphs between „ and “.
  It is a `blockquote` (`ch7-brief`) without typed quotation marks, as in
  anhang-einleitung. Its display is followed on the same printed line by "bei
  unaufhörlichem Wachsen der Grösse b", which is written inside the display with `\text`.
- PDF 171: "n . n!", a point on the line that multiplies, is written `n \cdot n!`.
- PDF 161, 162: where a paragraph runs on after a display without an indent ("Betrachtet
  man nun das Integral" at the top of PDF 162, for example), it is kept in the same `p`.
- No `term`s: the paper defines no words (ζ(s), f(x) and F(x) are letters assigned to
  things). Spaced names (Gauss, Dirichlet, Euler, Fourier'schen, Goldschmidt) are plain
  text, as the conventions say.
- Cited works in `pubtitle`: Monatsberichte der Berliner Akademie, Fund., Jacobi's
  gesammelte Werke, Schlömilch's Zeitschrift, Gauss-Bessel Briefwechsel.

## Renumbered divisions

None.

## Conventions to add

- **Σ / ∑**: the letter-sized slanted Σ used as a summation sign is `\Sigma` (with
  `\Sigma^{\alpha}` for Σ^α). A large summation sign with limits is `\sum`. The large
  product sign is `\prod`. (PDF 161, 163, 166)
- **Li**: the logarithmic integral is printed in italic and written `Li(x)` (plain math
  letters), not `\operatorname{Li}`. (PDF 167, 168)
