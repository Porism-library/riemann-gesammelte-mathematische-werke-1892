# Manifest: ch1, I. Grundlagen für eine allgemeine Theorie der Functionen einer veränderlichen complexen Grösse

Printed pages 3-48, PDF 19-64. German, spelling of 1892 (Function, Werth, Grösse, dass).

## 1. Front matter

- Heading: "I." and the title (PDF 19); then the source note in parentheses
  "(Inauguraldissertation, Göttingen, 1851; zweiter unveränderter Abdruck, Göttingen 1867.)",
  kept as the first paragraph of the chapter's `introduction`.
- No byline (Riemann's own paper); no `author` element, since the entry is a chapter of his
  collected works.

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| 1. | 19 | section, empty title | ch1-art-1 |
| 2. ... 22. | 21-58 | section, empty title | ch1-art-2 ... ch1-art-22 |
| Inhalt.*) | 60-61 | section "Inhalt" | ch1-inhalt |
| Anmerkungen. | 62-64 | section "Anmerkungen" | ch1-anmerkungen |

Rows of three asterisks (`* * *` in a triangle) after Art. 4 (PDF 23) and after Art. 15
(PDF 45) separate the work into three parts; PreTeXt has no element for them: kept as a
comment, recorded in the notes.

PreTeXt numbers the articles 1.1 ... 1.22 (chapter prefix); the printed "1." ... "22." is in
each `Original` comment. Citations "Art. 9, III" are `xref`s to the article (and to the
theorem where one is meant).

## 3. Numbered items

Theorem-like blocks (`theorem`, the printed numeral as `title`, per the standing rule):

| printed | Art. | PDF | id |
|---|---|---|---|
| Lehrsatz I. | 6 | 25 | ch1-art6-lehrsatz-1 |
| Lehrsatz II. | 6 | 26 | ch1-art6-lehrsatz-2 |
| Corollar (unnumbered) | 6 | 28 | ch1-art6-corollar (`corollary`) |
| unheaded statement (Satz im Art. 7) | 7 | 28 | ch1-art7-satz |
| I.-V. (statements) | 9 | 31-34 | ch1-art9-satz-1 ... -5 |
| Lehrsatz. | 10 | 36 | ch1-art10-lehrsatz |
| I.-III. | 11 | 37-38 | ch1-art11-satz-1 ... -3 |
| Lehrsatz. | 12 | 39 | ch1-art12-lehrsatz |
| closing statement of Art. 13 | 13 | 41 | ch1-art13-satz |
| statement of Art. 14 | 14 | 43 | ch1-art14-satz |
| I.-III. and the inner statement of I | 15 | 44-45 | ch1-art15-satz-1 ... |
| Lehrsatz. | 16 | 46 | ch1-art16-lehrsatz |
| Lehrsatz. | 18 | 50 | ch1-art18-lehrsatz |
| Lehrsatz (unheaded) | 21 | 56 | ch1-art21-lehrsatz |

Definitions: the definition of a function of a complex variable (Art. 1, end, PDF 21) as
`definition` ch1-art1-definition. Remark "Anm." at the end of Art. 13 (PDF 41): `remark`.

Equations: none numbered; every display is an unnumbered `md`.

Footnotes `*)`: PDF 20, 22, 25, 26, 51, 53/54, 54, 55, 58, 60 (Inhalt).

Editors' Anmerkungen (1)-(7), marked "(1)" ... in the text (PDF 19, 24, 34, 36, 46, 49, 55):
each note a `paragraphs` titled "(n)" with id ch1-anm-n, the mark an `xref` with custom text.

## 4. Numbering

Book numbering (chapter-prefixed), set by the book. No change.

## 5. Macros and notation

No macros. Partial derivatives: round ∂ (`\partial`), total differential upright-italic d as
`d`. φ is the open form (`\varphi`), ε lunate (`\varepsilon`, per conventions). Integral limits
set above/below the sign (`\int_{O_0}^{O}`). Old radical `\sqrt{}`.

## 6. Bibliography

None. Cited works in footnotes and Anmerkungen: `pubtitle`.

## 7. Figures

One: PDF 62, in Anmerkung (3), unlabelled, a triply connected surface T with cuts (ab), (cd).
Cropped as assets/ch1-figure-1 (box 62 320 142 107 pt).

## 8. Render risks

None beyond ordinary math.

## 9-12

See notes.md.
