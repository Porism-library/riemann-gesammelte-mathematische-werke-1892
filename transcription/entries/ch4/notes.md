# Notes: ch4, IV. Beiträge zur Theorie der durch die Gauss'sche Reihe F(α, β, γ, x) darstellbaren Functionen (PDF 83-99, pp. 67-83)

## What was done

- Pass 1: I read every page image (PDF 83-99) with the OCR text beside it. The manifest is in `manifest.md`.
- Pass 2: I transcribed the whole entry into `source/entries/ch4.ptx`, from the heading "IV." on PDF 83
  to the closing rule on PDF 99 (V begins on PDF 100). I took the prose from the OCR and checked it
  against the page images. I read every formula from zooms (270-800 dpi where dense). I added no
  macros and made no figures. `left-out.yml` is not needed: the pages hold only this entry, running
  heads, page numbers and the signature marks "5*" (PDF 83), "Riemann's gesammelte mathematische
  Werke. 6" (PDF 97) and "6*" (PDF 99).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Displays counted per page against the scan: PDF 84: 2, 85: 3, 86: 3, 87: 1, 88: 5, 89: 5, 90: 6,
91: 2, 92: 6, 93: 5, 94: 3, 95: 4, 96: 7, 97: 7, 98: 1. The file has the same.

## Structure (judgments)

- **Introduction.** The two unheaded opening paragraphs and the general remarks on PDF 83-84 come
  before article "1.", so they are the chapter's `introduction`. The small-type source line is a
  paragraph with a `pubtitle`, as in ch2 and ch3.
- **Articles** 1-8 are sections with an empty title, `ch4-art-1` ... `ch4-art-8`. References
  "Art. N" are `xref text="custom"`.
- **`shorttitle`.** Validation asks for one because the title contains `<m>`. I added it with the
  same title in plain Unicode characters.
- **Conditions 1), 2), 3) of Art. 1** (PDF 84-85) are an `ol marker="1)"`. The paragraph
  "Wie mannigfaltig ..." after them is a paragraph of its own (indented, not part of item 3).
- **Cases I., II., III. of Art. 5** (PDF 92-93) are a narrow `dl` with items `ch4-fall-I`,
  `ch4-fall-II` and `ch4-fall-III`. Every later "I.", "II.", "III." (Falle, Functionen,
  Transcendente) is an `xref text="custom"` to them, and "I—III." is two xrefs joined by an mdash.
  In each case I set the indented formula lines as displays. The "wobei ..." line of case I has
  text in it, so I left it inline. In case II, "; ferner nach I." stands between two displays
  (on the page it ends the second of three flush-left formula lines).
- **Equation labels.** (1) (PDF 87), (3) twice (PDF 89), (A) and (B) (PDF 92) are written by hand
  with `\tag`, at the right (the page prints them at the left). I did not use `number="yes"`: (3)
  is printed on two different displays, and (2) is not a display at all. On PDF 88, "(2)" begins a
  text line and the formula runs on into the sentence ("... = einer ganzen Zahl, womit ..."), so
  I left (2) as text with the formula inline. The ids are `ch4-eq-1`, `ch4-eq-3a`, `ch4-eq-3b`,
  `ch4-eq-A` and `ch4-eq-B`. "in den Gleichungen (3) Art. 3" (PDF 94) links to `ch4-eq-3a`.
  "Transformationen A und B" link to `ch4-eq-A` and `ch4-eq-B`.
- **The editors' marks (1)-(4)** (PDF 89, 97, 98, 98) point to the "Anmerkungen zur Abhandlung IV",
  which are printed after V and belong to entry ch5. That entry is not yet transcribed, so each
  mark is printed text with `<!-- XREF: ch5, Anmerkungen zur Abhandlung IV, (n) -->`. When ch5
  exists, the convention's form `<xref ref="..." text="custom">(n)</xref>` applies.
- **Footnote \*)** on PDF 83, signed "W." (the editor): `fn` with `<pubtitle>Gauss Werke</pubtitle>`,
  and the signature kept at its end.
- **Cited journal**: "im 15. Bande des mathematischen Journals von Crelle" (PDF 83). The whole
  phrase "mathematischen Journals von Crelle" is the `pubtitle`, since it names Crelle's Journal.
  A reviewer may prefer a narrower span.

## Notation (judgments)

