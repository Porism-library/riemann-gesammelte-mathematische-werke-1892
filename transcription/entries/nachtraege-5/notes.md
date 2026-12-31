# Notes: nachtraege-5, V. Berichte (printed pp. 109-116, PDF 691-698)

## What was done

- Read SKILL.md, references/scans.md, pitfalls.md; the book's conventions.md.
- Pass 1: manifest.md (divisions, lists, displays, cross-references).
- Pass 2: the whole entry, from the heading "V. Berichte." (PDF 691) to the closing rule
  on PDF 698 (last entry of the volume). Prose from `./scan pagetext` (and the library text
  for PDF 695), checked against every page image; all mathematics, Greek, Anmerkung marks
  and the lecture table from zooms (300 dpi, 600 dpi for the φ(b) exponent and the Greek).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Running heads, page numbers and the signature lines ("Riemann's gesammelte mathematische
  Werke. Nachträge. 8", PDF 695; "8*", PDF 697) left out; nothing else on the pages is
  outside the entry, so there is no left-out.yml.
- Displays: PDF 691 one, PDF 694 two; the file has three `md`. The integrals on PDF 692
  (∫_y^∞ e^{-t}t^{c-1}dt) and 691 (∫ d log y) are in the line in print and are `m`.

## Structure (judgments)

- Three sections: the Bezold report (`nachtraege-5-bezold`), the Akten report
  (`nachtraege-5-akten`, with an introduction and subsections Akt Nr. 19, 25, 26, 4 and
  Persönliches), the Verzeichnis (`nachtraege-5-verzeichnis`, with the Anmerkungen as a
  subsection). "Persönliches" (PDF 695) is set in the same spaced type as the "Akt Nr."
  heads and speaks of "den hier besprochenen Papieren", so it is made a subsection of the
  Akten report: reviewer check.
- The line "(niedergeschrieben von W. v. Bezold)." under the first heading (PDF 691) is a
  paragraph of its own.
- The signatures "W.", "N.", "W. N." (flush right in print) end their paragraphs, with a comment.
- The Anmerkung mark (1) on the heading "Verzeichnis ... Vorlesungen." (PDF 696) is moved
  into a paragraph of its own at the start of the section (book convention: marks on
  headings move to the start of the block).
- The lecture list (PDF 696-697) is a `tabular`; the ditto marks in its left column are
  written `<rq/>` (closing double quote). The row "W.-S. 1864/65, S.-S. 1865, W.-S. 1865/66
  (und W.-S. 1866/67): ..." runs across both columns in print: `colspan="2"`.
- Quotations 1.-6. (PDF 695): PreTeXt allows no `poem` in a list item, so 1, 2, 6 are
  `blockquote`s with the number typed at the start and the source as `attribution`; 3, 4, 5
  are `poem`s titled "3.", "4.", "5." with the source as `author` (kept in its printed
  parentheses). Reviewer: check in the build that a poem title does not get a second period
  and that no. 5 (`halign="center"`) is centred. The small-type remark after no. 2 is a plain
  paragraph. Lines 2 and 4 of no. 4 are indented in print: `indent="1"`.
- Konvolute a)-d) (PDF 693), Themata 1)-3) (694), Thesen 1)-6) (694-695): `ol` with
  markers "a)", "1)".
- Latin (Tacitus, "functiones contiguas"), English (Faraday) and Greek (Epictetus) are
  `foreign` with `xml:lang` la / en / grc. Render risk: the polytonic Greek
  "Ταράσσει τοὺς ἀνθρώπους οὐ τὰ πράγματα ἀλλὰ τὰ περὶ τῶν πραγμάτων δόγματα." must be
  checked in the PDF build for missing glyphs.
- Spaced words: names (Laplace, Hamilton, Heines, Bezold) plain; "Einige Notizen." (693)
  `em`; "einem" (Kugler, 695) and "vollständig" (Anm. 8, 698) `em`. The italic run-in heads
  "Heft 19₁:" etc. are `em`.
- Cited titles in `pubtitle` (Théorie analytique des probabilités; Crelles J.; J. d. l'école
  polytechnique; Acta Mathematica; Göttinger Nachrichten; Gött. Nachr.; Gött. Nachr., Gesch.
  Mitteil.; the Hattendorff and Stahl books; Annales; Briefwechsel mit Goethe; Klopstock's
  Werke; Enchiridion), Briot–Bouquet's "Études des fonctions avec des variables imaginaires"
  as `articletitle`. Riemann's own "Werke" is plain text.
