# Notes: ch27, XXVII. Beispiele von Flächen kleinsten Inhalts bei gegebener Begrenzung

PDF 461-470, printed pages 445-454. Transcribed into `source/entries/ch27.ptx`.

## What was done

- Pass 1: read all ten pages against `./scan pagetext`, wrote `manifest.md`.
- Pass 2: prose from the OCR text, checked line by line against zooms; every formula read from
  zooms (300-900 dpi where dense). Line-end hyphens rejoined ("ein-springende",
  "Bedingungs-gleichung", "Constanten-bestimmung", "so-eben" and the like). The mid-line
  hyphens "Coordinaten-Anfangspunkts", "Radius-Vector", "regulär-vieleckiger", "0-Punkt" kept.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- The entry starts at the head of PDF 461 and ends on PDF 470; nothing on these pages belongs
  to anything else, so there is no `left-out.yml`.

## Structure

- No byline; a comment says so.
- Two sections, printed "I." and "II.", as `section` with an empty `title`
  (`ch27-sec-1`, `ch27-sec-2`), each with an `<!-- Original: ... -->` comment.
- The footnote on the title (PDF 461) hangs on the first words "Es soll", with a comment.
- The second footnote's mark stands inside the display "1 > m > n > m' > k.*)" (PDF 467); the
  `fn` follows the display at the end of the same paragraph, with a comment. The footnote runs
  on to the foot of PDF 468; a comment marks the place.
- The short centred rule on PDF 466 (between the general case and the special case of regular
  polygons) and the closing rule on PDF 470 are comments only.
- Displays: 34, all unnumbered, matching the count per page in the manifest.

## Renumbered divisions

- "I." (PDF 461) is section 27.1, `ch27-sec-1`.
- "II." (PDF 462) is section 27.2, `ch27-sec-2`.
Nothing in the entry refers to them.

## References

- "Ueber die Fläche vom kleinsten Inhalt" is an `xref` to `ch17`; "Art. 13" and "S. 314" are
  `xref`s to `ch17-art-13` (Art. 13 begins on p. 314); "Art. 14" and "S. 316" to
  `ch17-art-14` (begins on p. 316); "S. 317" has an XREF comment (inside Art. 14).
- "nach den Formeln S. 310" (PDF 465) is an `xref` to `ch17-art-9`. The original's PDF 326 shows
  that p. 310 holds Art. 9 with formulas (8)-(10), which are what is cited. ch17's file puts its
  `<!-- page 311 -->` comment before Art. 9, which looks wrong for that entry (Art. 9 begins on
  p. 310 in the scan); the reviewer of ch17 may want to look.
- "Theorie der Abel'schen Functionen Art. 8, S. 114": `xref` to `ch6` for the title, with XREF
  comments for Art. 8 and p. 114 (PDF 130), since ch6 is not yet transcribed.
- Schwarz, "Bestimmung einer speciellen Minimalfläche. Berlin 1871." in footnote 1: `pubtitle`.

## Judgments for the reviewer

- The integral signs on PDF 464, 465, 467 and 469 are printed in two pieces, so the top of the
  sign stands as a detached dot (beside the sign where there is no upper limit, under the limit
  where there is one: clear on the h-integral, PDF 465). Read as typography, not as an upper
  limit; the plain integral on PDF 461 has no such dot. A comment at the head of the file.
- Δ(t) (PDF 463 onward) is printed as an italic capital delta; written `\Delta`.
- The P-function (PDF 462) is written `P\left\{\begin{matrix}...\end{matrix}\; t\right\}`,
  the t centred at the right as printed.
- PDF 469, the function `log k (...)`: the superscripts after ")" in the numerator and on m in
  the denominator are worn and have a flat top that resembles a 3; read as 2 (same form as the
  clear 2 of m² beside them, and as in the relation on PDF 468 that the function comes from).
- PDF 465: a speck like a full stop after "vermittelt": noise, with a comment.
- PDF 463: "t'" is introduced as a new variable and used twice ("t' = ±i, ±i/k", "Werth von
  t'"); afterwards the text writes t again. Kept as printed.
- PDF 467: "s = 1/m, s = 1/m'" read on a 600-dpi zoom: the first is followed by a comma, the
  second m carries a prime.
- PDF 468: "dass für s = 1/n η³ = η0³ werden soll" has no comma between the two formulas; kept.
- Spaced "doppelt" (PDF 463) is `em` (conventions); spaced names (Riemann's, Abel'schen,
  Schwarz) plain. "Ein" (capital, unspaced, PDF 462 and 469) is printed so and kept as text.
- No defined terms found (read again for definitions in plain type).

## Looks wrong in the original (kept as printed)

- PDF 462: "nach dem unendlichen fernen Punkt" for "unendlich fernen" (as on PDF 463); an
  "As printed" comment.
- PDF 469: in the formula for a, the bracket is "(η + 1/η)" while b has
  "(η/(η0η0') + η0η0'/η)"; the two agree only when η0η0' = 1. Not marked as a misprint (it may
  be intended); a reviewer may want to compare.

## Conventions to add

- None needed beyond the existing ones; if the book wants one: a two-piece integral sign whose
  top stands as a dot is typography and is written as a plain `\int`.

## Unreadable

Nothing.
