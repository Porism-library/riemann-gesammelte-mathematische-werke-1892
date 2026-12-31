# Notes: ch17, Ueber die Fläche vom kleinsten Inhalt bei gegebener Begrenzung (PDF 317–353)

## What was done

- Read every page image (PDF 317–353) with `./scan pagetext` beside it. Took the prose from the
  OCR, checked it sentence by sentence against the image, and read all the mathematics from zooms
  (300–600 dpi; `./scan lines` gave the coordinates on the dense pages 331–353).
- Wrote `source/entries/ch17.ptx`: articles 1–19 as sections, the editors' Anmerkungen as a last
  section with (1)–(4) as `paragraphs` (per conventions.md), page comments for printed pages
  301–337.
- `./scan validate`: clean, and every reference has its target.
- Nothing on PDF 317 or 353 lies outside the entry, so there is no left-out.yml.

## Structure and labels (judgments to check)

- **"Beispiele" heading (PDF 336).** The page prints an unnumbered spaced heading "Beispiele."
  over Arts. 15–19. PreTeXt cannot put an unnumbered heading over a run of numbered sections in a
  chapter, so "Beispiele" is the title of Art. 15 (section 17.15). Sections 17.16–17.19 are Arts.
  16–19, so the printed numbers still match the section numbers.
- **Equation labels.** All are hand-labelled with `\tag`, since the run has (1*), (2*) (PDF 322),
  letters (a)–(s) in the examples, and a fresh (1)–(7) inside Anmerkung (4). References are
  `xref text="custom"`. Anmerkung (4)'s labels (1)–(7) duplicate the main text's visible labels,
  as on the page; their ids are `ch17-anm4-eq-N`.
- Anmerkung marks printed inside a display ((1) on PDF 323, (3) on PDF 329) are placed as the
  `xref` straight after the display, with a comment.
- Title footnote *) (signed K. Hattendorff) is hung on "Eine Fläche", the first words of Art. 1.
- "Anmerkung." in small type at the end of Art. 14 (PDF 335–336) is a `remark` titled
  "Anmerkung" (as ch1 does for "Anm."), `ch17-art14-anm`; Anm. (4) refers to it.
- "(Zu Seite N.)" links: 307 → Art. 6, 311 → Art. 10, 313 → Art. 12, 320 → Art. 14.
- "§. 12", "§. 13", "§. 14", "Art. 12 und 13", "Art. 18", "Art. 14" are `xref`s to the article
  sections.

## Renumbered divisions

None renumbered: Arts. 1–19 are sections 17.1–17.19 (Art. 15 carries the title "Beispiele");
Anmerkungen is 17.20 (`ch17-anmerkungen`).

## Cross-references to other entries

- Footnote on PDF 339, "(S. 67 dieser Sammlung.)": `xref` to ch4.
- PDF 341, "Art. 7 der Abhandlung über die Function P": `<!-- XREF: ch4, Art. 7 -->` (ch4 is not
  transcribed yet).
- PDF 351, "Fragments XXV": the page prints XXV, but the fragment on conformal mapping of figures
  bounded by circular arcs is **XXVI (ch26)** in this volume; ch25 is "Verbreitung der Wärme im
  Ellipsoid". Kept "XXV" as printed with `<!-- XREF: probably ch26 … -->`. **Reviewer: please
  confirm.**

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

1. PDF 322: "das ds und ds' vollständige Differentiale sind": "das" for "dass".
2. PDF 326: (d log η₁)² dx₁/∂log η₁: the numerator has a plain d where ∂x₁ is meant (checked at
   600 dpi).
3. PDF 327: dX/dY = −2η/(1 − ηη): no prime on either η (checked at 600 dpi); 1 − ηη′ may be meant.
4. PDF 331: in the row "t = e" of the table, u = √(Aα/2π) log(t − c): the letter looks like c at
   600 dpi, and the same formula a few lines later has (t − e). It could be a worn e.
   **Reviewer: please decide.**
