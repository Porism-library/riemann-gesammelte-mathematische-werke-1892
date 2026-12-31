# Notes: vorrede-1 (Vorrede zur ersten Auflage), PDF 9-11, printed III-V

## What was done
- Pass 1: read PDF 9-11 against `./scan pagetext 9 11`; manifest in `manifest.md`.
- Pass 2: the whole preface, 14 paragraphs plus place/date and signature, in `source/entries/vorrede-1.ptx`.
  Prose from the OCR, checked line by line against the page images, with zooms of PDF 9 (first paragraph),
  PDF 10 (the tightly set line "Von Riemann's Untersuchungen über lineare Differentialgleichungen") and PDF 11
  (spaced passage, date line). The entry starts on PDF 9 at its heading and ends on PDF 11 with the signature;
  no other text is on these pages, so `left-out.yml` is not needed.
- Pass 3: `./scan validate` clean; every reference has its target.

## OCR errors corrected (the page is clear)
- "Olebsch"/"BRiemann's" (PDF 9) → Clebsch, Riemann's; "Coeffieienten", "Funetionen" (PDF 10) → Coefficienten,
  Functionen; "Untersuchungen." (PDF 10, no period on the page); "an ihn." (PDF 10, no period);
  "worläufig" (PDF 11) → vorläufig; "in, März" (PDF 11) → "im März".
- PDF 10, line "VonRiemann'sUntersuchungen überlineareDifferentialgleichungen": a tightly set line, word spaces
  restored.

## Line-end hyphens joined
- Wissen-schaft, Unter-suchungen, Abhand-lungen, gänz-lich, aber-mals, ent-schloss (PDF 9); veröffent-lichten,
  Nach-lass, fragmentari-schen, An-schluss, Eigen-schaften, Grund-zügen, dankens-werthesten, druck-fertiger (PDF 10;
  "druckfertiger" also printed mid-line there); An-fang, Auf-nahme, ge-legt, naturphilo-sophischen, Rie-mann's,
  Mit-theilungen ("Mittheilung" printed whole on PDF 10), ge-halten ("inne gehalten", two words as printed), fest-stellen (PDF 11).

## Faint or stray marks (kept at the sensible reading, comment in the file)
- PDF 9, line 8: a speck after "schwer zu" at the line end.
- PDF 11, date line: an ink blot touching "im".

## Judgments for the reviewer
- Spaced type: names (Riemann, Clebsch, Dedekind, Hattendorff, Dumas, Wöhler, Schwarz, Roch, Abel'sche, Königsberg)
  plain, per conventions. On PDF 11 the passage "über die Convergenz der p-fach unendlichen Theta-Reihe und über die
  Abel'schen Functionen für den Fall p = 3" is spaced as a whole: written as `em`.
- Signature "H. Weber." (bold, flush right) and "Königsberg, im März 1876." are plain paragraphs, as in vorrede-2;
  the entry has no byline, so no `author`.
- Riemann's works mentioned by description are linked, as vorrede-2 does, with `xref text="custom"` to their
  entries: ch17 (Flächen vom kleinsten Inhalt), ch20 (Rückstand in der Leidener Flasche), ch22 (Preisfrage der
  Pariser Akademie über isotherme Curven), ch21 (lineare Differentialgleichungen mit algebraischen Coefficienten),
  ch6 (Abhandlung über Abel'sche Functionen), ch23 (Kettenbruch), ch30 (Theta-Reihe), ch31 (Abel'sche Functionen
  p = 3), anhang (Anhang), lebenslauf (biographische Skizze). Not linked: "die Mittheilung in der Göttinger
  Naturforscher-Versammlung" (PDF 10), probably ch2, left as text since the preface does not name it.
- No terms are defined; no displays (two inline formulas, PDF 11); no footnotes, figures.

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- None.
