# Notes: ch29, XXIX. Fragment aus der Analysis Situs (printed 479-482, PDF 495-498)

## What was done

- Read the four page images; prose from `./scan pagetext`, checked against the images; all
  mathematics, the display, the table and the footnotes read from zooms
  (`transcription/entries/ch29/zoom/`).
- Wrote `source/entries/ch29.ptx`: an `introduction` (text before the first heading), two
  sections for the two bold headings, page comments for 479-482.
- `./scan validate`: clean, every reference has its target.
- Nothing left out (the entry fills its pages from heading to closing rule), so no left-out.yml.
- No macros added; no figures.

## Counts (checked against the pages)

- Displays: PDF 495 none; PDF 496 one (two lines, `md` with two `mrow`s); PDF 497 none apart from
  the table; PDF 498 none. File: one `md`.
- Footnotes: 3 (PDF 496 *), PDF 498 *) and **)). File: 3 `fn`.
- Table: 1 (PDF 497). File: 1 `tabular`.

## Looks wrong in the original (kept as printed)

- PDF 498, footnote **): "Zu erwähnen ist zu diesem Fragmente in Aufsatz von Betti": "in"
  for "ein" (confirmed on the zoom). Kept, with an As-printed comment.
- PDF 497: "so gehört dies zu den a(2)" — printed as a with "(2)" on the line, where the
  surrounding text writes a₁, a₂ with subscripts. Not obviously a misprint (it may be the
  manuscript's notation), so transcribed as printed, `a(2)`, with no comment. Reviewer may check.

## Judgments for the reviewer

1. **(1.) and (2.) as `theorem`** (PDF 497), following the standing rule. (1.) holds only its
   first paragraph, which ends with "Den Inbegriff der ersteren bezeichnen wir durch a."; the
   following paragraphs about a, a₁, a₂ … stay plain, since (2.) interrupts them in the print.
   PreTeXt prints them as Theorem 29.1 and 29.2.
2. **The table on PDF 497** set as a bare `tabular`: header "Aenderung" spanning the two right
   columns, then "von A", "von B"; each case one row, the three lines of the case as `<line>`s
   in the first cell, the bracketed two-row arrays as `pmatrix` in `m`.
3. **The bracketed two-row arrays** (PDF 496 display and PDF 497 table) are `pmatrix`, a lone
   sign in the second row ("+ 1", "− 1") as printed.
4. **(α), (β) on PDF 496** are printed just after the words of each line of the display, not at
   the right margin; kept inside the display as text, not as `\tag`s. Nothing refers to them.
5. **The row of dots** on PDF 496 (the editor's mark for unreadable signs in the manuscript, with
   his footnote *)) is a paragraph of spaced dots carrying the footnote, with a comment.
6. **"je nachdem"** (PDF 495, second paragraph): the page shows a small hyphen-like mark between
   "je" and "nachdem"; read as a speck, since the first paragraph prints "je nachdem". Comment
   in the file. Faint mark, does not change the sense.
7. **Ellipsis** ". ." in "a₁, a₂, . ., a_m" and "b₁, b₂, . ., b_m" (PDF 495) written `\ldots`.
8. **Terms**: veränderlich; (m+1)-fachen Zusammenhang nter Dimension; einfach zusammenhängend
   (PDF 496, and again PDF 497, where the text defines it anew for the a_{n−2}); Querschnitt;
   zusammenhängend / einem Stück gehörig (two terms); bis zur (n−μ−2)ten Dimension einfach
   zusammenhängend. Not marked: "werden derselben oder verschiedenen Gruppen zugerechnet" (PDF
   495, first sentence), which defines a relation rather than naming a term; and the letters a,
   a₁, a₂ (assignments of letters).
9. **Horizontal rules** (PDF 495 after the third paragraph, PDF 497 after the table, PDF 498 at
   the end) are comments only, as other entries do.
10. **"in sofern"** is printed across a line break (PDF 496, 498) without a hyphen; kept as two
    words.
11. **The footnote signature "W."** (Weber) is printed on its own line, flush right; kept at the
    end of the footnote's text.
12. In the Betti citation the article title is `articletitle` and "Annali di Matematica" is
    `pubtitle`, followed by "ser. 2, vol. IV, 1871" as printed.
13. **Page 482 begins inside "zusammen-|hängend"** (PDF 497/498): the page comment follows the
    word.

## Renumbered divisions

None (the two sections were unnumbered in the print; PreTeXt numbers them 29.1 and 29.2).
The printed (1.), (2.) become Theorem 29.1, 29.2 (book numbering).

## Conventions to add

- Riemann's two-row bracketed "change of connectivity" symbols: `pmatrix`.
- A row of dots standing for unreadable manuscript signs: a paragraph of spaced dots, with a
  comment.

## Greek or Latin

μ (PDF 496, 497, 498) is clearly Greek (descender on the left stem); no other doubtful letters.