5. PDF 335: (1/k)(d²k/dv²) = (1/k₁)(d²k₁′/dv²): no prime on k₁ in the denominator.
6. PDF 338, eq. (b), second line of y: (t′ − c)^{−β} where (t′ − b)^{−β} is meant (checked at
   600 dpi).
7. PDF 343: η = tg(c/2)e^{±πi/4}, tg(c/2)c^{±3πi/4}: the second base is c, not e (checked at
   600 dpi).
8. PDF 330: "t = a₁, a₂, .., für": two dots and a comma.

Missing full stops, kept as printed with a plain comment: after "bezeichnet" (PDF 331), after
"müssen" (PDF 334), and after the formula ending "… aufgestellten für (du/d log η)²" (PDF 344).

## Possibly odd but not marked

- PDF 339: "wenn man dv/dη = φ(t) nimmt": the denominator is clearly dη at 600 dpi. dv/dt might
  be meant, but that isn't certain enough for an "As printed" comment.
- PDF 333: γ in η − η_c = const.(t − c)^γ is not defined nearby (Art. 12 uses απ for the angle).
  Transcribed as printed.
- PDF 353: the coefficients in the last three displays are printed α₀, α₁, α₂ (Greek: an open
  fish shape at 600 dpi), though f = Σ a_s τ^{s+1} on the same page uses Latin a. Kept α.
  **Reviewer: check.**
- PDF 350: "vom April 1865" for Schwarz's first communication, before Weierstrass's 1866. As
  printed.

## Faint or broken marks (read at their sensible reading)

- PDF 348, second line: (−q)^1 η^{−½} η′^{½}. The exponent of (−q) shows only a "1" at numerator
  height, and the fraction bar and 2 look broken off. Written as ½, as in the line above, with a
  comment. **This is the one supplied mark that changes the mathematics if the reading is
  wrong. Reviewer: please check.**
- PDF 328: the η in 1 − η² (formula for (du/d log Y)²) is broken. Read as η.
- PDF 349, eq. (r), third line: the closing "]" is broken and shows as a bar. Read as "]".
- PDF 322: x + 𝔵i = 2X: the dots on the i's are faint. Read as i.
- PDF 317, a speck after "kann"; PDF 318, a faint full stop after "links"; PDF 338, a faint full
  stop after "erhält man". All noted in comments.

## Glyph decisions

- ν vs v (PDF 332 ff.): v (narrow, pointed) for the function v(t) in dv; ν (round, hooked) for
  the degree/count ("Grade ν − 4", "2ν − 6", t^{−ν+4}, the Anmerkungen). Settled on PDF 332,
  where both appear in the same lines.
- θ (PDF 325, 326, 333, 335): this entry prints a closed θ with a crossbar, not ϑ, so it is
  `\theta`. conventions.md says no upright θ was seen in the volume, so this is an exception.
- 𝔵, 𝔶, 𝔷 (Fraktur, PDF 322–324, 350–351): `\mathfrak{x}` etc.
- ϱ (PDF 345): `\varrho`, per conventions.
- Σ (capital sigma, not a big ∑) in PDF 334 and in eq. (6) of Anm. (4) (PDF 352): `\Sigma`, as
  printed. Elsewhere the big operator is `\sum`.
- Products Π(t − a) (italic capital pi, PDF 331, 352): `\Pi`.

## Conventions to add

- Riemann's P-symbol (PDF 339–341): `P\left\{\begin{matrix} … \end{matrix}\ t\right\}`, with
  round brackets `\left( … \right)` where the page prints them (PDF 341).
- Fraktur letters: `\mathfrak{x}`.
- A closed θ with a crossbar is `\theta` (ch17 prints it; it is not the theta function).
- An Anmerkung mark printed at the end of a display goes straight after the `md` as the `xref`.
- tg, cotg: `\operatorname{tg}`, `\operatorname{cotg}`.

## Pass 3

Only `./scan validate` was run (clean). No HTML or PDF build was made, as the job asked.
