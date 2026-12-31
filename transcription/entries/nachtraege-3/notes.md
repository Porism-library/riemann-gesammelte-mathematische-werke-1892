# Notes: nachtraege-3, III. Vorlesungen über die hypergeometrische Reihe

PDF 651–676 (printed 69–94). Whole entry transcribed, from the heading on PDF 651 to the end of
the Anmerkungen on PDF 676. `./scan validate`: clean, every reference has its target.

## What was done

- Read every page image; prose taken from `./scan pagetext` and checked against the images;
  every display read from the page image, zoomed at 250–1200 dpi where dense.
- Structure: `introduction` ("(Wintersemester 1858/59.)"), section A, section B with
  subsections 1–9 (empty titles, the printed numbers), and a subsection "Anmerkungen" for the
  editors' notes to B (per the conventions' Anmerkungen rule, `paragraphs` "(n)",
  `nachtraege-3-anm-n`). The notes to A are unnumbered and run in after A, so they are a
  `paragraphs` titled "Anmerkungen" at the end of section A (as nachtraege-2 does).
- Display count checked page by page against the scan (every centred formula is an `md`).
- Six figures cropped (`assets/nachtraege-3-figure-1` … `-6`), with descriptions; not redrawn.
- No text on these pages belongs to another entry, so there is no left-out.yml.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| A. (Über die Definition der P-Funktion durch bestimmte Integrale) | section 1 of chapter III | nachtraege-3-a |
| B. (Über die aus linearen Differentialgleichungen entspringenden Funktionen) | section 2 | nachtraege-3-b |
| B 1. … B 9. | subsections 2.1 … 2.9 (numbers match) | nachtraege-3-b-1 … nachtraege-3-b-9 |
| Anmerkungen (to B), unnumbered in print | subsection 2.10 | nachtraege-3-b-anmerkungen |

nachtraege-2's Anmerkung cites "III, A" with `<!-- XREF: nachtraege-3, A … -->`; its target is
`nachtraege-3-a`.

## Cross-references made

- "(s. auch Vorrede)" (PDF 656) → `xref` to `nachtraege-vorrede`.
- "Werke pag. 81 (76 der ersten Aufl.) unten" (PDF 656): XREF comment to ch4, Art. 7, page 81
  (PDF 97), the paragraph on the integral representation (that paragraph has no `xml:id`);
  first-edition page marked as outside the book.
- "Anmerkung (3) Werke pag. 87 der 2. Aufl." (PDF 656) → `xref` to `ch5-anm-3`, plus an XREF
  comment on "pag. 87".
- "(Zu Seite N.)" in notes (1)–(9) → `xref` to the subsection holding the mark (78 → B 1,
  80 → B 2 and B 3, 82 and 84 → B 5, 86 → B 6, 88 → B 8, 91 and 93 → B 9).

## Kept as printed (looks wrong), each with an "As printed" comment

1. PDF 655: in (−1)^m π P(a,d,c,1−x) = …, the first quotient is ∂P(d, c, b, x)/∂a; the lines
   that follow suggest ∂P(a, b, c, x)/∂a.
2. PDF 662: the line element on the sphere is printed dΘ² + sin Θ² dφ (no square on dφ); the
   next display has dφ².
3. PDF 669: the exponent of (1 − xs) in the P-integral is printed α − β − γ (no leading minus,
   no prime on β); part A (PDF 652) has −α − β′ − γ.

## For the reviewer (readings the page did not fully settle)

1. PDF 657, the formula 0 = sin sπ P₁ + … + sin(s+β+γ+δ)π P₈ = 0: the subscript of the last P
   has closed bowls like an 8 (the third P's 3 is open on the left), on a 1200-dpi zoom; written
   P_8. P_4 is probably meant; the library OCR also reads "P3 … P^". Changes the sense.
2. PDF 657, last note line: "nur aus Versehen geschriebenen 1/8": the small denominator looks
   like an 8 but could be a 3 (same type as item 1); written 1/8.
3. PDF 665: ξ₁ ("den Wert ξ₁ annimmt", "ξ₁ = ½") is an upright glyph that may be a Fraktur 𝔵
   rather than a Greek ξ; written `\xi_1`.
4. PDF 660, z = x^{α−α′} Q(x): the prime on the second α is set low, like a comma; read as α′
   (a broken/misplaced prime), with a comment.

## Faint marks kept at their sensible reading (comments in the source)

- PDF 669: the closing bracket of (1 − s) at the end of the first line of F(s, x) is faint.
- PDF 671: the minus in x^{−1/2} in the formula for K is broken.

## Judgments

- The Anmerkungen to B are a subsection of B (so PreTeXt numbers it 2.10) rather than a third
  chapter-level section; the notes all refer to pages of B.
- "Varia 28", "Varia 26" are in printed German quotation marks: `<q>`.
- `<term>` given to "zusammengesetzt" (PDF 658, "welche man aus diesen zusammengesetzt nennen
  kann"), "elliptischen Integrale erster Gattung" (PDF 671, defined by "Man bezeichnet so die
  Integrale") and "ganzes elliptisches Integral" (PDF 671, "heißt").
- The italic question on PDF 664 ("In welchen Fällen … statt?") is `<em>`.
- `pubtitle` given to the works cited by title in the Anmerkungen (Crelles J., Ges. Abh., Math.
  Ann., Handbuch …, Modulfunktionen, Encyklop. d. math. Wiss., Neumann's "Vorlesungen über
  Abelsche Funktionen", Klein's "Riemanns Theorie der algebraischen Funktionen und ihrer
  Integrale", Gauss's Werke) and to Jacobi's Fundamenta nova (PDF 673). Klein's lithographed
  lectures and Klein–Fricke's lectures in the first paragraph of the notes to B are described,
  not titled, and are left plain.
- Displays that the print sets as two centred lines in one group (∫ = ∫ + ∫ twice on PDF 654;
  α+β+1 = m … and π cos … on PDF 657) are one `md` with two `mrow`s.
- The spellings "That" (PDF 672) beside "Tat" elsewhere, "complexen", "Litteratur",
  "Transcendenten" are kept.

## Conventions to add

- Gauss's Ψ-function (Ψ(n), "das Gaußsche Zeichen"): `\Psi`.
- The P-symbol with its exponents in two rows and the argument after them:
  `P\left(\begin{matrix} \alpha, \beta, \gamma \\ \alpha', \beta', \gamma' \end{matrix}, x\right)`
  when printed with commas (PDF 660); a `pmatrix` when printed as an array with the branch points
  0, ∞, 1 in the top row (PDF 669).
- `tang` as `\operatorname{tang}`; the natural logarithm printed `l` kept as `l` (lx, ls).
