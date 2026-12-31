# Notes: ch28, XXVIII. Fragmente über die Grenzfälle der elliptischen Modulfunctionen

## What was done

- Transcribed the whole entry, PDF 471-494 (printed 455-478), into `source/entries/ch28.ptx`: Riemann's fragment I (Latin, eqs. (48)-(68), lemma, corollary and the lemma's proof), fragment II (formulas for log k, log k', log 2K/π in cases 1)-3)), and Dedekind's "Erläuterungen" (German, eqs. (1)-(46), one footnote).
- Prose taken from `./scan pagetext` and checked against the page images; every formula read from zooms (270-600 dpi).
- Added one macro to `source/main.ptx`: `\dpar{#1}` for Dedekind's double parentheses ((z)).
- `./scan validate`: clean, and every reference has its target.
- Display count checked page by page against the scan.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

1. PDF 474, eq. (63), second term: "− 2/9 tg 3x²/2", where the other terms have "log tg". Confirmed on a 600-dpi zoom: the page has no "log". It should read "2/9 log tg 3x²/2".
2. PDF 493, eq. (36): "D(x) = (m, n)/u". Zoomed at 600 dpi, the denominator is a *u* (open at the top, unlike the *n* beside it). By (32) it should be *n*.

## Judgments for the reviewer

- **Squares on function arguments** (PDF 473-476, eqs. (62)-(68), and cases 1°/2° on PDF 474): the exponent 2 is printed on the numerator of the argument (cos x²/2, cos smπ²/n, sin πs²/n, tg((2x+π)/4)², cos x²). It plainly means the square of the function, as in Gauss's notation. It is kept where it is printed, with one comment at the head of the file. Please check whether the book wants a convention for this.
- **Radicals in (52)** (PDF 471): printed short over *q* alone, so I wrote `\sqrt{q}^3 i`, `\sqrt{q}^5 i`. Expanding the series confirms this reading: the *i* multiplies q^{(2m+1)/2}, so it does not sit under the root.
- **Integral signs with a dot at the top** (PDF 471-479): no upper limit is printed. The dot is the top of a sign printed in two pieces (the same as ch27), so I wrote `\int_0` with no upper limit. Where an upper limit is printed (e^{xi}, 1), it is kept.
- **Lemma and corollary** (PDF 472-473): the general theorem is announced as "tanquam lemma ... theorema" and set as `lemma`. The statement after "Hinc facile deducitur." is set as `corollary`. Neither has a printed heading, so PreTeXt adds "Lemma"/"Corollary". The proof (PDF 476-477) has no "Proof" heading and comes after other text, so it is plain paragraphs.
- **"2.2πi"** (PDF 478, case 2): the multiplying point is on the baseline. I wrote `2\cdot 2\pi i` so that it cannot be read as 2.2.
- **Sum limits**: written as printed, pairs under Σ (`\sum_{1,n-1}^{s}`). In (63)/(64) (PDF 474) the lower pair reads "−∞, ∞", as printed.
- **θ vs ϑ**: the root of unity θ on PDF 489-490 is a closed, upright-looking theta, so I wrote `\theta`. The theta function ϑ₁ on PDF 484 is `\vartheta`, per the conventions.
- **∂** (PDF 488): used as an integer variable, written `\partial` as printed.
- **Defined terms in Dedekind** (PDF 488, 492): `term` on Annäherungssatz, Nenner, Zähler, Gefährte, socius, congruent.
- **Spaced type** made `em` (stress): ganze (PDF 485 twice, 486), jedes (486), irreducibelen, gemeinsamen Theiler, Primzahl (488), constanten rationalen, positiv (489), wachsenden, alle (490), relative Primzahlen (491), reellen, imaginären (492), geraden (493), ungeraden (494). Spaced names (Riemann, Jacobi, Hermite, Gauss, Abel, Dirichlet, Liouville) are plain.
- **Text superscripts** "§^um", "§^o", "Cl^i", "Cl^o", "Cl^us" and "1^0, 2^0" (PDF 471-477) are written as `<m>{}^{\text{um}}</m>` and so on.
- **Horizontal rules** between the cases of fragment II (PDF 477-481), the rule before the lemma's proof (PDF 476), and the closing rules (PDF 481, 494) are recorded as comments only.

## Faint or broken marks (kept at their sensible reading, with comments where useful)

- PDF 476, case 2°: the exponent of the last (−1) is faint, read as *s*.
- PDF 476: "ést" (a speck over the e), read as "est".
- PDF 484: "ganzen Zahlen ş" (a speck under the s), read as *s*.
- PDF 485: "multiplicirt werden.·" (a speck after the full stop), read as a full stop.
- PDF 471 (52), 475 (67) "+ :···", 480 "(ḿ+1)n": specks, ignored.
- PDF 472 (60): the minus in "(4m ← 1)" is broken, read as a minus.

## References

- "(XII)" (PDF 482) is an xref to ch12.
- "S. 242" (PDF 490) is left as printed, followed by `<!-- XREF: ch12, Art. 6, page 242 (PDF 258), the definition of the function (x) -->`. "457" is an xref to `ch28-p-bracket` (PDF 473).
- "formularum 1—7" (PDF 471) refers to Jacobi's Fundamenta nova, § 40, which is outside the book; it has a comment saying so.
- Every reference to a display inside the entry is an `xref` with `text="custom"` and the printed label.

## Renumbered divisions

None. The sections "I." and "II." are 28.1 and 28.2 in PreTeXt, which matches the print. Dedekind's unnumbered "Erläuterungen" becomes 28.3, since PreTeXt numbers every section. Nothing in the book cites it by number.

## Conventions to add

- Dedekind's double parentheses ((z)) (PDF 490-494): `\dpar{z}` (macro added).
- The upright θ for a constant (PDF 489-490): `\theta`, as distinct from the theta function's `\vartheta`.
- Latin/German text superscripts (§^um, Cl^i, 1^0): `<m>{}^{\text{...}}</m>`.
- Squares printed on a function's argument (cos x²/2 for cos²(x/2)): kept as printed.
- tg is `\operatorname{tg}`; "mod." is `\text{mod.}`.
