# Manifest: ch7, VII. Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse

Printed pages 145-155, PDF pages 161-171. Riemann's paper (pp. 145-153) and the editors'
Anmerkungen (pp. 154-155).

## 1. Front matter

- Heading on PDF 161: "VII." centred, then the title on two lines, then in small type
  "(Monatsberichte der Berliner Akademie, November 1859)".
- No byline (Riemann's own paper in his collected works); `job.yml` lists no authors.
- No abstract, date, keywords.

## 2. Divisions

| division | id | pages |
|---|---|---|
| paper, unheaded: the chapter's `introduction` | (none) | 145-153 (PDF 161-169) |
| Anmerkungen (spaced heading) | `ch7-anmerkungen` | 154-155 (PDF 170-171) |

Following ch3, the paper without headings is the chapter's `introduction`, so that the
Anmerkungen can follow as a section.

## 3. Numbered items

- No theorems, no numbered equations.
- Editors' note marks in the text: (1) p. 146 (PDF 162), (2) p. 149 (PDF 165), (3) p. 151
  (PDF 167, set at the end of a display line). Notes: `ch7-anm-1`, `ch7-anm-2`, `ch7-anm-3`.
  Note targets ("Zu Seite N"): `ch7-p146-verhalten`, `ch7-p149-fourier`, `ch7-p151-fx`
  (the paragraphs that carry the marks).
- One footnote `*)` on p. 147 (PDF 163), the editor's (signed W.): Jacobi's Werke.
- One unheaded opening paragraph of the Anmerkungen, with a quotation of a letter from the
  Nachlass (`blockquote`, `ch7-brief`).

## 4. Numbering

Book: PreTeXt's chapter numbering. Nothing in this entry is numbered by PreTeXt.

## 5. Macros and notation

No new macros. ζ(s) (`\zeta`) and ξ(t) (`\xi`) as the conventions say; Π is Gauss's
function (`\Pi`); the big product on PDF 161 is `\prod`. A letter-sized slanted Σ is
`\Sigma` (also `\Sigma^{\alpha}`); a large summation sign with limits is `\sum`. `Li` is
printed in italic and written `Li`. ψ is `\psi`.

## 6. Bibliography

None. Works cited in passing, as `pubtitle`: Monatsberichte der Berliner Akademie; Jacobi,
Fund. (Fundamenta nova); Jacobi's gesammelte Werke; Schlömilch's Zeitschrift;
Gauss-Bessel Briefwechsel.

## 7. Figures and tables

None.

## 8. Render risks

None special: `\xi`, `\zeta`, `\Pi`, `\psi`, `\pm`.

## 9. Unreadable

Nothing unreadable. Broken marks: the ∞ of the lower limit `a − ∞ i` on PDF 165 (printed
like ∝); the exponent `s` of `y^s` on PDF 165 is faint; a stray dot after `log x` on PDF
167 and a speck after `1/(2πi)` on PDF 168.

## 10. Looks wrong in the original (kept as printed)

- PDF 170, note (2): `πy^{−α}` with Greek α (600-dpi zoom), where the text on p. 149 has
  Latin `a` (`πh(y)y^{−a}`).
- PDF 171, note (3): the summation sign has `x` above it, where the summation variable is
  `n` (the book writes the summation variable above Σ).

## 11. Judgments

- The parenthetical "(Jacobi, Fund. S. 184) *)", printed at the right of the display line on
  PDF 163, is set as text after the display, so that the title can be a `pubtitle` and the
  footnote can be attached.
- The note mark (3), printed at the end of a display line (PDF 167), is set right after the
  display.
- The letter quoted in the Anmerkungen (PDF 170) spans several paragraphs: a `blockquote`,
  without typed quotation marks (as in anhang-einleitung).
- "n . n!" (PDF 171), a point on the line that multiplies: `n \cdot n!`.
