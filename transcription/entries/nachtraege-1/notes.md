# Notes: nachtraege-1

Entry: Nachträge I, "Vorlesungen über die allgemeine Theorie der Integrale algebraischer
Differentialien", printed pages 1–66, PDF 583–648. File: `source/entries/nachtraege-1.ptx`.

## What was done

- Pass 1: read the OCR of PDF 581–648 (Inhalt and entry) and mapped the divisions,
  equations and cross-references (manifest.md).
- Pass 2: transcribed every page from the page images, with zooms of every display (and 600 dpi
  zooms of doubtful glyphs). The prose was checked against the OCR. All 66 pages, from the
  heading on PDF 583 to the "N." signature at the end of the Anmerkungen on PDF 648. Page
  comments `<!-- page N (PDF M) -->` mark every printed page.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No text on the first or last page belongs to another entry, so there is no left-out.yml.
  PDF 583 begins with the heading, and PDF 648 ends with the Anmerkungen and a rule.

## Structure decisions (check)

- **Sections.** The bold unnumbered headings are `section`s. The numbered subheads
  "1. Hyperelliptische Funktion", "2. Allgemeiner Fall p = 3" and "Fortsetzung: 2." to "8." are
  `subsection`s.
- **Dated lines.** The dated lines "(8., 11. Nov.):" etc. are italic paragraphs at the start of
  each section.
- **Editors' marks on headings.** Where a heading carries the editors' mark "(n)", the mark
  moves to the start of that first paragraph, per conventions.md.
- **The two "Übersicht" sections.** Their small-type day-by-day entries are paragraphs, with the
  date in `em`.
- **Small-type passages.** The editors' bracketed passages are set in small type, and each is
  marked by a comment `<!-- Original: … small type -->`. The book has no convention for small
  type yet.
- **Statement (A) (PDF 602).** It is a `claim` titled "(A)", and its "Erster Beweis" is a
  `proof` inside it.
- **"Zweiter Beweis" (PDF 603).** It is *not* a `proof` element. Its first sentence contains
  statement (B), which is a `claim`, and PreTeXt does not allow a claim inside a proof. So
  "Zweiter Beweis." is an italic run-in at the start of a paragraph (`nachtraege-1-beweis-2`),
  and the argument follows as plain paragraphs.
- **The statement on PDF 621.** "läßt sich vermuten, daß den geraden, bezw. ungeraden m die
  Abelschen Funktionen mit ungerader, bezw. gerader Charakteristik entsprechen mögen" is a
  `conjecture` (`nachtraege-1-satz-s39`). The text calls it "diesen Satz" and proves it in
  Fortsetzung 7. Its two centred alternative lines are joined into one sentence.
- **Other italic statements.** The other italic statements (PDF 624–626, 638) stay as `em`
  paragraphs inside the text, as the page sets them.
- **"Zusatz", "Bemerkung (10)" and "Folgerung".** These are `paragraphs` titled as printed.
- **Anmerkungen.** They are a section with `paragraphs` titled "(n)", ids `nachtraege-1-anm-n`,
  per conventions.md. Each "(Zu Seite N.)" is an `xref` to the section or paragraph on that
  printed page.
- **Multi-paragraph quotation.** The quotation in Anm. (15) runs over several paragraphs, so it
  uses `<lq/>` … `<rq/>` instead of `q`.
- **Equation numbering.** The book's chapter-prefixed numbering is used, so PreTeXt numbers the
  printed runs (1)–(4), (1)–(14) and (1)–(3) continuously. The printed label of each is in the
  `<!-- Original: (n) -->` comment. Primed and lettered labels are hand-tagged: (4'), (10'),
  (11'), (12'), (A), (B), a), and the (10) borrowed from Werke XXXI. Text references to the
  numbered equations are bare `xref`s, so they show PreTeXt's number, not the printed one.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| 1. Hyperelliptische Funktion | subsection 1 of its section | nachtraege-1-einfachste-faelle-1 |
| 2. Allgemeiner Fall p = 3 | subsection 2 | nachtraege-1-einfachste-faelle-2 |
| (Hyperelliptischer Fall) 1. Die Abelschen Funktionen und ihre Charakteristiken | subsection 1 | nachtraege-1-hyperelliptisch-1 |
| Fortsetzung: 2. … 8. | subsections 2 … 8 | nachtraege-1-hyperelliptisch-2 … -8 |

