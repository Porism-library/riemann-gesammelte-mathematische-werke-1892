# Notes: ch11, XI. Ueber das Verschwinden der Theta-Functionen

PDF 228-240, printed pages 212-224. File: `source/entries/ch11.ptx`.

## What was done

- Read every page image; prose from `./scan pagetext` checked against zooms; all mathematics
  read from zooms at 263-600 dpi.
- Structure: an introduction (source note and the two opening paragraphs, with Riemann's row
  notation) and six articles as sections with empty titles (`ch11-art-1` ... `ch11-art-6`).
- 17 hand-tagged equations (labels restart in each article), 64 displays in all; each page's
  display count was checked against the scan (see manifest).
- Page comments `<!-- page N (PDF M) -->` at each printed page start.
- `./scan validate`: clean; every reference has a target.
- No text on these pages lies outside the entry, so there is no `left-out.yml`.

## Macro added to `source/main.ptx`

- `\newcommand{\Rseq}[3]{\overset{#1}{\underset{#2}{#3}}}`: Riemann's notation for a row,
  defined on PDF 228. The page prints the upper bound and the 1 at full size above and below the
  index letter, with the general term in parentheses beside it, all in tall parentheses. The
  macro sets the bounds at script size (a typographic difference). For example `\vartheta\left(\Rseq{p}{1}{\nu}\,(v_\nu)\right)`
  for ϑ(v_1, ..., v_p). The index letter is ν nearly everywhere, μ on PDF 236 and 238, and ϱ in
  (4) of art. 5 (PDF 239).

## Conventions to add

- Riemann's row notation (PDF 228 onward): `\Rseq{upper}{lower}{index}` followed by the general term,
  with the outer parentheses written as `\left( ... \right)` where the page prints them (the page
  sometimes prints it with no outer parentheses, as in "für ν(v_ν = r_ν)", PDF 234).
  Other entries using this notation (e.g. ch6, if it does) could reuse it.

## References

- "Die zweite Abtheilung meiner im 54. Bande des mathematischen Journals erschienenen Theorie
  der Abel'schen Functionen" (PDF 228): `xref` to `ch6` on the title, an XREF comment
  `ch6, Zweite Abtheilung` after "Die zweite Abtheilung", and "mathematischen Journals" as `pubtitle`.
- "im §. 22", "in §. 22" (PDF 229): `§. 22<!-- XREF: ch6, §. 22 -->`.
- In-entry references: (1), (2) etc. and "§. 4, (5)", "§. 4, (1)", "§. 3" are `xref`s to
  the equations and articles of this entry.

## Judgments for the reviewer

1. **Result of art. 6 as a `theorem`** (PDF 240): "folgendes Resultat:" introduces three
   statements in upright type, with no heading. They are marked up as one unnumbered-in-print
   `theorem` (four paragraphs, including "Und umgekehrt:"). PreTeXt adds a heading and number.
2. **The theorem of art. 1 left as prose** (PDF 229-230): "Wenn also die Function ϑ(...) ...
  verschwindet *und nicht identisch für jeden Werth von z verschwindet*, so ist (...)" is a sentence
   of the running text, later called "Dieser Satz". Only the clause in italic is italic on the page. Kept as a paragraph,
   with that clause as `em`.
3. **Art. 3 (1) and art. 4 (1)** (PDF 232, 234): labelled braces containing words and formulae.
   They are set as hand-tagged displays with the words in `\text{}`. Art. 4 (1) is entirely a
   sentence ("Bezeichnen wir die Derivirte von ϑ(v_1, ..., v_p) nach v_ν mit ϑ'_ν, ..."); its
   words are therefore inside the mathematics.
4. **ζ in "als Function von ζ_{p+1}"** (PDF 232): zoomed at 600 dpi, clearly ζ. It agrees with
   the text's use of (σ, ζ) as coordinates of the points η and z for the points ε (PDF 234,
   236), so it is not treated as a misprint.
5. **ν subscripts that look like r** (PDF 232, 234, 239, passim): worn small ν (e.g. e_ν in
   "(u_ν − e_ν)", ϑ'_ν, the ν_1, ..., ν_m of art. 5 (4), which the text names "ν_1, ν_2, ..., ν_m").
   They are read as ν, following the conventions' v/ν rule.
6. **Superscripts (μ) printed like (u)** in several sums (PDF 230, 233, 238): read as (μ),
   worn type.
7. **Inline factors** dζ_1/(∂F(σ_1, ζ_1)/∂σ_1) (PDF 234) and dz_1/(∂F(s_1, z_1)/∂s_1)
   (PDF 236) sit at the start of a line in the text, not centred: set inline.

## Faint or broken marks (kept at their sensible reading, with a comment in the source)

- PDF 228: a speck under the e of "die" ("dię Substitution"): read "die".
- PDF 230: in the congruence at the top, the second letter "e_2" shows no crossbar (looks like
  c_2): a broken e.
- PDF 232: a dot far right of the line "η_{p+1}, η_p, ..., η_{p−m+1}": a speck.
- PDF 239: a speck above the upper limit p of the sum in art. 5 (4).
- PDF 239: a dot centred above "=" in "ϑ(...) = 0" (the equation for n): a speck, read as =.
- PDF 240: a tick before the superscript (μ) of the first u in the inline formula
  "aus ϑ(...) = 0": a speck, read as u_ν^{(μ)}.

## Looks wrong in the original

Nothing found that is clearly a misprint.

## Renumbered divisions

None. The articles 1.–6. keep their numbers as section numbers.

## Unreadable

Nothing.