- Page ranges "S. 1—26" etc. are `<ndash/>`, as in the other Nachträge entries.
- No terms defined in the entry.

## Cross-references

- Whole entries: xref with the printed words (Werke IV → ch4, VI → ch6, XI → ch11,
  XII/Habilitationsschrift → ch12, XIV → ch14, XXI → ch21, XXIII → ch23, XXX → ch30, XXXI →
  ch31, Nachträge I/II → nachtraege-1/-2, Vorrede → nachtraege-vorrede, III, A / III, B →
  nachtraege-3-a / nachtraege-3-b, "Anm. zu II" → nachtraege-2-anmerkung).
- Targets already in the book: § 13 / S. 260 → ch12-art-13; Gleichungen (17)—(20) →
  ch31-eq-17, ch31-eq-20; Ges. Werke S. 483 (Roch's Heft) → ch30-fn-title.
- XREF comments left for the script: S. 385 (ch21, PDF 401); S. 146 (ch7, PDF 162, the loop
  integral); S. 547 (lebenslauf, PDF 563); S. 102 (ch6, PDF 118, the Einleitung); IV, E
  (nachtraege-4, note E; that file is still a placeholder).
- Own entry: "Bericht auf S. 109" → nachtraege-5-bezold; "Anm. (3)", "(3)" → nachtraege-5-anm-3.
- The "Konvolut 19₅, b)" and "Anmerkungen" mentioned on PDF 693 refer to the Anmerkungen of
  nachtraege-1 in general; left as text.

## Renumbered divisions

None of my own. I used the ids of nachtraege-3's parts A and B (nachtraege-3-a, -b), which
that entry renumbers as sections.

## Looks wrong in the original (kept as printed)

- None that I could confirm. Not misprints but worth a look: the first heading says
  "S.-S. 1859" while the text dates the Heft to W.-S. 1858/59 (PDF 691); "Études des
  fonctions" (PDF 691) for the Briot–Bouquet memoir; "consequi" in the Tacitus quotation
  (PDF 695; Tacitus has "exsequi"). All as printed, without comments, since they may be the
  editors' own wording.

## OCR corrections confirmed on the image

"III, B" (OCR "II, B", PDF 692); "Habilitationsschrift XII" (OCR "XI", 694); "Epictet,
Enchiridion c. 5." (OCR "c. 6.", 695); "XXIII" (OCR "XXIIH", 695); "4 und 5
Verzweigungspunkten" (695); "experimentell noch" (OCR "experimentell!", 695); the semester
labels "S.-S."/"W.-S." on PDF 696-698 (OCR "8.-8."); "1856/57", "1857/58", "1858/59" (OCR
"1856/67" etc.); Anmerkung mark numbers on PDF 696, all read on zooms: (2), (3), (4), (6),
(5), (6), (6), (2), (6), (7), (8), (2), and (9) on PDF 697; "(5)" heading of the fifth note
(OCR "(6)", 697).

## Faint marks kept at their sensible reading

- PDF 694: a speck before "1858" ("von' 1858"): ignored.
- PDF 696: a speck low after "3" in "3 Std. wöch." (W.-S. 1861/62): ignored, comment in file.
- PDF 697, Anm. (3): a speck after "Abhandlung": ignored, comment in file.

## Glyph readings

- ϰ (kappa) in (x − b)^{−ϰ−μ} g_ϰ(x), "ϰ^ten" (PDF 691): `\varkappa` per conventions.
- ϑ in the θ-integral, "ϑ-Funktionen" (PDF 693, 694): `\vartheta` per conventions.
- Q-symbol (PDF 691) written as ch21 writes it.
- Exponent (1 − 2r cos φ + r²)^{−1/2} (PDF 692) printed with a slashed ½: `^{-1/2}`.

## Conventions to add

- Ditto marks in a list are written `<rq/>` (PreTeXt has no ditto element; `rdq` is not
  allowed in a table cell).
- Polytonic Greek quotations: `<foreign xml:lang="grc">`.
