# Notes: nachtraege-4, IV. Mathematische Noten (printed pp. 95–108, PDF 677–690)

## What was done

- Read every page image (PDF 677–690), and zoomed every display, both tables, and every
  paragraph against the OCR text. Prose from `./scan pagetext`, checked on the zooms. All the
  mathematics was read from the zooms (600 dpi where a sign was in doubt).
- Seven lettered notes A–G as sections; the three "Anmerkung" blocks (E, F, G) as titled
  `paragraphs`; three figures cropped (`assets/nachtraege-4-figure-7/8/9`).
- `./scan validate`: clean, and every reference has a target. I counted the displays on each page
  against the file, and they agree (5, 10, 7, 5, 6, 7, 4, 2 + 2 tables, 1, 0, 1, 3, 2, 2 for
  PDF 677–690).
- The entry begins at the heading "IV." on PDF 677 and ends with "W." above the closing rule on
  PDF 690. Nothing on these pages belongs to another entry, so there is no `left-out.yml`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| A. | section 1 of chapter IV (Nachträge) | nachtraege-4-a |
| B. | section 2 | nachtraege-4-b |
| C. | section 3 | nachtraege-4-c |
| D. | section 4 | nachtraege-4-d |
| E. | section 5 | nachtraege-4-e |
| F. | section 6 | nachtraege-4-f |
| G. | section 7 | nachtraege-4-g |

Other entries may cite these notes as "IV, F" or "Nr. IV, F" and the like. Inside this entry, the one such
reference ("den Schluß von Nr. IV, F dieser Nachträge", PDF 685) is an `xref` to `nachtraege-4-f`.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 679, the last line of the display after "daher": `+ (ab)[(cd) − (ca) − (cb)] = 0`. This bracket has no
  exponent 2, but the two before it have one. Confirmed at 600 dpi.
- PDF 682: "zusammenhängen Ist dann w …": there is no full stop before "Ist". Confirmed on a zoom.
- PDF 689, the display `Σ_{α=1}^λ c^{(α)}_{ν',ν} ε^{αϰ} = b^{(α)}_{ν,ν'}`. The right side has the
  summation index (α) as its superscript, and (ϰ) seems meant: the next line has b^{(ϰ)}_{ν,ν'}.
- PDF 689: "β_ν^{(μ)} (μ = 1, …, 2p − 2, ν > 1, …, p − 1)". The sign is clearly ">", where "=" seems
  meant.
- PDF 687 against PDF 690: in the text of G, sheet 5′ is dated "Göttingen, Januar 1865". The
  Anmerkung says "(Pisa, Januar 1865) von Bogen 5′". This is the editor's own inconsistency. No
  comment was added in the text.

## Judgments for the reviewer

- **PDF 689, "(μ = 1, …"**: the letter after the bracket is printed so that it could be read as an
  italic u. I read it as μ, because its left stroke goes down like the μ of the superscript next to it, and
  because the sense needs μ. Please check on the scan.
- **Equation numbers.** As in nachtraege-1, the book's chapter-prefixed numbering is used. A's
  (1)–(6) and E's (1)–(6) are `number="yes"` (PreTeXt shows 4.1–4.12), and the printed label is in
  each `Original` comment. A display of several lines with one printed number puts the number on
  one `mrow`: (4) on the 2nd of its 4 lines, (6), E(3) and E(4) on their first line.
- **B's cases (1)–(5)** (PDF 679–680) are labels of the cases in a quotation, not equation
  numbers. I hand-tagged them `\tag{1}` … `\tag{5}` so that the text's "(3) in (4) … (1), (2), (5)" keeps
  the printed numbers. They are split into two displays at the page turn.
- **G's labels** (A), (B), 1), 2), 3), 4), 3*) are hand tags (`\tag{A}`, `\tag*{1)}`, `\tag*{3*)}`), and the
  references to them are custom-text `xref`s.
- **The (B) display** (PDF 690) is one display: an `array` of the two "wenn ϑ …" lines, the stacked
  digits as `\genfrac{}{}{0pt}{}{1}{1}`, then "Gruppe" with its characteristic. The two lines
  share one label and one right-hand part, so they could not be made separate `mrow`s.
- **Quotations across paragraphs.** In A the quotation „Wenn … α′.“ runs over three paragraphs (PDF
  677–678), and in B the cases run from „(1) to "selbst.“" (PDF 679–680). `<q>` cannot span them,
  so they use `<lq/>` … `<rq/>`. The one exception is B's opening mark, which stands inside the display
  before case (1) and is typed there as `\text{„}`. The ditto marks in B case (2) and in the first table
  are typed „ characters.
- **The tables** (PDF 684) are bare `tabular`s with minor rules where the print has vertical rules.
  An entry printed on two lines becomes a following row with empty cells.
- **Figure placement.** Figs. 7, 8, 9 stand in the middle of a sentence or a word in print. Each is placed
  after the paragraph that contains it, with a comment. The captions are empty, since the print has only
  "Fig. n.".
- **Signatures** "N.", "W.", "B. R." are kept as the last words of their paragraphs. In print they
  are at the right margin, and a comment says so. The source lines under the headings "(Aus Akt Nr. …)"
  are ordinary paragraphs, with a comment that they are set centred in small type.
- **Terms**: only „Riemannsche Thetaformel“ (PDF 680, "sogenannte") is a `term`. The italic
  phrases in D ("Schnittkurve", "Begriff eines … Doppelintegrals erster Gattung", "totalen
  einfachen Differentials …") are stress or the mention of a concept, so they are `em`. B's italic
  "einer" is `em`.
- "Eines Punktes" (PDF 686), capitalised for stress, is kept as printed.
- **ϰ** (PDF 688–689) is written `\varkappa`, by the conventions' rule for variant Greek letters.
  **Ω** (Riemann's theta series) and **Θ** (PDF 689–690) are `\Omega` and `\Theta`.
- On PDF 688 the subscript in `v_ν^{(ϰ)}` (last display) has a broken stroke and might look like ν′.
  I read it as ν, as everywhere else on the page.
- **Fig. 9**: the superscripts in the figure are blurred, and the second inner rectangle of the third
  part seems labelled a₁^{(3)} where a₂^{(3)} is expected. This is noted in the description only.

## Cross-references left for the linking script

- Title of A: "(19)" → `<!-- XREF: ch31, (19) -->`. "XXXI" is an `xref` to ch31.
- PDF 685: "Th. A. F., Art. 25 (Werke, S. 138 …)" → `<!-- XREF: ch6, Art. 25 -->`. "Th. A. F." is an
  `xref` to ch6.
- PDF 687: "Th. A. F. Art. 12" → `<!-- XREF: ch6, Art. 12 -->`.
- PDF 687, footnote: "Anm. (18) zu der … unter I publizierten Vorlesung" →
  `<!-- XREF: nachtraege-1, Anm. (18) -->`. "I" is an `xref` to nachtraege-1.

## Conventions to add

- Typed ditto marks in tables and case lists: „ (U+201E).
- A quotation spanning paragraphs: `<lq/>` … `<rq/>`. When it opens inside a display: `\text{„}` there.
- Degree marks written over variables (F(x^m, y^n, z^r) with the degree above the letter):
  `\overset{m}{x}`.
- Unnumbered "Anmerkung." blocks at the end of a note: `paragraphs` titled "Anmerkung", with
  `xml:id` `<entry>-<section>-anmerkung`.
