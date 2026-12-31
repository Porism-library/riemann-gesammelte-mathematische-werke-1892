# Notes: anhang-einleitung (Fragmente philosophischen Inhalts), PDF 523–524

## What was done
- Read both page images; prose taken from `./scan pagetext` (Tesseract and library), checked
  against zooms of the quoted Notiz (PDF 523) and the last paragraph (PDF 524).
- The entry begins at its heading at mid-page on PDF 523 (the top of the page is blank) and runs to
  the short centred rule on PDF 524; nothing else is on these pages, so no `left-out.yml`.
- No mathematics, figures, footnotes or numbered blocks.
- `./scan validate`: clean, every reference has its target.

## OCR errors corrected (page prints the right word)
PDF 523: "algebraischeu" → algebraischen, "Funetionen" → Functionen, "Bleetrieität" →
Electricität. PDF 524: "Speeulation" → Speculation, "Diseiplinen" → Disciplinen, "Prineipien" →
Principien; Tesseract also lost the closing „…“ after "1. März 1853" (the page prints it).

## Looks wrong in the original (kept as printed)
- PDF 524, last paragraph: "Hypothe des Verschwindens" — "Hypothese" is meant. Marked with an
  `As printed` comment.
- PDF 523: "sind" at the end of the Notiz's first line has no colon. That's how it's printed, so
  no comment was added.

## Judgments for the reviewer
1. **The Notiz as a blockquote** (PDF 523–524). The quotation runs over four paragraphs, opened
   by „ before "Die Arbeiten" and closed by “ after "bedingt ist.". A `q` cannot span paragraphs,
   so it is a `blockquote` (`anhang-einleitung-notiz`) and the printed marks are not typed. A
   comment records them. The page sets it as indented running paragraphs, not as a set-off block.
   The second quotation ("Der Verfasser ist Herbartianer …", PDF 524) is a single paragraph and is
   `<q>`.
2. **Numbered items inside the Notiz** ("1.", "2.", "3.") are kept as paragraphs that start with
   the number, not as an `ol`, because the page prints them as ordinary paragraphs. The same
   choice was made in anhang-3.
3. **Spaced names** (Riemann, Abel, Newton, Euler, Herbart, Isenkrahe) are plain text, per the
   conventions.
4. **Hyphenated line ends** were joined: naturphilosophischen, Riemann, allgemeinen,
   physikalische, Wechselwirkung, Resultate, Standpunktes, Erkenntnisstheorie, Ueberschrift,
   Naturphilosophie. "Erkenntniss-/theorie" is joined without a hyphen (the usual compound;
   the entry never prints it mid-line).
5. **References**:
   - "Dissertation" → `xref` to `ch1`, and "Art. 20" carries `<!-- XREF: ch1, Art. 20 -->`.
   - "Lebenslauf" → `xref` to `lebenslauf`, with `<!-- XREF: lebenslauf, the passage of Riemann's
     letter of 28 December 1853 -->` for the passage it means.
   - The quoted titles "III. Naturphilosophie", "Gravitation und Licht" and "Neue mathematische
     Principien der Naturphilosophie" → `xref`s to `anhang-3`, `anhang-3-gravitation-licht` and
     `anhang-3-principien` (all ids exist in anhang-3.ptx).
   - "Die Nummer 2 der ersten Auflage ist mit Nr. 3 vertauscht" refers to the first edition's
     numbering, so it is left as text.
6. Apostrophes in "Riemann's", "Abel'schen" and similar words are typed as plain `'`.

## Renumbered divisions
None.

## Conventions to add
- A quotation that spans several paragraphs, opened by „ and closed by “ in the print, becomes a
  `blockquote` without typed marks (PDF 523–524).
