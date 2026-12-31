# Notes: ch9, IX. Selbstanzeige der vorstehenden Abhandlung (pp. 176-181, PDF 192-197)

## What was done
- Pass 1: read PDF 192-197 (page images and OCR), manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch9.ptx`. Prose from the OCR checked against the page images;
  all mathematics read from zooms (300-800 dpi on PDF 195-197). No macros added, no figures.
- Pass 3: `./scan validate` clean, every reference has its target. (One warning on the first
  run, a typed degree sign, was replaced by `<degree/>`.)

## Structure
- The Selbstanzeige (PDF 192-194) is the chapter's `introduction`; the small-type line
  "(Göttinger Nachrichten, 1859, Nr. 19.)" is its first paragraph, as entry ch5 did.
- The editors' "Anmerkungen" to VIII (PDF 195-197) are in this entry, as the survey assigns
  them: `section` `ch9-anmerkungen`, with the one note "(1)" as `paragraphs` `ch9-anm-1`
  (conventions.md). The mark "(1)" in VIII is on p. 172 (PDF 188), in Art. 9; the ch8 job
  should point it at `ch9-anm-1`.
- No byline (Riemann's own notice); a comment says so.

## Displays
Per page: 192: 0, 193: 0, 194: 0, 195: 6, 196: 8, 197: 2 (the second is the pair of integrals,
one `md` of two `mrow`s). The file has the same. The note's displays (1)-(6) are hand-tagged
(`\tag{1}`...`\tag{6}`, ids `ch9-anm1-eq-1`...`-6`), since they are the note's own run and not
the chapter's equations; references to them are `xref text="custom"`.
Inline, as printed in the line: `332^m,37 / 1''` (PDF 193), `2m = -d log(dϱ/dσ)/dσ` (PDF 195),
`dw/dσ` (PDF 195, 196), `1 - 1/(k-1)` (PDF 196), `1/(2πi)` (PDF 197).

## References into ch8 (not yet transcribed): XREF comments
- PDF 195 "(Zu Seite 172.)": `ch8, Art. 9, page 172 (PDF 188)`.
- PDF 195 "Bedingungen (3) des Art. 8", "die Formel (4)", "Differentialgleichung (1) des Art. 8";
  PDF 196 "Formel (4) des Art. 8": ch8, Art. 8, (3)/(4)/(1). "nach Art. 2": ch8, Art. 2.
  "wie im Text verlangt wird" and "die Formel des Textes" (PDF 195, 196) carry no number and no link.

## Looks wrong in the original (kept as printed, with "As printed" comment)
- PDF 196, the power series: the numerator is printed `(-(σμ^{-2}/2))^n`, a raised "−2" after μ
  inside the inner bracket (zoomed at 800 dpi); `(-(σμ/2)^2)^n` is evidently meant.
- PDF 196, same display: the denominator prints `Π(n + 1/k − 1)` (zoomed, clearly "k");
  `Π(n + 1/(k−1) − 1)` is evidently meant (the next line has 1 − 1/(k−1), the integrals on
  PDF 197 have 1/(k−1), and the Bessel-type equation above gives that order).
- Not checked mathematically and transcribed as printed: the exponent `1 − 3/(k−1)` of σμ/2 in
  the second integral (PDF 197); `2iπ` in the Formel against `2πi` in the text below it (PDF 197).

## Judgments for the reviewer
- PDF 193: "0⁰ C." written `0<degree/> C.`.
- PDF 193: `332^{\mathrm{m}}{,}37 / 1''` — the superscript m (metres) set upright; decimal commas
  (1,4101; 1,4095) kept as commas.
- PDF 194: `<term>Verdünnungswellen</term>` (defined by "d. h. die Theile der Welle, in denen
  ..."); "Verdichtungswellen", "Verdichtungsstösse" not given a definition, left plain.
- ϱ written `\varrho`, φ `\varphi` (conventions); α in the Formel on PDF 197 read as Greek α.
- Specks ignored: a mark before "Selbstanzeige" in the title and before "dieser" (PDF 192), before
  "Ihre" and "Fortschritte" (PDF 194), under "lässt" (PDF 196).
- Spaced names (Challis, Airy, Stokes, Petzval, Doppler, Ettinghausen, Poisson, Regnault,
  Helmholtz) plain text; the spaced heading "Anmerkungen" is the section title.
- Short rules ending the Selbstanzeige (PDF 194) and the Anmerkungen (PDF 197): comments.

## Renumbered divisions
None.

## Conventions to add
- Displays in an editors' Anmerkung numbered in the note's own run are hand-tagged with
  `\tag{n}` and ids `chN-anmK-eq-n` (as anhang-3 does for its parts).

## Left out
Nothing outside the entry on these pages (running heads, page numbers and the signature line
"Riemann's gesammelte mathematische Werke. 12" on PDF 193, and "12*" on PDF 195, omitted), so no
`left-out.yml`.
