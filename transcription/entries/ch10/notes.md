# Notes: ch10, Ein Beitrag zu den Untersuchungen über die Bewegung eines flüssigen gleichartigen Ellipsoides

## What was done

- Pass 1: read every page (PDF 198-227) against `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/ch10.ptx`: prose from the OCR checked against the page images; every display from the images, zoomed at 270-300 dpi, and every inequality sign and doubtful mark at 600 dpi. Page comments at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: they agree (e.g. PDF 206: 10, PDF 210: 10, PDF 225: 9).
- Nothing left out; no `left-out.yml` needed (the entry fills its pages alone).

## Structure

- Introduction = source line + opening paragraph; Arts. 1-11 as sections with empty titles.
- The italic headings "Erster Fall. ..." (inside Art. 6, PDF 210) and "Zweiter Fall. ..." (opening Art. 7, PDF 213) are `paragraphs` with the whole italic line as title (final period dropped). A reviewer may prefer subsections.
- Equation numbers restart in every article, so every label is a hand `\tag`, with id `ch10-artN-eq-LABEL`. Where a bare "(n)" refers back, I decided which article's equation it means from the context:
  - PDF 201 "Durch Differentiation der Gleichungen (2)": Art. 1 (2), since Art. 2's own (2) is introduced in the same sentence (comment in the source).
  - PDF 202 "aus den Gleichungen (2)": Art. 2 (2).
  - Art. 3 (PDF 203) "(7)", "(5)", "(6)", "(1)": Art. 2's equations.
  - Art. 6 cases (I), (II), (III) (PDF 212) are cited from Art. 6 (PDF 213), Art. 7 (PDF 215) and Art. 11 (PDF 224-225); Art. 4's (I)-(VII) are separate, and "Integralgleichung I, Art. 4" (PDF 215), "II und III" (PDF 216, 223) point to Art. 4.
  - PDF 220 "Untersuchung der Gleichungen (3)" (twice): Art. 7 (3).
- Displays with a label and several lines are one `md` with `aligned` (or a brace) and the `\tag`.

## Renumbered divisions

None renumbered: the articles 1-11 are sections 10.1-10.11 in PreTeXt; the printed number is in each `Original` comment.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 201, Art. 2, the third expanded equation: first bracket has dβ'/dt β where the pattern needs dβ''/dt (zoomed: one prime).
- PDF 202, Art. 2 (5), second line: ∂η'/dt (d, not ∂, in the denominator).
- PDF 205, Art. 4: "Intergrale" for "Integrale" (zoomed).
- PDF 225, Art. 11: "negativ im Falle (I), wenn E = 0": the sign is a clear "=" at 600 dpi, but the argument (the case E = 0 is set aside, and the next sentence speaks of E > 0) seems to need E > 0. **Changes the sense; for a person.**
- PDF 226, Art. 11: the numerator of the second δG closes with "]" and has no opening bracket.
- PDF 226, Art. 11, the variation of G: in the second brace, first line, the term (1 − ω/ω)/(a+b)² has no subscript on either ω at 600 dpi; the other terms suggest ω_,/ω. **Changes the mathematics; for a person.**

Not marked (match the page; possibly Riemann's own): PDF 227 "1/(b+c)² < 1/(b+a)², da für c ≦ a ..." (with c ≦ a the inequality goes the other way). PDF 211, ">" in "2b(b+c)a² > ½b(b+c)³", where the hypothesis gives only ≧. Kept as printed.

## Readings of faint or broken marks (kept at the sensible reading, with a comment)

- PDF 200: a bracket-like speck after "so ergiebt sich" before (4): taken as no punctuation.
- PDF 200: "l, m, . . , , n''": a worn ellipsis, written `l, m, \ldots, n''`.
- PDF 212: "die letztere Bedingung T > 0": ">" with faint dots below it. The condition it refers to was just stated as T ≧ 0, so I wrote \geqq. **Reviewer: strict or not?**
- PDF 214: the "=" in L/c = επ∫... has a speck below it: read "=".
- PDF 216: a faint tick above-right of the w in "(b − c)uvw = 0": read as a speck, since the alternatives Riemann lists next (v = 0 and w' = 0, or v' = 0 and w = 0) need uvw, not uvw'.
- PDF 216: a speck after the last "const.,".
- PDF 213: a speck over the a of "abc = a₀b₀c₀".
- PDF 225: "wenn E > 0" (last line of the paragraph): a short faint mark under ">", read as a speck, so strict ">". **Reviewer: check.**

## Other judgments for the reviewer

- θ in (β), (γ) and Arts. 4, 8 (PDF 205-207, 216) is the closed theta, unlike the script ϑ of the theta function in the conventions; I wrote `\theta`.
- ρ on PDF 216 (ϱ = uu' + vv'), PDF 219 (radius ϱ), PDF 220 and 226 (ϱ⁴) is written `\varrho`, following the conventions' "variant Greek as printed". It is hard to tell apart from ρ at this size.
- Fraktur 𝔎, 𝔎', 𝔎'' (PDF 205) and 𝔄, 𝔅, ℭ (PDF 206): `\mathfrak{K}` etc.
- PDF 205 Δ = √((1+s/a²)(1+s/b²)(1+s/c²)) and PDF 225 (5): the radicals are printed with no overline; they cover the whole product, as the mathematics needs (comments in the source).
- PDF 220, 226: "επϱ⁴ . 8,64004...": the multiplying point is printed on the line; written `\cdot`.
- Decimal commas kept as printed: 0,303327.. (two dots, PDF 215), 0,303327 ... (PDF 220), 8,64004... .
- PDF 207 (7): the integral has no limits (zoomed); the later ω∫₀ᵗ has limits.
- Dirichlet's paper is cited by section only ("(§. 1, 1)", "(§. 1. (a))", "(§. 2 bei Dirichlet)", PDF 200, 205, 208); it isn't in this book, so it has an XREF comment and no `pubtitle`, since no title is printed.
- No terms: the entry defines no words, only symbols ("durch E bezeichnen", "durch G* bezeichnen"). "Reciprocitätssatz" (PDF 209) names a theorem found elsewhere (Dedekind's), so it is plain text.
- Spaced names (Dirichlet, Dedekind, Helmholtz, Mac Laurin, Jacobi, Fourier) are plain text, per the conventions. The italic words "allgemein" and "particulare" (PDF 206) are `em`.

## Conventions to add

- θ (closed theta, a plain variable, not the theta function) → `\theta` (PDF 205).
- Fraktur capitals → `\mathfrak{}` (PDF 205-206).
- Decimal comma → `0{,}303327` (PDF 215, 220).
- A multiplying point on the line between numbers (επϱ⁴ . 8,64004) → `\cdot` (PDF 220).
