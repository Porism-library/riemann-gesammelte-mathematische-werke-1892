# Notes: ch8, VIII. Ueber die Fortpflanzung ebener Luftwellen von endlicher Schwingungsweite

PDF 172-191 (printed 156-175). File: `source/entries/ch8.ptx`.

## What was done

- Pass 1: I read every page image next to `./scan pagetext`, then wrote `manifest.md`.
- Pass 2: The prose was taken from the OCR and checked against the page images and zooms. Every display and every inline formula was read from zooms at 263-600 dpi. There is a page comment at each printed page. Each article (1.-10.) is a `section` with an empty title, `xml:id` ch8-art-N. The opening (pp. 156-158) is the chapter's `introduction`, and it starts with the source line. All equation labels are hand-written `\tag`s, because the numbering restarts in each article. Their ids are ch8-artN-eq-L, and references to them are `xref text="custom"`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan. Every page matches: 173: 5, 174: 3, 175: 4, 176: 5, 177: 3, 178: 3, 179: 3, 180: 2, 181: 4, 182: 3, 183: 5, 184: 5, 185: 6, 186: 0, 187: 4, 188: 3, 189: 7, 190: 3, 191: 4.
- There is no left-out.yml: the entry fills its pages from its heading to the end of PDF 191.

## Renumbered divisions

None renumbered in substance. The articles "1."-"10." become sections 8.1-8.10 under PreTeXt (ids ch8-art-1 ... ch8-art-10). References are written "Art. N", with N an `xref` with custom text.

## References to other entries

- PDF 188, Art. 9: the editors' Anmerkung mark "(¹)". The note is printed after IX, in entry ch9, which is not transcribed yet. I wrote it as "(1)" followed by `<!-- XREF: ch9, Anmerkungen (1) ... probably ch9-anm-1 -->`. Once ch9 exists, this should become `<xref ref="ch9-anm-1" text="custom">(1)</xref>`, following the conventions. This is the only Anmerkung mark in the paper.
- PDF 189: "in meiner Abhandlung über die Gauss'sche Reihe" is an `xref` to ch4, with those words as custom text. "jener Abhandlung", a little further on, is left as plain words.

## Judgments for the reviewer

1. **θ (PDF 184-185, Art. 7, cases I and III).** At 600 dpi the glyph is an upright θ with a closed oval and a crossbar, not the script ϑ. I wrote `\theta`. The conventions say no upright θ was seen; this is a different use (a root of an equation, not the theta function). → Conventions to add.
2. **Radicals printed short.** Most √φ'(ϱ) carry no overbar, or only a partial one. Each is read as covering the whole φ'(ϱ): a root over φ alone makes no sense, and the bar is printed full in Art. 1 (1), PDF 175. A general comment at the head of the file says so.
3. **Non-strict inequalities (PDF 183).** r₁ ≦ r₂, s₁ ≧ s₂, (u₁−u₂)² ≧ (f(ϱ₁)−f(ϱ₂))², "≦ f(ϱ₁) − …", "≦ ϱ₁" and s' ≦ s₁ are all written `\leqq`/`\geqq`, as the conventions require. Every other sign on that page is a plain < or >, checked on zooms.
4. **Multiplication point under the root (PDF 174).** In √(7990ᵐ,267 . 9ᵐ,8088 k) the two numbers are separated by a point on the line. I read it as multiplication and wrote `\cdot`; there is a comment in the file. The German decimal commas (0,237733; 7990ᵐ,267) are kept as commas, written `{,}` in mathematics, with the metre sign as a superscript `^{\mathrm{m}}`.
5. **Regnault's table (PDF 173).** It is set as a three-line display. The printed ditto marks („) are kept as `\text{„}`.
6. **Art. 6 (1) and (2) (PDF 183).** Each label stands between the two lines it numbers. I wrote each as one `aligned` row with a single `\tag`.
7. **Art. 5 (2) (PDF 181).** The label is printed near the centre, just before the formula, not at the margin. It is still tagged (2), with a comment.
8. **"oder, da ∂log T/∂log v = ∂log T/∂log p = 1," (PDF 173).** The formula shares its line with words, so it is inline rather than a display.
9. **`term`.** "Die Verdichtungswellen, d. h. die Theile der Welle, in welchen …" (PDF 180) is a definition, so it is marked `<term>`. I found no other definitions. "Verdichtungsstoss" and "Verdünnungswelle" are used without being defined.
10. **Spaced type.** Spaced personal names (Helmholtz, Poisson, Regnault, Joule, …) are plain text, as the conventions say. The spaced "Ein" on PDF 183 ("genügt den Anfangswerthen Ein Verdichtungsstoss") is `em`.
11. **Integral limits (PDF 187-188, 191).** These are point labels set under and over the sign ("c, r'", "c, s'", "s', r'"). They are written as subscripts and superscripts, `\int_{c,\,r'}^{c,\,s'}`.
12. **Italic Σ (PDF 190).** The name of an integral, written `\Sigma`.
13. **u in Art. 9 (PDF 188-189).** "u = r − s" is the same italic u as the velocity; it is not υ (zoomed). Kept as u.

## Faint or broken marks (kept at the sensible reading)

- PDF 172: a raised speck after "Geschwindigkeit", taken as a blemish.
- PDF 180: a speck after "endliche", read as no full stop.
- PDF 183: a speck between ">" and "ϱ₂" in "ϱ₁ > ϱ₂", taken as a blemish.
- PDF 181: a speck before u₂ in Art. 5 (2), taken as a blemish (no comment in the file).
- PDF 185: in "(u' − a)t" the minus sign is broken (a bar with a dot above it). It is read as a minus, and the file has a comment.

## Looks wrong in the original (kept as printed)

- PDF 191, Art. 10 (2): the first integral has the upper limit x, the second x_{s'}. Zoomed at 600 dpi, the first is a bare x. Probably x_{s'} is meant. It is kept as printed, with an `<!-- As printed: ... -->` comment.

## Conventions to add

- θ (upright, closed oval with a crossbar) occurs as an ordinary variable in VIII Art. 7 (PDF 184-185); write `\theta`. Keep `\vartheta` for the theta function.
- German decimal comma inside mathematics: `0{,}2377`. A metre sign set as a superscript after a number (7990ᵐ,267): `7990^{\mathrm{m}}{,}267`.
- Ditto marks („) inside a tabular display: `\text{„}`.