- **Riemann's P-symbol.** The three-row form in braces is `P\begin{Bmatrix} a \amp b \amp c \amp \\ \alpha \amp \beta \amp \gamma \amp x \\ \alpha' \amp \beta' \amp \gamma' \amp \end{Bmatrix}`,
  with x in a fourth column of the middle row, as printed. The two-row form in parentheses is a
  `pmatrix`, with x in a fourth column of the bottom row. Where the page prints a comma after γ'
  before x (PDF 85, 86, 87, 92, 95, 97, 98 for the standard `P(α β γ / α' β' γ', x)`) I kept it,
  and where it prints none (P₁, P₂ on PDF 94-95, the P with δ, ε on PDF 86, P(0 0 0 / ν −ν 1 x)
  on PDF 93, F(a,b,c,x) = P^α(...) on PDF 97, the right-hand P on PDF 98) I wrote none. These
  commas are small. I checked the one on PDF 87 at 600 dpi (comma present) and the one on PDF 85
  (only the prime is clearly visible, and I took the comma by analogy with PDF 87). **A reviewer
  should check PDF 85.**
- The coefficient systems (b), (c), (A), (B), (C) on PDF 88 are printed in braces with commas
  inside (`e^{α2πi}, 0 / 0 , e^{α'2πi}`): a `Bmatrix` with the commas kept.
  (1, 0 / 0, 1) and S = (p, q / r, s) are a `pmatrix` with the commas.
- "Det" is `\operatorname{Det}`. Gauss's factorial function Π is `\Pi` (conventions). The
  italic capital Σ of the series "Σ a_n x^n" and "Const. Σ ..." (PDF 96-97) is `\Sigma`, as in
  ch3. Δλ, Δμ, Δν (PDF 95, italic Δ) are `\Delta`. ρ (PDF 92-93) is `\varrho` (conventions). The
  lunate ε (PDF 86, 92) is `\varepsilon`.
- The branches P^α, P^{α'}, ... are superscripts (PDF 87ff.). P^{(α)} with parentheses only in
  Art. 1 (PDF 85), as printed. P₁^α is `P_1^{\alpha}`.
- **Short radicals**: √(x − a) (PDF 84) and √(1 − x₂), √(1 − 1/x₂) (PDF 92) are printed without a bar
  and followed by a bracket. Each is written `\sqrt{(...)}` over the bracketed group. √x and ∛x
  in (A) and (B) cover only x.
- **Multiplication points on the baseline**: "6.3=18", "6.10=60", "6.5=30", "8.6.3=144" etc.
  (PDF 93-94) are products printed with a point on the line. I wrote `\cdot` for clarity (ch3
  kept such a point as `.`). See "Conventions to add".
- "P^α, P^{α'}, . ." (PDF 98): the page prints two dots, so I wrote `.\,.` (with a comment).
- The printed long dash used as a minus sign (x—a, 1—x) is an ordinary minus.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

1. PDF 84, line 4: "dessen rechtwinklige **Coordination** y, z sind". "Coordinaten" is meant.
   The zoom shows "Coordination" clearly.
2. PDF 89, the display after "und die Gleichung": "α_β P^β + **α^{β'}** P^{β'} mit e^{σπi}". The
   page prints β' as a superscript of α (checked at 600 dpi). The subscript α_{β'} of the
   definitions on PDF 88 is meant.
3. PDF 97, the integral: "(1 − xs)^{**−a**−β'−γ}". At 600-800 dpi the first letter of the
   exponent is a Latin a (closed bowl, stem and tail), unlike the α of x^α and of −α' in the same
   line. The Euler integral needs −α−β'−γ. **A reviewer should look at this glyph**: if it is
   only a worn α, the comment should go.

## Faint or broken marks (kept at their sensible reading, with a comment; not questions)

- PDF 84: "giebt es". The "es" is blotted.
- PDF 88: "sind". The letter n is blotted.
- PDF 91: "2 − α − α' − γ − γ'". The last minus sign is broken in two.
- PDF 93, case III: "2 − x₂ − 1/x₂". The minus sign is broken in two.
- PDF 94: in two of the sine quotients the e of e^{−α'πi} is damaged (it looks like ϵ).
- PDF 95: "− 2(α' + β' + γ')". The minus sign has a speck under it.
- PDF 96: "(1 − x)^{−γ'+2}". A speck under the minus sign.

## Terms

`term` is used for: mehrwerthig, Zweige, Verzweigungswerth, einändrig, monodrom (PDF 84);
Veränderliche, Verzweigungswerth, Exponentenpaar (PDF 85); "positive" Seitenrichtung (PDF 86);
positiven Umlauf (PDF 87); Exponentendifferenz (PDF 92). Gauss's "positiv laterale Einheit" is
only mentioned, so it is a plain `q`. `em` is used for the spaced "acht" (PDF 92) and the italic
"positive" (PDF 94). Spaced names (Kummer, Crelle, Gauss, Euler'sches, Fourier'schen) are plain,
following the conventions.

## Renumbered divisions

None. Articles 1-8 keep their numbers. Cases I-III are `dl` items titled with their printed labels.

## Conventions to add

- **Multiplication by a point on the baseline** (6.3 = 18, PDF 93-94): written `\cdot` here,
  following the standing rule for a raised multiplying point, so that it is not read as a decimal.
  ch3 writes such points as `.` (`1\,.\,3\ldots`). The book should choose one.
- **Riemann's P-symbol**: `P\begin{Bmatrix}...\end{Bmatrix}` for the three-row form,
  `P\begin{pmatrix}...\end{pmatrix}` for the two-row form, with the variable in a last column.
  Other entries that use P-functions (the Anmerkungen in ch5, the Nachlass) should match.
- **A display label printed at the start of a text line that runs on** ("(2) formula = einer ganzen
  Zahl, womit ...", PDF 88): kept as text, not a display.
