# Manifest: ch12, XII. Ueber die Darstellbarkeit einer Function durch eine trigonometrische Reihe

Printed pages 227-271, PDF 243-287. Begins at the chapter heading "XII." on PDF 243 (the page
holds nothing else), ends at the foot of the Anmerkungen on PDF 287; ch13 begins on PDF 288.

## 1. Front matter

- Number and title: "XII." / "Ueber die Darstellbarkeit einer Function durch eine trigonometrische Reihe." (PDF 243).
- No byline (Riemann's own paper in his collected works).
- Source line: "(Aus dem dreizehnten Bande der Abhandlungen der Königlichen Gesellschaft der
  Wissenschaften zu Göttingen.)*)", with Dedekind's footnote *) signed "Braunschweig, im Juli 1867. R. Dedekind."
- Riemann's introductory paragraph "Der folgende Aufsatz ..." before the first heading.

## 2. Divisions

The body has three unnumbered headings (bold), and articles numbered 1-13 straight through them.
PreTeXt cannot number articles inside sections of a book with parts (subsections are not numbered
there: divisions level 3 counts the part), so:

| printed | element | xml:id | PreTeXt number |
|---|---|---|---|
| intro paragraph and source line | `introduction` | | |
| Geschichte der Frage über die Darstellbarkeit einer willkürlich gegebenen Function durch eine trigonometrische Reihe. | `section` | ch12-geschichte | 12.1 |
| 1., 2., 3. | `paragraphs` titled "1." etc. | ch12-art-1 .. ch12-art-3 | (printed number as title) |
| Ueber den Begriff eines bestimmten Integrals und den Umfang seiner Gültigkeit. | `section` | ch12-integral | 12.2 |
| 4., 5., 6. | `paragraphs` | ch12-art-4 .. ch12-art-6 | |
| Untersuchung der Darstellbarkeit einer Function durch eine trigonometrische Reihe ohne besondere Voraussetzungen über die Natur der Function. | `section` | ch12-untersuchung | 12.3 |
| 7. - 13. | `paragraphs` | ch12-art-7 .. ch12-art-13 | |
| Inhalt. (PDF 281) | `section` | ch12-inhalt | 12.4 |
| Anmerkungen. (PDF 282-287) | `section` | ch12-anmerkungen | 12.5 |
| (1) - (9) | `paragraphs` titled "(n)" | ch12-anm-1 .. ch12-anm-9 | |

The Inhalt's subheads "I.", "II.", "Betrachtung besonderer Fälle." exist only in the Inhalt.

## 3. Numbered items

- Lehrsatz 1, 2, 3 (art. 8, PDF 262-264): `theorem`, ch12-lehrsatz-1..3.
- Art. 9 statements I., II., III. (PDF 267-268) and art. 11 statements I., II. (PDF 271-273):
  `theorem` with the bare numeral as title (standing rule for Roman-numeral blocks and for
  statements set as theorems without a heading): ch12-art9-satz-1..3, ch12-art11-satz-1..2.
  The proofs ("Denn ...", "In der That ...") are plain paragraphs, as no "Beweis" is printed.
- Art. 5 (PDF 257): the statement "Damit die Summe S ..." (called "Dieser Satz") and its
  converse: `theorem`, ch12-satz-integrabilitaet, ch12-satz-umkehrung.
- Equations: none numbered. One series is named "(Φ)" in the text before it ("die Reihe (Φ)",
  PDF 265); the label is in the prose, not at the display, so no tag; its first line has
  xml:id ch12-reihe-phi for the later references "der Reihe (Φ)".
- Footnotes: *), **), ***), †), ††), †††) restarting per page: `fn`.
- Anmerkung marks (1)-(9) in the text: `xref` to ch12-anm-n.

## 4. Numbering

Book numbering from the publication file; nothing changed.

## 5. Macros

None added. Notation: Σ with limits written as printed (`\sum_{1,\infty}`), (x) for the excess of x over the nearest integer.

## 6. Bibliography

No bibliography; citations in footnotes, titles in `pubtitle`.

## 7. Figures

None.

## 8. Render risks

None beyond ordinary math.

## 9-12. Unreadable / wrong in original / judgments

See notes.md.
