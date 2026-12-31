# Notes: ch13, XIII. Ueber die Hypothesen, welche der Geometrie zu Grunde liegen

PDF 288-303, printed pages 272-287. The entry has its pages to itself: from the number "XIII."
at the top of PDF 288 to the rule at the foot of PDF 303 (ch14 begins on PDF 304). Nothing
was left out apart from running heads, page numbers and signature marks ("Riemann's gesammelte
mathematische Werke. 18" on PDF 289, "18*" on PDF 291). The OCR's "[set sideways on the page:
m em >]" on PDF 303 is noise from the binding, not text, so `left-out.yml` is not needed.

## What was done

- Pass 1: every page read on its image with the OCR text beside it; manifest written.
- Pass 2: the prose comes from the OCR, checked line by line against the page images. All the
  mathematics was read from zooms (PDF 293-298, 302-303). The entry has one display (PDF 298)
  and one `md`. There are no numbered equations, no figures and no tables.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- Source note "(Aus dem dreizehnten Bande ...)" with the editors' footnote: the chapter's
  `introduction`.
- "Plan der Untersuchung" (an unnumbered bold heading) is section 13.1 (`ch13-plan`). I first
  tried to keep it inside the introduction, but the schema allows neither a title on an
  `introduction` nor a `paragraphs` inside one.
- Parts I, II, III are sections; their articles (1., 2., ..., numbered afresh in each part) are
  `paragraphs` titled with the printed number, as in ch12. Subsections are not numbered in
  this book.
- The Uebersicht (the entry's own table of contents, PDF 302-303) is section 13.5, laid out as
  in ch12's Inhalt. The "Seite" column becomes "Seite N" at the end of each item, and the item
  labels and page numbers are `xref`s to the parts and articles.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Plan der Untersuchung (unnumbered) | 13.1 | ch13-plan |
| I. | 13.2 | ch13-sec-I |
| II. | 13.3 | ch13-sec-II |
| III. | 13.4 | ch13-sec-III |
| Uebersicht (unnumbered) | 13.5 | ch13-uebersicht |

The articles inside the parts keep their printed numbers as titles: `ch13-sec-I-art-1`,
`ch13-sec-II-art-1` ... `-5`, `ch13-sec-III-art-1` ... `-3`. References in the entry
("Art. I.", "§. 3 des Art. III", the Uebersicht's labels) are `xref`s with the printed text.

## Looks wrong in the original (kept as printed)

- PDF 292, last line of I.3: "die möglichen Gestalten ein erräumlichen Figur": the space is
  misplaced and "einer räumlichen" is meant. Confirmed on a zoom. Marked with an `As printed`
  comment.

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 293: "Es muss": the second s is broken (the OCR read "mus;").
- PDF 299: a speck like "[" stands before "Differentialausdrucke". Treated as noise.
- PDF 303, Uebersicht II §. 2: "ausgedehnten" has a worn h that looks like a b
  ("ausgedebnten"). The h of "Dehnung" on PDF 298 shows the same wear, so I read it as h. A
  reviewer may prefer to keep "ausgedebnten" as a misprint.
- PDF 295: the vertices of the triangle end "(dx₁, dx₂, dx₃, . . . .)" with four points, where
  the other two groups have three. Written `\ldots.`, with a comment.

## Judgments for the reviewer

- Terms (`<term>`): "stetige" / "discrete Mannigfaltigkeit", "Punkte", "Elemente" (PDF 289);
  "Quanta" (PDF 290); "einfach / zweifach / dreifach ausgedehnte Mannigfaltigkeit", defined by
  their construction (PDF 291); "eben" (PDF 294, "will ... eben nennen"); "Krümmungsmass"
  (PDF 295, "welche ... Gauss das Krümmungsmass einer Fläche genannt hat"); "Ebenheit in den
  kleinsten Theilen" (PDF 296, "kann ... genannt werden").
- Spaced type: personal names (Euklid, Legendre, Gauss, Herbart, Abel, Lagrange, Pfaff,
  Jacobi, Archimed, Galiläi, Newton) are plain text, by the conventions. Two spaced common
  words are `em`: "Flächen" (PDF 298, start of II.5) and "den" ("In den Naturwissenschaften",
  PDF 301).
- α on PDF 298 (the curvature value, in the text and in the display) and dα on PDF 295 are
  alpha by the conventions' shape rule (open loop with spurs).
- Σ is written `\Sigma`. Each radical (PDF 294, 298) has its overline over the whole of Σ(dx)²
  or Σdx².
- The multiplier on PDF 295 reads −3/4 on a 600-dpi zoom.
- "n fach" / "nfach": written `<m>n</m>fach` everywhere. The Uebersicht sets a small space
  after the n, the text sets none: that is typography.
- References outside the entry: the first footnote's "Beantwortung der Pariser Preisaufgabe"
  is an `xref` to ch22 (Commentatio mathematica ... Academia Parisiensi), and "nebst den
  Anmerkungen zu derselben" has `<!-- XREF: ch22, the editors' Anmerkungen ... -->`. The
  Uebersicht footnote's "Beiträge zur analysis situs" has `<!-- XREF: probably ch29, Fragment
  aus der Analysis Situs -->`. It may instead mean Riemann's analysis-situs work in general.
- "(Bemerkungen von Riemann.)" stands on a line of its own under the two footnotes of PDF 303
  (a fn holds no paragraph). It is kept at the end of the second footnote, with a comment. It
  applies to both footnotes, and perhaps to the one on PDF 302 too.
- Two words divided at a page turn ("über-sehen", PDF 294/295; "geson-dert", PDF 299/300) are
  joined, and the page comment follows the whole word.
- Descriptive mentions of Gauss's works (second treatise on biquadratic residues,
  Jubiläumsschrift, treatise on curved surfaces) are not printed as titles and stay plain. The
  only `pubtitle`s are "Abhandlungen der Königlichen Gesellschaft der Wissenschaften zu
  Göttingen" (as in ch12) and "Göttingenschen gelehrten Anzeigen".

## Conventions to add

- An unnumbered heading that opens an entry before its numbered parts (here "Plan der
  Untersuchung") becomes a section of its own, because an introduction can hold neither a
  title nor a `paragraphs`. The numbered parts are then renumbered by one.

## Display count

PDF 298: 1 display, and the file has 1 `md`. No other page has a display.
