# Notes: ch12, XII. Ueber die Darstellbarkeit einer Function durch eine trigonometrische Reihe

PDF 243-287 (printed 227-271). File: `source/entries/ch12.ptx`. `./scan validate`: clean, every
reference has its target.

## What was done

- Pass 1: read the OCR of all 45 pages, looked at every page image, wrote `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the page images; every display read from
  the page image, and dense ones from zooms (300 dpi, 600 dpi for single glyphs). Page comments
  `<!-- page N (PDF M) -->` at every printed page.
- Pass 3: `./scan validate` clean.
- The entry runs from the heading "XII." on PDF 243 to the end of Anmerkung (9) on PDF 287. Nothing on
  these pages belongs to another entry, so there is no `left-out.yml`. Running heads, page numbers and
  the signature marks ("15*", "16", "16*", "17", "17*", "RIEMANN's gesammelte mathematische Werke.")
  are left out.

## Structure (judgment)

The body has three unnumbered bold headings, with articles 1-13 numbered straight through them; then
the entry's own Inhalt and the editors' Anmerkungen. In this book (with parts) PreTeXt numbers only
down to sections, so articles made subsections would print no number at all. So:

- the three headings are `section`s; each article is a `paragraphs` titled with its printed number
  ("1." ... "13."), so the printed numbers stay visible;
- Inhalt and Anmerkungen are `section`s.

### Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| (unnumbered) Geschichte der Frage über die Darstellbarkeit einer willkürlich gegebenen Function durch eine trigonometrische Reihe | section 12.1 | ch12-geschichte |
| (unnumbered) Ueber den Begriff eines bestimmten Integrals und den Umfang seiner Gültigkeit | section 12.2 | ch12-integral |
| (unnumbered) Untersuchung der Darstellbarkeit einer Function durch eine trigonometrische Reihe ohne besondere Voraussetzungen über die Natur der Function | section 12.3 | ch12-untersuchung |
| Inhalt | section 12.4 | ch12-inhalt |
| Anmerkungen | section 12.5 | ch12-anmerkungen |
| articles 1.-13. (cited as "Art. 9", "§. 9" in the Inhalt) | `paragraphs` titled "1." ... "13.", no PreTeXt number | ch12-art-1 ... ch12-art-13 |
| Anmerkungen (1)-(9) | `paragraphs` titled "(1)" ... "(9)" | ch12-anm-1 ... ch12-anm-9 |

References from other entries to "Art. N" of this paper should point to ch12-art-N.

## Blocks (judgments for the reviewer)

- Lehrsatz 1, 2, 3 (PDF 262, 264): `theorem` (ch12-lehrsatz-1..3); "Satz 1/Satz 3 des vorigen Art."
  and "Satz 3, Art. 8" link to them.
- Art. 5 (PDF 257): the statement "Damit die Summe S ..." (the next line calls it "Dieser Satz") and its
  converse are set as separate paragraphs in roman type, with no heading: marked up as two
  `theorem`s (ch12-satz-integrabilitaet, ch12-satz-umkehrung) under the standing rule. PreTeXt adds
  headings the page does not have.
- Art. 9 I., II., III. (PDF 267-268) and Art. 11 I., II. (PDF 271-273): `theorem`s with the bare numeral as
  title. Where the statement ends is a judgment: I. of art. 9 is taken to include its second paragraph
  "Es muss ferner ..."; II. ends at "die Function darstellt."; III. ends at "nicht stattfindet."; art. 11 I.
  ends at "unendlich klein werden." (PDF 272), II. at "stetig sind." (PDF 273). The arguments after them are
  plain paragraphs (no "Beweis" printed).
- Dirichlet's two theorems "1) Wenn 0 < c ≦ π/2 ... 2) wenn ..." (PDF 252) and the conditions 1)-3) (PDF 253)
  and 1)-3) of Lehrsatz 1's proof (PDF 262) are kept as numbered lists `ol marker="1)"`: they are
  items inside one sentence of the text, not set-off statements. A reviewer may prefer theorems for
  Dirichlet's two.
- The series "(Φ)" (PDF 265) is named in the prose ("die Reihe (Φ)"), not tagged at the display; the
  first `mrow` has xml:id ch12-reihe-phi, and the later "Reihe (Φ)" are `xref`s with custom text.
- The editor's unnumbered addendum after (6) ("Gegen die Anmerkungen (5) (6) ...", PDF 285-286), set full
  width, is plain paragraphs at the end of the Anmerkungen section after (6), before (7).
- The Inhalt (PDF 281) is a run of paragraphs, one per heading or §; the page numbers in the right-hand
  "Seite" column are written "Seite N" at the end of each item, as `xref`s to the article; "§. N." links
  to the article too.
- "(Zu Seite N.)" in each Anmerkung links to the article printed where the mark stands: (1) to the
  footnote on p. 237 (ch12-fn-237, the mark is in that footnote: "Zu Seite 237. Anmerkung."),
  (2) art. 5, (3) art. 6, (4) art. 8, (5) art. 9, (6) art. 9, (7)-(9) art. 13. The marks in the text are
  `xref`s (the mark (8) stands at the end of a display line on PDF 279; it is put just after the
  display).
- Footnote of Dedekind on the source line (PDF 243): the signature "Braunschweig, im Juli 1867.
  R. Dedekind." is kept as the last words of the footnote.
- "Inauguraldissertation des Verfassers" (footnote ††, PDF 250) is an `xref` to ch1 (Riemann's
  dissertation is ch1 of this book).

## Terms

`term`: "trigonometrischen Reihen" (PDF 243, "Die von Fourier so genannten"), "Integralbegriff im engern
Sinne" and "grösste Schwankung" (PDF 256, defined with "d. h."), "obere Grenze" (Anm. (1), PDF 282).

## Spaced type

Spaced common words, set as `em` by the conventions: "seiner" (PDF 247), "nur" (250), "eine" (251),
"endliche", "jede" (253), "eine" (255), "nur", "einzelne" (257), "ein" (270). Spaced names are plain.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 263: in "zerlege man das allgemeine Glied in ε_n{(sin(n−1)α/((n−1)α)) − (sin(n−1)α/(nα))²}" the
  first bracket has no square (zoomed: none printed).
- PDF 266: the second of the two integrals "∫ sin(μ ± n)(x − α) λ''(x) dx" has a Greek α where a is meant
  (clear on the zoom; the first integral has a).
- PDF 269: "(C't + A⁰ tt/2)" with the 0 raised; A_0 meant.
- PDF 277: last line of the display, denominator √(2ψ''(a)) with Latin a (600 dpi); ψ''(α) meant.
- PDF 282: "charakterischen" for "charakteristischen".
- PDF 283 (Anm. 4): "sin μ(x − α)/μ" in the expression for B, Greek α (600 dpi); a meant.
- PDF 285: "F(t) − c't − (A_0/2)t²" with a small c; C' meant.
- Not misprints, recorded only: PDF 268 "A_1 + A_2 + ⋯ A_n" has no "+" before A_n; PDF 273 ϱ''''(t)
  with four primes where PDF 268 has ϱ^IV(t); "Genochi" (PDF 287) for Genocchi.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 249 footnote †: "Misc, Taur." — the point after Misc looks like a comma: read as a point.
- PDF 252 footnote *: ", . . ." with a stray point before the ellipsis.
- PDF 254 footnote †: the points in "(Bd. 16. p. 229)" are faint.
- PDF 257, first line: a mark after "werden" read as a semicolon.
- PDF 262: "A_0 + A_1 + A_2 + · · = f(x)" with the dots of the ellipsis broken.
- PDF 271: "I:" — the point after the numeral is broken, like a colon.

## Glyph readings

- ϱ (PDF 268, 269, 273): the rho has a tail curling left at 600 dpi, the variant form: `\varrho`, as in the
  conventions.
- ν in x^ν, 0 < ν < ½ (PDF 276) and in the exponents on PDF 278: the rounded, hooked ν of the conventions.
- θ in "ⁿΣ^θ − (−1)^θ" (PDF 279) and in Anm. (8) (PDF 286): an upright closed theta with a bar, not the
  script ϑ: written `\theta`.
- The relation signs ≦, ≧ with double bars (PDF 252, 256, 264, 278) are `\leqq`, `\geqq`; "≷" (PDF 277) is
  `\gtrless`.
- Lagrange's formula (PDF 249): the multiplication sign is a flattened cross, an old form: `\times`.
- Σ with the limits printed below as "1, ∞", "0, ∞", "1, n", "0, m−1" is written `\sum_{1,\infty}` etc., as
  printed; on PDF 279 Σc_s has s above and "1, n" below, on PDF 287 m above.
- PDF 276: the radical in "√πn^{(1−2ν)/4}" is printed short (no bar): read as √π · n^{(1−2ν)/4}, by the
  rule for short radicals.
- log^n on PDF 259 is the n-times repeated logarithm, written as printed (`\log^n`).
- "1.2.3...n" (PDF 280) has its points on the line: written `1.2.3\ldots n`.
- The opening quotation mark of Lagrange's French quotation (PDF 249) stands at the start of a display:
  `<lq/>` is put just before the display, `<rq/>` after "l'abscisse X.".

## Conventions to add

- Upright θ (a different glyph from the script ϑ of the theta functions) occurs in ch12 (PDF 279, 286):
  `\theta`.
- ≷ (greater over less): `\gtrless` (PDF 277).
- The flattened multiplication cross: `\times` (PDF 249).
- Articles numbered straight through unnumbered part headings: parts as sections, articles as
  `paragraphs` titled with the printed number (subsections are not numbered in this book).

## Macros

None added.

## Unreadable

Nothing.
