# Transcription conventions: Bernhard Riemann's Gesammelte mathematische Werke und wissenschaftlicher Nachlass

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/riemann-gesammelte-mathematische-werke-1892-glyphs.png`.

## Glyphs

- **a / α**: Italic a has a closed upper bowl and a short tail on the right at the baseline; α is a rounder open loop whose right side ends in two small spurs, looking like a fish with no top stroke. On PDF 85 a, b, c (branch values) and α, β, γ (exponents) are each defined in words in the same paragraph. Write: `a, \alpha`. (see PDF 85)
- **v / ν**: Italic v (a variable, the theta arguments v_1, ..., v_p) is narrow, with a sharp, pointed bottom; ν (an index, as in K_ν, u_ν, du_ν') is shorter and wider, with a rounded bottom and a hooked left stroke. On PDF 229 both are on the same page: v for the variables, ν for subscripts. Write: `v, \nu`. (see PDF 229)
- **n / η**: η has a long descender on the right stem below the baseline; italic n sits on the baseline. PDF 229 has 'Punkten η unabhängig', with η the points and n, u in the same words. Write: `n, \eta`. (see PDF 229)
- **≦ / ≧ (double-barred inequality)**: Non-strict inequalities are printed with a doubled bar under the sign (≦, ≧), not with the single-bar ≤ ≥. Write \leqq and \geqq. Strict < and > have no bar. Write: `\leqq, \geqq`. (see PDF 212)
- **ζ / ξ**: Both are on PDF 163, in the same formula. ζ (zeta, the function ζ(s) of s) has one curved stroke: a small cap at the top, then one bow down to a tail below the line. ξ (xi, the function ξ(t) of t) is taller, with an extra bulge in the middle, so it zigzags in three curves before the tail. The argument also tells them apart: ζ goes with s, ξ with t. Write: `\zeta, \xi`. (see PDF 163)
- **ϑ / θ**: The theta function is always set with the script form ϑ (open loop, with a tail curling to the right); no upright θ was seen in the 1892 volume. Write \vartheta. Write: `\vartheta`. (see PDF 229)
- **ε (lunate)**: Epsilon is the rounded, open form ε (as in ε_ν π i on PDF 229); write \varepsilon. The set-membership sign ∈ does not occur. Write: `\varepsilon`. (see PDF 229)
- **Π (Gamma function)**: Π(s) is Gauss's factorial function, Π(s) = Γ(s+1), not a product; keep Π as printed (\Pi) and do not convert to Γ. Write: `\Pi(s)`. (see PDF 161, 162)
- **Non-strict inequalities in other printed forms**: The sign also appears as "<" with one or two bars *above* it (PDF 27, 42, 47, 48) and as ">" with a single bar *below* (PDF 48, "π_1 > p_1 ≥ 0", next to a double-barred-above "<" in the same line). All of them mean "not greater / not less than". Whatever the number or position of the bars, write `\leqq` and `\geqq`; never `\leq`, `\geq`. (see PDF 48)
- **Variant Greek letters**: Write them as printed: ϱ `\varrho`, ϰ `\varkappa`, φ `\varphi` (and ε `\varepsilon`, ϑ `\vartheta` above). (see PDF 42, 48)
- **Lower primes**: A letter with one to three commas set as a subscript (O_, X_, ds_, ξ_) is a lower prime. Write `X_{\prime}`, `X_{\prime\prime}`, `X_{\prime\prime\prime}`. (see PDF 29)

## Text

- **Spaced type (Sperrsatz)**: A spaced personal name (Gauss, Riemann, ...) is plain text. A spaced common word, set for stress, is `em`. A spaced block head ("Lehrsatz", "Anm.") is absorbed into the theorem-like block. (see PDF 22, 24)
- **Editors' Anmerkungen**: Each editors' note at the end of an entry is a `paragraphs` titled "(n)", with `xml:id` `chN-anm-n`, inside a section for the Anmerkungen. The mark in the text is `<xref ref="chN-anm-n" text="custom">(n)</xref>`; a mark on a heading moves to the start of the block's first paragraph. The note's "(zu Seite N.)" is an `xref` to the article printed on that page, with custom text "Seite N". (see PDF 62-64)
- **Rows of asterisks** between groups of articles: an XML comment only (`<!-- Original: three asterisks ... -->`, saying what they separate), until the book chooses a visible mark. (see PDF 23, 45)
