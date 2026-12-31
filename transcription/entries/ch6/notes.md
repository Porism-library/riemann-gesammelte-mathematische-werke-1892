# Notes: ch6, VI. Theorie der Abel'schen Functionen (PDF 104-160, printed 88-144)

## What was done

- Pass 1: read the OCR of all 57 pages and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/ch6.ptx`, from the heading on PDF 104 to the end of the Anmerkungen on PDF 160. The prose comes from the OCR, checked against the page images. The mathematics comes from the page images, with about 100 zooms (in `zoom/`). Page comments `<!-- page N (PDF M) -->` mark every printed page.
- Figures: three crops (assets ch6-figure-1/2/3) of the drawings on PDF 111-112. I did not redraw them.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays were counted page by page against the scan (102 in all). The two-line Q(z) display (PDF 127), the Taylor expansion with F'(s) (PDF 127) and the ε display (PDF 132) are single `md`s with several `mrow`s.

## Structure (renumbered divisions)

| printed label | PreTeXt | xml:id |
|---|---|---|
| "I." (so printed) Allgemeine Voraussetzungen ... | Section 1 of the chapter | ch6-teil-1 |
| 2. Lehrsätze aus der analysis situs ... | Section 2 | ch6-teil-2 |
| 3. Bestimmung einer Function ... | Section 3 | ch6-teil-3 |
| 4. Theorie der Abel'schen Functionen | Section 4 | ch6-teil-4 |
| Erste / Zweite Abtheilung | unnumbered subsections | ch6-abtheilung-1, ch6-abtheilung-2 |
| §§. 1-27 | unnumbered subsubsections titled "1." ... "27." | ch6-art-1 ... ch6-art-27 |

Within the entry the text cites parts 1-3 as "die vorhergehende Abhandlung" or by page ("S. 89", "S. 90", "S. 92, 93", "S. 99", "S. 108", "S. 112"). Each such citation is an `xref` with the printed words as its custom text. The articles are cited as "§. N", each an `xref` to ch6-art-N.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 120 (p. 104), §3: the integral has an extra closing bracket after the first square: "∫((∂α/∂x − ∂β/∂y)²) + (∂α/∂y + ∂β/∂x)²) dT". I checked it at 600 dpi. It is written with \Bigl/\Bigr so that it still compiles.
- PDF 133 (p. 117), §9: "α₁w₁ + α₂w₂ + α_p w_p + const." has no "+ ⋯ +" before the last term. Checked at 500 dpi.
- PDF 144 (p. 128), §17: "e^{2v₁}, e^{2v₂}, …, v^{2v_p}". The last base is printed v where e is meant. Checked at 500 dpi.
- PDF 150 (p. 134), §23: "die p − 1 Punkte η_p, η_{p−1}, …, η_{2p−2}". The second index should be p + 1. Checked at 750 dpi.

## Possible slips noted but not marked (the page prints them clearly; a reviewer may judge)

- PDF 128 (p. 112): "so wird im Punkte (z) F'(s) so oft unendlich klein". The point is elsewhere written (s, z).
- PDF 131 (p. 115): "für zwei verschiedene Punkte der Fläche T z = γ und s = δ wird". The next lines use (γ, δ) as values of (s, z) (s = γ_ϱ, z = δ_ϱ).
- PDF 139 (p. 123): "so ist dw/dz eine m-werthige Function von ζ". It is printed dz (checked at 1200 dpi), where dw/dζ might be expected.

## Faint or broken marks (kept at the sensible reading)

- PDF 149 (p. 133): in c_μ = k_μ/(p − 1), the numerator's subscript looks like a u (a μ without its descender). Read as μ; there is a comment in the file.
- PDF 148: the line "Diese Summe ist daher stets positiv." looks heavier than the text around it. I took this for inking and kept it as plain text.

## Judgments for the reviewer

1. **ϖ, not ω** (PDF 121 onward). The function letter of part 4 (Functionen ϖ, ϖ(ε₁, ε₂), ϖ^{(1)} …) has a flat top stroke at 1200 dpi, so it is varpi. Written \varpi throughout, as ch26 already does. *Conventions to add.*
2. **ζ and ξ.** §7 (log ζ), §§12, 14, 16 (ζ as the independent variable, "Drückt man ζ …") have the smooth one-curve ζ. On PDF 142 (a_π = Σ ξ_ν k_π^{(ν)}) and PDF 151 ("eine rationale Function ξ") the letter has the extra middle bulge, so it is ξ. The second member of the pairs (σ_ν, ξ_ν) of §§23-27 and Anm. 4 is small and hard to tell apart. At 800 dpi (PDF 151) it looked like ξ, so I wrote ξ throughout. **Please check** (PDF 151-160).
3. **ν and v.** In part 3 (PDF 115-116), "ν = ∫(…) + const.", "v = β − ν", the theorem's "μ + νi" and "ν in Einem Punkte" are all read as Greek ν (rounded bottom), and v as the imaginary part. In §21 (PDF 147-148), "w = μ + νi", ∂ν/∂y and ∫μ dν are also read as ν (rounded, as in the subscripts on the same lines). Please check.
4. **Product sign.** The italic capital Π used as a product sign (Π_i F'(s_i), PDF 127, 131) is written \prod. *Conventions to add* (the conventions file only covers Π as Gauss's Π(s)).
5. **"1.2"** (PDF 117, 147: (p−2)(p−3)/1.2 and p(p−1)/1.2). The point on the line between 1 and 2 multiplies, so I wrote 1 \cdot 2.
6. **The roman w** (PDF 128-130, 159). The number of simple branch points is set as an upright w, so I wrote \mathrm{w}.
7. **Degrees over arguments.** F(s, z) with n over s and m over z (PDF 125 onward) is written F(\overset{n}{s}, \overset{m}{z}). G(z₁, z) on PDF 134 has n over z₁ and n₁ over z.
8. **Vinculum.** "\overline{2p+1} fach" (PDF 117) and a₁\overline{n − 1} s^{n−2} (PDF 127) keep Riemann's overline.
9. **The table on PDF 139** is set as an array. In the original "p > 2" stands at the left between the last two rows; here it is in the third row (comment in the file).
10. **First part's number.** Part 1 is printed "I." (a bold Roman I at 300 dpi), while the others are "2.", "3.", "4.". This is recorded in the Original comment.
11. **Blocks.** The italic statements on pp. 89, 93, 94, 99-100, 108, 135, 136-137 are `theorem`s, and the one on pp. 92-93 is a `definition`. None has a heading in the original. Arguments after them are plain paragraphs.
12. **Terms.** Terms I marked: einwerthig, mehrwerthig, Zweige, Verzweigungsstelle, einändrig, monodrom, Blättern, positiv laterale Einheit, positive Seitenrichtung, einfach / mehrfach zusammenhängende, (n+1)fach zusammenhängende, Querschnitt, geschlossene Fläche, unstetig von der ersten / zweiten Art, Periodicitätsmoduln, unendlich klein von der ersten Ordnung, unzerfällbar, einfacher Verzweigungspunkt, Klasse (§12), Moduln, congruent nach 2p Systemen zusammengehöriger Moduln, durch die Gleichung φ = 0 verknüpft, Systeme zusammengehöriger Periodicitätsmoduln. "Klasse" spaced in the introduction (p. 101) is `em`.
13. **Footnote marks inside displays** (PDF 147, 150). The `fn` is placed straight after the display.
14. **Anmerkungen "Zu Seite N".** These point to the article printed on that page: Seite 92 → ch6-teil-2, Seite 114 → ch6-art-7, Seite 139 → ch6-art-25, Seite 142 → ch6-art-27.
15. **Citations of the dissertation.** "Doctordissertation (Grundlagen …)" and the footnote on p. 100 are `xref`s to ch1. "Inaug. Diss. Art. 17", "Diss. Art. 12" and "Abhandlung Art. 18" are `xref`s to ch1-art-17, ch1-art-12 and ch1-art-18. "Abhandlung XI" (PDF 150) is an `xref` to ch11.

## Conventions to add

- ϖ (varpi) for Riemann's Abelian integrals in VI: write \varpi (flat top, PDF 121-122).
- A product sign printed as an italic capital Π: write \prod (keep \Pi only for Gauss's Π(s)).
- The "Grad" notation, a degree set over an argument (F(s, z) with n over s): write \overset{n}{s}.
- A point on the line between factors (1.2): write 1 \cdot 2.
