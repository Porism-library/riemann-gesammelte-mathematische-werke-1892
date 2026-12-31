# Notes: ch3, III. Zur Theorie der Nobili'schen Farbenringe (PDF 71-82, pp. 55-66)

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/ch3.ptx`, from the heading on PDF 71
  to the closing rule on PDF 82 (ch4 begins on PDF 83). I took the prose from the OCR and
  checked it against the page images; I read every formula from zooms (300-1200 dpi where
  dense). No macros added, no figures, nothing left out (`left-out.yml` not needed: the
  pages hold only this entry, running heads, page numbers and the signature line
  "Riemann's gesammelte mathematische Werke. 5" on PDF 81).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Displays counted per page against the scan: PDF 73: 4, 74: 6, 75: 6, 76: 3, 77: 5, 78: 1,
79: 5, 80: 9, 81: 5, 82: 3 (47 `md`); the file has the same.

## Structure (judgments)

- **The paper is the chapter's `introduction`.** The paper has no headings, and the editors'
  Anmerkungen (PDF 79-82) follow it as a section `ch3-anmerkungen`, following the
  conventions. PreTeXt does not allow paragraphs followed by a section directly in a chapter,
  so the paper's paragraphs are in `<introduction>`. A reviewer may prefer another
  arrangement.
- **Source line** "(Aus Poggendorff's Annalen ... 1855.)" is a paragraph with `pubtitle`, as in ch2.
- **Equation labels repeat**: (1)-(5) for u (PDF 73), then (1)-(4) for u'' (PDF 74). All are
  hand-tagged with `\tag` in mrows: `ch3-eq-1`...`ch3-eq-5`, `ch3-eq-b1`...`ch3-eq-b4`.
  Each condition ("für ... , equation") is set on one line with its label (the original puts the
  equation of (1) on a second line), and the two forms of (5) are in an `aligned` with the brace.
- **Equation references**: "(1) bis (3)" and "aus (1)" on PDF 74 -> `ch3-eq-b1`..`b3`; "aus
  (4)" on PDF 75 -> `ch3-eq-b4`; "die Bedingungen (1) bis (3)" on PDF 76 -> `ch3-eq-1`..`3`
  (the conditions for u. The text there speaks of u, but the u'' conditions (1)-(3) are the
  same equations: please check).
- **Editors' marks (1)-(4)** are `xref`s to `ch3-anm-1`..`4`. Marks (2), (3), (4) stand at the
  right of displays on PDF 74, 75, 75 (like a tag). Each is placed right after its display, at
  the start of the next text, with a comment.
- **"(Zu Seite N.)"** links: Seite 56 -> paragraph `ch3-p-voraussetzungen` (holds mark 1);
  Seite 58 (Anm. 2) -> display `ch3-eq-an`; Seite 59 (Anm. 3, 4) -> paragraph
  `ch3-p-reihen`; "(auf Seite 58)" in Anm. 3 -> the b_n differential equation `ch3-eq-bn`.
- **Footnote *) on PDF 78** (editor's, signed "W."): its two paragraphs are joined in one
  `fn`, since a footnote holds no paragraphs. A comment marks the break.
- "Führt man für t ..." (PDF 73) is flush left, so it continues the paragraph "In letzterem
  Integral ...".
- The italic capital Σ used as a letter (PDF 74 "u = Σ sin ...", PDF 75 "Σ^n", PDF 76 "ΣK_n")
  is `\Sigma`, not `\sum`. The large summation signs are `\sum`.
- "1 . 3 ... 2m − 1" is written `1\,.\,3\ldots\overline{2m-1}` (baseline points, PDF 75-76).
  On PDF 81 the dots are centred: `1\cdot 3\cdots\overline{2m-1}`.
- "Lim" with "q = 0" beneath (PDF 80): `\operatorname*{Lim}_{q=0}`.
- A radical with an exponent outside its bar (PDF 77, 78): `\sqrt{...}^{\,3}`.
- Cited titles: "Ueber stationäre Strömung der Electricität in Platten" (printed in „ “) is an
  `articletitle`, which PreTeXt sets in quotes. "Zur Theorie der Bessel'schen Functionen"
  (printed without quotes) is plain text. "Disq. circa ser. inf." and "Werke" are each a
  `pubtitle`.
- Spaced type: names (Nobili, Beetz, Becquerel, Du-Bois-Reymond, Newton, Faraday, Ohm) are
  plain text; the spaced "eines" (PDF 82) is `em`. No defined terms were found.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 76, first line of the big display: "(1 . 3 ... 2m − 1)²" has no bar over 2m − 1. The other
  occurrences have one.
- PDF 77, display after "auf": the exponent of (z − α) looks like **3** at 573 dpi, though the
  mathematics needs 2. It may be a damaged 2. **Reviewer: please check the glyph.**
- PDF 77, streamline equation: both terms read r ∂u/∂z (zoomed). The second is presumably
  ∂u/∂r.
- PDF 77, v = 2 − ... **±** ... = const.: the sign is printed ± (zoomed). Kept, with a comment.
- PDF 81, Y(x): the exponent of (x/2) is printed −2m (zoomed). 2m is presumably meant.
- PDF 81, first relation: "√(4q/π) **c**^{2q} f(q)": the glyph has no cross-stroke. e is meant
  (as on PDF 82). It could be a broken e. **Reviewer: please check.**
- PDF 82: "Uebereinstimmuug" (turned n), for "Uebereinstimmung".

## Faint marks kept at their sensible reading (no question)

Specks under or over letters, taken as blemishes: "Erfahrung" (PDF 71), "Lösung" (PDF 79),
"eingeführte" (PDF 80), "natürlich" (PDF 82). A small mark after ")" in F(q) (PDF 80). Specks
above (−1)^m in Y(x) (PDF 81). The damaged D of "Dicke" (PDF 72).

## Renumbered divisions

None.

## Conventions to add

- Hand-tagged condition lists whose labels restart within one entry: ids `chN-eq-K` for the
  first run and `chN-eq-bK` for the second.
- `1\,.\,3\ldots\overline{2m-1}` for the double factorial printed with baseline points;
  `\cdot`/`\cdots` where the points are centred.
- `\operatorname*{Lim}_{q=0}` for the printed "Lim" with a subscript.
- An entry with no divisions but with Anmerkungen: the paper as the chapter's
  `introduction`, then the Anmerkungen section.
