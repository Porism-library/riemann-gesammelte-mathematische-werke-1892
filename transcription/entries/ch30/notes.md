# Notes: ch30, XXX. Convergenz der p-fach unendlichen Theta-Reihe

PDF 499-502, printed pages 483-486. The entry has its pages to itself: it begins at the heading
at the top of PDF 499 and ends at the closing rule on PDF 502, so no `left-out.yml` was needed.

## What was done
- Prose from `./scan pagetext` (Tesseract), checked against the page images. Every display and
  inline formula was read from zooms (300-600 dpi).
- Hyphenated words joined: zunehmen, Voraussetzungen, wachsendem, beeinträchtigen, unendliche,
  Anzahl, wachsendem, ertheilen, sobald (PDF 499-502). "Theta-Reihe" keeps its hyphen, since it is
  printed with one in the middle of a line (PDF 502).
- 25 displays (PDF 499: 6, 500: 5, 501: 9, 502: 5); the file has the same count on each page.
- `./scan validate`: clean, and every reference has its target. Added a `shorttitle` (the title
  without math markup), because PreTeXt warns about a title with `<m>` and no shorttitle.

## Judgments for the reviewer
- **Theorem blocks** (reviewers' rule on unheaded statements): five statements are marked up as
  `theorem`: the "folgende Satz" (PDF 499, Es sei ... f(α+1)); "der Satz: Ist a_n < f(x) ..."
  (PDF 499); the restated conditions "Die Reihe Σa_n convergirt, wenn ..." (PDF 500); "Sind F(y),
  φ(y) ..." (PDF 500); the final result in spaced type (PDF 502). The first one is taken to end
  at the inequality f(α) > ∫ > f(α+1), and "und mithin" goes on in plain paragraphs. The third
  one is a restatement more than a separately stated Satz; it could be plain text instead.
- **Title footnote** moved to the first words "Es kann" (PDF 499), as ch20 does. Its "die folgende
  Abhandlung" is an `xref` to ch31.
- **Sums with the index on the right** (PDF 500, 501): Σ with limits 1 and p above and below, and
  the index ι or ι' printed to the right of the sign. Written `\sum\limits_{1}^{p}{}^{\iota}`.
  The outer sum of the theta series (PDF 500) is written the same way, with m on the right:
  `\left(\sum\limits_{-\infty}^{\infty}{}^{m}\right)^{p}`.
- The inline Σ in "Σa_n" (PDF 499, 500) and "−Σ_ι Σ_ι' a x x" (PDF 502) is the letter-style Σ,
  written `\Sigma` (with `\mathop ... \limits` where the index is below).
- **ℨ_h** (PDF 502): Fraktur capital Z, `\mathfrak{Z}`.
- Two dots ". ." in lists (a_1, a_2, .., a_{n-1}; dx_2 .. dx_p; m_1, m_2, .., m_p) and three dots
  elsewhere are all written `\ldots`.
- α vs a: f(α) and α+1 in the first Satz (PDF 499), and α_ι on PDF 501, are α by their shape
  (open fish-like loop), as the conventions describe.

## Looks wrong in the original (kept as printed)
- PDF 501, the bound of A and the homogeneous function: the second Σ has index ι, where ι' is
  expected (the term is a_{ι,ι'} x_ι x_ι', and PDF 500 prints ι'). Read at 600 dpi; each has
  an "As printed" comment.

## Faint or broken marks (kept at their sensible reading)
- PDF 499, "convergirt" after "f(0)+f(1)+f(2)+⋯": the r is broken, and looks like an f
  ("convefgirt"). Comment in the source.
- PDF 500, theta series: a comma-like speck between the two lower limits 1 in the exponent,
  taken for a blemish. Comment in the source.

## Renumbered divisions
None.

## Conventions to add
- An index printed to the right of Σ, with limits above and below:
  `\sum\limits_{lo}^{hi}{}^{\iota}` (PDF 500-501).
- Fraktur capitals (ℨ): `\mathfrak{Z}` (PDF 502).
