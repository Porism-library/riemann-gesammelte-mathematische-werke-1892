# Notes: ch22, Commentatio mathematica (PDF 407-439)

## What was done

- Surveyed all 33 pages (OCR text and page images), wrote `manifest.md`.
- Transcribed the whole entry into `source/entries/ch22.ptx`: the prize question and motto, Riemann's Latin text (articles 1-5, Pars prima, Pars secunda; PDF 407-420), and Weber's German Anmerkungen (1) and (2) (PDF 421-439). Prose from the OCR text checked against the page images; every display read from zooms (300 dpi; 600 dpi where a subscript or prime was in doubt).
- `./scan validate`: clean; every reference has its target.
- Displays counted on every page against the file: they agree (PDF 408: 6, 409: 8, 410: 5, 411: 9, 412: 4, 413: 5, 414: 6, 415: 9, 416: 8, 417: 3, 418: 10, 419: 3, 420: 2, 421: 5, 422: 8, 423: 10, 424: 10, 425: 4, 426: 10, 427: 7, 428: 8, 429: 13, 430: 9, 431: 8, 432: 12, 433: 10, 434: 13, 435: 8, 436: 9, 437: 10, 438: 10, 439: 8).
- Nothing on the first or last page belongs to another text, so there is no `left-out.yml`.

## Structure (judgments)

- Article 1 comes before the heading "Pars prima", so it is a section with an empty title (22.1, shown as the printed "1."). Pars prima and Pars secunda are sections 22.2 and 22.3 (they have no number in the original). Articles 2-5 inside Pars prima are `paragraphs` titled "2"-"5" (ch13 does the same for its articles). Pars secunda has no numbered articles. The Anmerkungen are section 22.4, with notes (1) and (2) as `paragraphs`, as the conventions say.
- Pars secunda has a second heading in spaced type, "De transformatione expressionis Σb_{ι,ι'} ds_ι ds_ι' in formam datam Σa_{ι,ι'} dx_ι dx_ι'." A section cannot have a `subtitle`, so the two headings are joined in the title: "Pars secunda. De transformatione …".
- The heading's "Ill^ma" (and "ill^ma", "Ill^ma" in the text) is written "Illma"/"illma", because PreTeXt has no superscript in text. The running heads print it the same way.
- The prize question is a `p` wrapped in `<q>`. The motto is a plain `p`; it is printed flush right in small type, and there is a comment saying so.
- The indented blocks of art. 1 (the two questions) are `blockquote`s, with "deinde" between them.
- The labels (1)-(4) on PDF 409 and (3), (4) on PDF 418 stand inside one display line, before their formulas. They are written in the line, and references to them are xrefs to that line.
- "1⁰." / "2⁰." (PDF 413-414) are written `1<degree/>.`, `2<degree/>.`.
- Anm. (1) "(Zu Seite 403.)" and Anm. (2) "(Zu Seite 404)." are xrefs to the paragraphs that hold the marks (ch22-p-anm-1, ch22-p-anm-2). "S. 402" in the Anmerkungen is an xref to (5) of Pars secunda, where p is defined (PDF 422, 427), or to (I), where (ιι', ι''ι''') is defined (PDF 427, 436).
- The references to ch13 are: "Ueber die Hypothesen …" (S. 272) → `ch13`; "Hypothesen der Geometrie II, 2, S. 279" → `ch13-sec-II-art-2`; "Seite 282" (PDF 430) has an XREF comment for ch13 II, 4, the line element of constant curvature (that display in ch13 has no xml:id).
- On PDF 438, "Nun folgt aus (1, 3)": no display is labelled (1, 3). It is linked to (3,1) on PDF 437, which is the same condition because (ιι', ι''ι''') is symmetric in its pairs, and a comment says so. A reviewer should check this.
- Short horizontal rules (PDF 420 after "dentes.", PDF 436 after "besteht.", end of PDF 439) are comments only.
- The editor's closing "W." (PDF 439, flush right) is put at the end of the last paragraph.
- `<term>`: only "Centralcoordinaten" (PDF 422, "die man … nennen kann"). Where the text only assigns letters ("quantitates a conductibilitates resultantes … designant", PDF 408), it is not marked as a term.

## Looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 409: "differerentialis" for "differentialis".
- PDF 417: "Σα_{ι,ι'} dx dx_{ι'}": the first dx has no subscript ι.
- PDF 418: the formula after "et differentiando formulam (3)" is labelled (4) again, after the (4) in the line above it. Its right-hand side is ∂b_{ι,ι}/∂s_{ι''} (checked at 600 dpi), where b_{ι,ι'} is meant.
- PDF 419: "ipsarum ds_ι, δs^ι": the ι of δs is set as a superscript.
- PDF 428: in the first numerator of the large display, the last factor is δx with ι below and a prime above (δx_ι′), where δx_{ι'} is meant.
- PDF 428: "c_i'" with a dotted Latin i, where (11) just below has c_ι'.
- PDF 430: "ds = E dp² + 2F dp dq + G dq²" has no square on ds.

## Faint or broken marks, kept at their sensible reading (each has a comment)

- PDF 409, 413, 416: several commas in the subscripts of the quadratic forms are printed as raised points (b_{3·3}, α_{2·2}, β_{1·1}, …). They are read as commas.
- PDF 411: a speck after "Ponamus,".
- PDF 412: specks beside n and β in ∂n/∂β.
- PDF 417: the subscript of the last s in "Σ ∂s_ι/∂x_ν ∂x_ν/∂s_· = 0, si ι ≷ ι'" is broken. It is read as ι'.
- PDF 417: a speck in "adjiciemus". PDF 419: specks in "evolvere" and "ut", and a doubled minus in "ds_1δs_2 -- ds_2δs_1".
- PDF 422: in "d Σ a_{μ,·} c_ι", the second subscript of a is broken. It is read as ι.
- PDF 427: in the definition of p_{ν,ι,ι'}, the middle numerator's subscript is blotted. It is read as a_{ν,ι'}.
- PDF 431: a speck after a comma. PDF 432: a speck after "folgt:". PDF 436: "0;" in the determinant is read as "0,". PDF 439: a doubled minus in "(x -- iy)".

## Conventions to add

- Subscript ι (iota, dotless): written `\iota`, with its primes `\iota'`, `\iota''`, `\iota'''`.
- ≷ (">" over "<", PDF 417, "si ι' ≷ ι''"): `\gtrless`.
- tang, tg: `\operatorname{tang}`, `\operatorname{tg}`.
- A raised small 0 after an ordinal number (1⁰, 2⁰ = primo, secundo): `1<degree/>.`.
- Superscript abbreviations in text (Ill^ma): written on the line ("Illma").
- Δ is printed in two forms: slanted (the operator Δ of art. 4-5, PDF 410-416) and upright (the triangle's area, PDF 427-428, and Δ in Anm. 2). Both are `\Delta`.

## Renumbered divisions

- Article 1 → section 22.1 (ch22-art-1). Pars prima (unnumbered) → 22.2 (ch22-pars-1). Pars secunda (unnumbered) → 22.3 (ch22-pars-2). Anmerkungen → 22.4 (ch22-anmerkungen). Articles 2-5 keep their printed numbers as paragraph titles (ch22-art-2 … ch22-art-5).

## For the reviewer to check

- PDF 418, (6): the right-hand side is printed Σ_ι ∂s_ι/∂x_ν p_{ι,ι',ι''} (600 dpi). It is transcribed as printed, and it agrees with (2)/(4).
- PDF 435: χ''(β) = k / √(1+β²)³. The radical's bar covers 1+β², and the 3 stands after it. This is written `\sqrt{1+\beta^2}^{\,3}`.
- PDF 430, 431: the radicals in sin √α r, tang √α r / 2 are printed short, covering α only. They are written `\sqrt{\alpha}\, r`.
- PDF 438 "(1, 3)" is linked to (3,1) (see above).
