# Notes: nachtraege-vorrede (Vorrede, pp. III–VI, PDF 577–580)

## What was done
- Read the OCR (`./scan pagetext 577 580`) against each page image; zoomed on the footnote "Akt 19₅" (PDF 577) and the line end "Vorlesungen.." (PDF 580).
- Transcribed the whole entry, from the heading "Vorrede." to the signature, into `source/entries/nachtraege-vorrede.ptx`. Page comments for III–VI.
- `./scan validate`: clean; every reference has its target.
- No text on these pages lies outside the entry (PDF 577 begins with the heading, PDF 580 ends with the footnote), so no `left-out.yml`.

## Judgments for the reviewer
- **PDF 577**: references to Riemann's Werke by Roman numeral are `xref`s to the chapters of this (second) edition: "XXX der 2." → ch30, "XXXI" → ch31. The first-edition numbers "XXIX der 1. Aufl." and "bezw. XXX" are kept as plain text with an XREF comment (first edition, not in this book).
- **PDF 577, footnote ***)**: "Akt 19₅" — the 5 is clearly a subscript; written `<m>19_5</m>`.
- **PDF 578**: "(unter I)" → `xref` to nachtraege-1.
- **PDF 579**: "Fragmentes XXIII" → ch23; "Abhandlung IV" → ch4; the footnote's "Vorlesungsverzeichnis" → `nachtraege-5-verzeichnis`.
- **PDF 580**: "Werke XI" → ch11, "Werke VI" → ch6; "Stücke I, IV A—D" and "II, III, IV E, F" → xrefs to nachtraege-1…4 for the numerals, with `<!-- XREF: nachtraege-4, A—D -->` / `E, F` for the lettered notes (nachtraege-4 has no ids for them yet). The OCR read "Die Stücke I, III"; the page prints "II".
- **PDF 580**: after "Vorlesungen." there is a second, smaller dot; taken as a speck, one full stop kept, with a comment.
- **PDF 580**: the dash in "IV A—D" printed long; written `<mdash/>`.
- Line-end hyphens joined following the entry's own forms: "Riemann-Papiere" kept hyphenated (the entry prints "Riemann-Manuskripte" mid-line); "Litteratur" (old spelling, as printed), "Prymsche", "Riemannsche" (cf. "Riemannsche Thetaformel" mid-line).
- Spaced names (Riemanns, F. Prym, B. Minnigerode, F. Klein) and the spaced "Erlangen und Innsbruck" are plain text per conventions; italic phrases ("Vorlesungen", "Abelschen Funktionen", "Theorie der linearen Differentialgleichungen und der hypergeometrischen Reihe") are `em`.
- Quoted lecture titles and the Heft inscription are `<q>`; titles of printed books/journals are `<pubtitle>` (inside `<q>` where printed in quotes); Riemann's paper "Über das Verschwinden der Thetafunktionen" is `<articletitle>` in `<q>`.
- Closing: place/date and signature as two paragraphs, as vorrede-2 does.
- No defined terms found.

## What looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- None.
