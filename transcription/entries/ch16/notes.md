# Notes: ch16 (PDF 314-316, printed pages 298-300)

## What was done
- Read the three page images, then zooms of every paragraph and display (300 dpi, and
  about 460-490 dpi for the substitution integrals and the exponents on PDF 315).
  Prose from `./scan pagetext`, checked word by word against the zooms; all mathematics
  from the images.
- Wrote `source/entries/ch16.ptx`: source line, salutation, five paragraphs of text
  with 18 displays (19 display lines), signature. Page comments for pages 298, 299, 300.
- `./scan validate`: clean, every reference has its target.
- Display count checked per page: PDF 314: 7; PDF 315: 9 `md` (10 `mrow`); PDF 316: 2.
- No figures, footnotes, numbered items, cross-references, or new macros.
  Nothing left out (no `left-out.yml`): the entry fills its pages alone.

## Judgments for the reviewer
- **Title** (PDF 314): the page prints "il dì 21 Gennaio" with no full stop after 21; the
  placeholder and survey had "21.". Title and the `Original` comment follow the page.
- **Short title** (PDF 315-316): the running head "Estratto di una lettera scritta in lingua
  Italiana etc." is used as `shorttitle`, as ch15 does with its running head. (The head on
  PDF 316 reads "lettere" for "lettera"; the running head is not transcribed, but the
  short title follows the correct one on PDF 315.)
- **ξ or 𝔷** (PDF 315, display after "ma:"): the variable of substitution in
  (1 − ξ²)^{−1/2} dξ and d log ξ is an upright glyph with a short top stroke, a middle
  bend and a tail, unlike the italic z of the same line. Read as ξ (`\xi`); a reviewer
  may want to compare it with the conventions' ξ on PDF 163.
- **"e" between two displays** (PDF 314): the word "e" stands on its own line at the left,
  between the display ending "= F = 0," and the radical; then "con D:". It reads "and
  [the radical] by D", so it is written as text between two displays.
- **Inline integrals** (PDF 315): "invece di 4∫_σ^∞, 2∫_∞^∞ esteso per ..." stands in the
  running line, so it is inline `m`, not a display.
- **Broken ∂** (PDF 314): the first denominator in ∂V/∂x is printed open like a c; read
  as ∂ (comment in the source).
- **Closing dash** (PDF 316): "finito. - -", two short dashes, written `<mdash/>` with a comment.
- **Signature** (PDF 316): "Vostro aff^mo Amico Riemann." set to the right; the raised
  "mo" is written "affmo" (PreTeXt has no superscript in text), with a comment. The
  salutation "Carissimo Amico" and the signature are plain paragraphs.
- Dots printed at the upper ends of the integral signs (a feature of this typeface) are
  not transcribed.
- The radical in the X display on PDF 315 has its bar printed only over part of the
  numerator; the fraction under it is the same as in the display before, where the bar
  covers it all, so it is written \sqrt{\frac{b^2+s}{a^2+s}}.

## Looks wrong in the original
Nothing confirmed as a misprint. Spellings kept as printed: "ellisoidale", "sodisfa",
"olteriore", "doverebbe", "verun", "nessun altra", "dell' ellisse" (space after the apostrophe).

## Renumbered divisions
None.

## Conventions to add
- An abbreviation with raised letters ("aff^mo" in a letter's closing) is written on the line ("affmo"),
  with a comment.
