# Notes: ch18, XVIII. Mechanik des Ohres (pp. 338-350, PDF 354-366)

## What was done

- Pass 1: read all 13 page images with `./scan pagetext 354 366`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch18.ptx` from the OCR text, checked sentence by sentence against the page images, with zooms of the heading, the footnote, the spaced (stressed) words, and the fractions on PDF 360. OCR slips put right from the image include "Mediein" → Medicin, "Objeeten" → Objecten, "Klangeurve" → Klangcurve, "U." / "II." → II. / III. (PDF 355, 361), "denn Newton'schen" → dem Newton'schen, "Öontraction" → Contraction, "IJneinandergreifen" → Ineinandergreifen, "coeffieient" → coefficient, "earotieus" → caroticus, "tympanieus" → tympanicus.
- Pass 3: `./scan validate` is clean; every reference has its target.
- The entry starts with the heading "XVIII." on PDF 354 and ends with the short rule on PDF 366. Nothing on these pages belongs to another entry, so `left-out.yml` is not needed.

## Structure

- Sections: "1. Ueber die in der Physiologie der feineren Sinnesorgane anzuwendende Methode." → section 18.1 (`ch18-sec-1`); "2. Paukenhöhle." → section 18.2 (`ch18-sec-2`). The printed numbers match PreTeXt's section numbers.
- The centred unnumbered heads "Synthetischer Weg." (PDF 354) and "Analytischer Weg." (PDF 355) are titled `paragraphs` (`ch18-synthetisch`, `ch18-analytisch`). Judgment: "Analytischer Weg" is taken to end at the first short rule on PDF 356. The paragraphs after that rule ("Für die beiden eben ...") are in the section, outside the `paragraphs`.
- The source line "(Aus Henle und Pfeuffer's Zeitschrift ...)" with the editors' footnote *) (signed "Schering. Henle.") is an `introduction`, as in ch12.
- Run-in labels 1. 2. 3., I. II. III. (section 1), I.–VI. (section 2) and the 1) 2) 3) items are kept as text at the start of their paragraphs, not turned into lists or divisions.
- The short horizontal rules (PDF 356, twice; PDF 366, at the end) are XML comments only.

## Renumbered divisions

None.

## Judgments for the reviewer

- PDF 354, footnote: "vom letzten Absatze auf S. 348 an" is an `xref` (text "S. 348") to the last paragraph that begins on p. 348 (PDF 364), "Wird der Stiel des Hammers ..." (`ch18-p348-last`).
- Terms: <term>synthetischen</term> / <term>analytischen</term> (PDF 354, "den ersten Weg den synthetischen ... nennen"); <term>Klang</term> ("Versteht man unter Klang ...", PDF 358); <term>Klangcurve</term> ("„Klangcurve" heissen möge", PDF 358); <term>lauschenden</term> / <term>nicht lauschenden</term> (Ohr) (PDF 364). That last pair is the least certain: the sentence draws a distinction rather than defining a word.
- Spaced (Sperrsatz) common words are set as `em`: genügt, nothwendig (×2), dass, müssen (×2), wie (PDF 355); feineren Sinnesorgane, thatsächlichen (PDF 356); the phrase "die Druckänderung der Luft in jedem Augenblick in constantem Verhältniss vergrössert" and "während eines Schalles sehr nahe constant" (PDF 358); Wärme, Abstand, Abstande (PDF 361); Mitteln (PDF 363); "der Druck des Steigbügels stets in völlig gleicher Weise auf das Labyrinthwasser wirke", Wellen (PDF 365); "in freier Luft" (PDF 366). Spaced personal names (Newton, Herbart, Euler, Helmholtz, Henle, Nicholson, Colladon, Tröltsch, Gerlach, Arnoldi, Riemann) are plain, as conventions.md says.
- Cited works in `pubtitle`: <q>die Lehre von den Tonempfindungen als physiologische Grundlage für die Theorie der Musik</q> (printed in quotation marks, so written `<q><pubtitle>...</pubtitle></q>`), and Henle's <pubtitle>Handbuch der Anatomie des Menschen</pubtitle> (PDF 357). On PDF 357, the generic "Handbuch der Anatomie" earlier in the same paragraph is left plain. Also <pubtitle>Zeitschrift für rationelle Medicin</pubtitle> (PDF 354).
- PDF 360: the slash fractions are written `<m>1/10</m>`, `<m>1/100</m>`, `<m>1/10{,}000000</m>` (the denominator is printed "10,000000" with one comma), and `<m>1 : 1/10 : 1/100 : 1/1000</m>`. The "...." printed after 1/100 (four dots and a comma) is kept as four typed points.
- Words hyphenated at line ends are joined (Gelenkkapseln, also printed whole on PDF 363; psychophysische; Klangcurve; Vorhofsmembran; ...). The hyphens kept are those printed mid-line: Schall-Empfindungen, Stern-Aichungen, Ambos-Paukengelenk, Ambos-Steigbügelgelenk, Ambos-Hammergelenk, vorn-median-hinten, vorn-oben-hinten, Haft- und, Schnecken- oder.
- PDF 362/363: the word "Gelenkfläche" runs across the page turn. The page comment for p. 347 follows that word and says so.

## Looks wrong in the original (kept as printed)

- PDF 365: "wenigsteus" for "wenigstens" (a turned n; confirmed on a zoom). Marked `<!-- As printed -->`.

## Faint marks

- Specks over "Schallbewegungen" (PDF 359) and "Schnecke" (PDF 361), after "auf das" (PDF 364), and at the margins (PDF 355, 362): noise, not transcribed.

## Unreadable

None.

## Conventions to add

- Short horizontal rules between paragraphs, or at the end of an entry: an XML comment only, like the rows of asterisks.
- A book title printed in quotation marks: `<q><pubtitle>...</pubtitle></q>`.
