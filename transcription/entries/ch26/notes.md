# Notes: ch26 (XXVI. Gleichgewicht der Electricität auf Cylindern ... Conforme Abbildung von durch Kreise begrenzten Figuren)

Printed pages 440-444, PDF 456-460.

## What was done

- Pass 1: read all five pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every display and the
  inline formulas read from zooms (300 dpi, 600 dpi for the last term of (6)). Page comments
  for pages 440-444.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Nothing on these pages belongs to another entry, so there is no `left-out.yml`. The
  entry runs from the heading on PDF 456 to "gegebene Lagen erhalten." on PDF 460. A rule
  follows, and the rest of the page is blank.

Display count per page (page, then file): 456: 1/1; 457: 1/1; 458: 4/4 (the last has three
lines); 459: 9/9 ((1) to (7), the y, y_1 definitions, and the two lines after "durch
Differentiation"); 460: 0/0 (z = y_1/y is set in the line there).

## Macro added (source/main.ptx)

- `\conjeq` = `\mathrel{=\mkern-9.5mu\vert\mkern4.5mu}`. This is the author's sign for "conjugate
  imaginary", an equals sign with a vertical stroke through it (PDF 458, where the text
  defines it in words; used again on PDF 458-459). It is **not** ≠, so it was not set as `\neq`.
  Please check in the PDF and HTML builds that the stroke sits centred on the equals sign.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 457, line 10: "die Flächen S und F gleich vielfach zusammenhängend". The zoom shows a
  clear F, but T is meant.
- PDF 459, (6): the last denominator is dζ′₁² (a subscript 1 under the prime of ζ′, confirmed at
  600 dpi). (5) has dζ′², which is what is meant.

## Judgments for the reviewer

- PDF 458-459: the fourth constant of the linear transformation ("a, b, c, ∂ Constanten",
  √(a∂ − bc), cz′ + ∂, ∂y′) is printed with the glyph ∂, the same glyph as the partial-derivative
  sign in the Laplace equation on PDF 456. I wrote `\partial`, as printed. It may be the
  typeface's δ. If the book later decides that this glyph is δ in such places, change all
  of them (about 12, all on PDF 458-459).
- PDF 457: ϖ in "ϖ = h + ig" is written `\varpi` (the pi-shaped letter with a curled top bar).
- PDF 456: the title's footnote `*)` cannot sit in a PreTeXt title. It hangs on the first words,
  "Das Problem". It prints two paragraphs, which are joined into one `fn`; a comment marks
  the join. The signature "W." is kept at the end.
- (1) and (2) on PDF 459 are each two lines with one label, printed at the left and centred
  between them. Each is a numbered `md` holding an `aligned`, so that it keeps a single
  number.
- The three-line display on PDF 458 is aligned on the ╪ sign. The page centres the lines, and
  the signs fall roughly under one another.
- The cross-references to ch6 ("Theorie der Abel'schen Functionen, Art. 7. S. 113"; "Art. 7
  und 12, S. 113, 119", PDF 457) are `XREF` comments, because ch6 is not transcribed yet. Its
  article labels are given as "Art. 7" and "Art. 12". The survey says ch6's part 4 has numbered
  articles, and the reviewer should check how ch6 prints them. The work titles are `xref`s to
  `ch6` and `ch1`. "Art. 10. S. 18 f." are both `xref`s to `ch1-art-10`, the article that begins
  on page 18 (PDF 34).

## Faint or broken marks (kept at their sensible reading)

- PDF 456: in the Laplace equation the first ∂ (of ∂x²) is broken and looks like a c. Read as ∂.
- PDF 457: a speck between "Punkt" and ε is noise.
- PDF 458: a dark blot over the first a of "a ╪ a′" is noise (not a dot accent). The text above
  names the two quantities "a, a′".
- PDF 458: a speck just before "cz′ + ∂" in the second line of the last display is noise.

## Renumbered divisions

None.

## Conventions to add

- The author's sign for "conjugate imaginary" (= with a vertical stroke, PDF 458): `\conjeq`,
  not `\neq`.

## Terms

The entry defines no term in words. The sign ╪ is introduced as notation, not as a named term.