The printed numbers were removed from the titles, because PreTeXt supplies the same digit as
the subsection number. "Fortsetzung:" is kept in the titles. "Fortsetzung 7" in the text is an
`xref` to `nachtraege-1-hyperelliptisch-7`.

## Glyph readings

- **ζ, not ξ (PDF 587 onward).** On PDF 593–595 the hyperelliptic variable and the points
  (σ_ν, ζ_ν) are ζ. I compared them with the ξ, η, ζ that appear side by side on PDF 595
  (√(xξ) + √(yη) + √(zζ)). The rational function of the small-type passage on PDF 587 ("eine
  rationale Funktion ξ von (s, z)", "log ξ") is read as ξ.
- **Lower-case σ** is the second rational function (PDF 593 ff.).
- **ϰ** is written `\varkappa` (PDF 585, 606, 616, 628–629), following the convention for
  variant letters.
- **Characteristic sums** on PDF 641 ff. are written `\sum^{p-1-2m}(a_\nu)`, with the bound
  only above, as printed.

## Possibly wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 584: φ(2v_1, …, 2v_ν + πi, …) = e^{ε_ν iπ}·φ(**2v**, …). The first argument on the right
  has no subscript.
- PDF 589: the exponent of the theta series with characteristic has (m_μ − ε_μ/**1**) in the
  first factor; 2 is meant.
- PDF 593: "zwei Punkte **vor** T"; "von" is meant. Confirmed at 500 dpi.
- PDF 598: "lineare Ausdrücke in **den den** φ", with the article doubled.
- PDF 600: "Substition", for Substitution.
- PDF 608, first display: X_2^**(2)** in the denominator determinant; (1) is meant, as in the
  numerator and in (5). Zoomed at 600 dpi.
- PDF 619: (s_ν z_ν), with no comma.
- PDF 622: the formula defining (a_ν) has ε'^{a_ν}_1 with no factor πi, unlike the formula
  for (n) above it.
- PDF 632: ε^{a_ν}_{μ,μ'} carries a double subscript, where PDF 628 has ε_{μ'}.
- PDF 640: the five systems "(k'), **(l)**, (m')" have no prime on l.
- PDF 642, Anm. (10): "d', e' f', g'", with no comma between e' and f'.

## Faint or doubtful marks (sensible reading kept, with a comment)

- PDF 596: a detached point after the last comma of the three Zerlegungen, probably a speck.
- PDF 629: a comma-like mark after the subscript of z_1 in "(s_1, z_1,), …", left out.

## Cross-references (check)

- **Th. A. F.** "Th. A. F. Art. n" is an `xref` to `ch6-art-n`. In the first footnote,
  "Nr. VI" is an `xref` to ch6.
- **Werke XXXI.** These references go to ch31. Equations (1), (2), (10), (11), (16), (17) and
  (21) are `xref`s to `ch31-eq-n`. Page references to ch31 keep the printed words with
  `XREF` comments. References to the first edition ("1. Aufl. XXX, S. …") are marked "not in
  this book".
- **Werke XXX (PDF 583).** "Nr. XXX, S. 483–486" is an `xref` to ch30.
- **Anm. (23).** "Werke XI, Art. 4" is an `xref` to `ch11-art-4`.
- **Anm. (18).** "den unten folgenden Bericht über die Fragmente zur Theorie der allgemeinen
  Thetafunktionen" is marked `XREF: nachtraege-5, probably …`. I could not tell which Bericht
  is meant.
- **Internal page references** ("S. 10", "S. 15", "S. 33", "Seite 8", …) are `xref`s with the
  printed words to the paragraph or display on that page. Ids were added for this:
  `nachtraege-1-p-*`, `nachtraege-1-md-*` and `nachtraege-1-md-s8` (an `mrow`).

## Conventions to add

- **Small type.** Mark small-type (editorial) passages with an `<!-- Original: … small type -->`
  comment. I used no visible markup.
- **Ditto marks („) in tabulated lines** (PDF 598, 599, 633, 643) are kept as „ in `\text{}`
  inside the display, as ch8 and ch20 do.
- **Degree marks set over a function's arguments** (F(s², z^m), φ(ζ^{p−1})) are written with
  `\overset{n}{…}`.

## Rights

The volume is of 1902 (Nachträge), in the public domain.
