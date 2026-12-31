# Notes: anhang-3, III. Naturphilosophie (printed pp. 526-538, PDF 542-554)

## What was done

- Pass 1: read all 13 page images beside `./scan pagetext 542 554`; manifest in `manifest.md`.
- Pass 2: the whole entry is in `source/entries/anhang-3.ptx`. The prose comes from the OCR,
  checked against the page images. Every formula was read from zooms (300-600 dpi). There is a
  page comment at each printed page (526-538). There are no figures and no new macros.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No `left-out.yml`: the entry begins with its heading at the top of PDF 542 and ends with a
  short rule on PDF 554. PDF 555 is the Lebenslauf.

## Structure

- Sections: "I. Molecularmechanik." (`anhang-3-molecularmechanik`), "2. Neue mathematische
  Principien der Naturphilosophie." (`anhang-3-principien`) and "3. Gravitation und Licht."
  (`anhang-3-gravitation-licht`). Section 3's text before its subdivision is an `introduction`.
- Subsection "I. Gesetze der Stoffbewegung, ..." (`anhang-3-gesetze-stoffbewegung`), which has
  its own `introduction`. Its subsubsections are a.–d.: `anhang-3-bewegung-gravitation`,
  `anhang-3-bewegung-licht`, `anhang-3-bewegung-beiderlei` and
  `anhang-3-gemeinschaftlicher-ausdruck`.
- Short centred rules and the row of dots on PDF 554 are recorded as comments, following the
  practice of anhang-1 and anhang-2. One rule falls inside section 2, after "werde?" on PDF 548:
  the text after it stays in section 2, because the next heading is "3.".

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. (section heading, PDF 542) | section 1 of the chapter | anhang-3-molecularmechanik |
| 2. | section 2 | anhang-3-principien |
| 3. | section 3 | anhang-3-gravitation-licht |
| I. (subsection, PDF 550) | subsection 3.1 | anhang-3-gesetze-stoffbewegung |
| a. | 3.1.1 | anhang-3-bewegung-gravitation |
| b. | 3.1.2 | anhang-3-bewegung-licht |
| c. | 3.1.3 | anhang-3-bewegung-beiderlei |
| d. | 3.1.4 | anhang-3-gemeinschaftlicher-ausdruck |

No text in this entry refers to these divisions by their labels. "im folgenden Artikel" (PDF 544)
names no label and is left as plain text.

## Equations and references

- Numbering restarts within the entry: (1) in section 1; (1)-(3) in a.; (1)-(2) in b.; (I)
  and (II) in c. Every label is therefore written by hand with `\tag`, as in ch1, and none
  uses `number="yes"`. The ids are `anhang-3-eq-1`, `-eq-a-1/2/3`, `-eq-b-1/2`, `-eq-I` and
  `-eq-II`. (II) labels a block of three lines: its tag is on the middle row, where the page
  prints it.
- References with custom text: "(1)" on PDF 542 → `anhang-3-eq-1`; "(1)" on PDF 551 →
  `anhang-3-eq-a-1`; "(I)" and "(II)" on PDF 553.
- "nach 3." (PDF 549) is an `xref` to the paragraph of item 3, `anhang-3-ursache-3`.
- Displays counted page by page: 542: 3, 543: 5, 546: 6, 547: 4, 551: 2 (dV; (1)-(3) as one
  `md` of three rows), 552: 4, 553: 6, 554: 4. The file has the same number. The integral on
  PDF 545 ("... dS sind.") is set in the text line and is kept inline.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 542: in the last display the third term (d²z_ι/dt²) has no exponent 2. The first two
  terms have one.
- PDF 551 (footnote): "Differentalquotient" for "Differentialquotient".
- PDF 554: the large integral opens two square brackets (after ∫ and after "cc") and closes
  only one. It is written with `\right.` for the outer bracket.
- PDF 542: the first section heading prints "I." (Roman), while the next ones are "2." and
  "3.". This is kept only in the `Original` comment, because PreTeXt numbers the sections.

## Faint or broken marks (sensible reading, commented in the file)

- PDF 542: a speck after "m_1," (it looks like ",.").
- PDF 543: the subscript of the second f_{ι,ι'} looks like "ι.ι'" (worn comma).
- PDF 544: a small raised mark after "soll." (speck); not transcribed.
- PDF 546: the upper limit of the first integral is a broken stroke; read as t, as in the next
  display.
- PDF 547: the lower limit of the first integral is worn and looks like "−α"; read as −∞, as
  under the second integral.
- PDF 549: the full stop after "zusammensetzt*)" is printed raised.

## Judgments for the reviewer

- The ξ on PDF 552-553 is upright and looks almost like Fraktur 𝔵. Compared on a zoom with the
  ξ(t) of PDF 163 (the conventions' reference place), it is the same glyph: written `\xi`.
- PDF 550/553/554: the letters w (light motion) are Latin; on PDF 552-553 the components in the
  wave coordinates are ω (Greek). Both are clear on the zooms.
- Terms marked where the text names something: Hauptdilatationen (PDF 546); beschleunigende
  Kraft, absolute Schwerkraft, beschleunigende Schwerkraft (PDF 549, names given in brackets
  to causes); Masse (footnote, PDF 549, "heisst ihre Masse"); Wellenebenen (PDF 552).
- Spaced type: the phrase "einander widerstreitende Bestrebungen ... ein Minimum wird"
  (PDF 543), "Widerstand" twice (PDF 548) and "bloss" (PDF 549) are `em`. Spaced names
  (Gauss, Galiläi, Newton, Herbart, Bentley) are plain, per the conventions.
- Footnotes holding several paragraphs are joined into one `fn`, since `fn` holds no `p`: PDF 545,
  548, 549, and the long note of PDF 551, which continues at the foot of PDF 552 with its
  remarks 2. and 3. Remarks 1.-3. are run in, with their numbers.
- The footnote on the heading of section 2 ("Gefunden am 1. März 1853.") is moved to the first
  word, "Obgleich".
- The footnote on PDF 548 ends "gesucht werden kann," with a comma on the page (an
  unfinished fragment, as it seems). The comma is kept.
- PDF 545: the sentence "so wird offenbar der Druck, ... (der Geschwindigkeit ... proportional
  sein(?))" has no final full stop. It is kept as printed.
- The ellipses "wird. . . . ." (PDF 544) and "bleibt. . . . ." (PDF 546) are kept as spaced
  dots, as printed.
- Newton's English quotation (PDF 550) is `<q><foreign xml:lang="en">`. The page sets it in
  German quotation marks („ ").
- The lists "1) ... 2) ..." on PDF 548 are `ol marker="1)"`. The numbered statements "1."–"4."
  of section 3, "1."/"2." on PDF 550 and "1."/"2." of a. are paragraphs beginning with their
  number, because prose stands between them and the text cites "3.".

## Conventions to add

- Partial-derivative operators printed as ∂ with a subscript and a superscript (∂_t², ∂_{x_1}²,
  PDF 553-554): written `\partial_t^2`, `\partial_{x_1}^2`.
- An `md` with several `mrow`s may not carry an `xml:id`. A hand label on a block of several
  lines goes on the row the page labels, and that row carries the id.

## Unreadable

Nothing.
