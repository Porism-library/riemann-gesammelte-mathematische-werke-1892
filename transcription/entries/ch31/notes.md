# Notes: ch31, XXXI. Zur Theorie der Abel'schen Functionen (PDF 503-520, printed 487-504)

## What was done

- Pass 1: read all 18 page images beside the OCR; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch31.ptx`. Prose comes from the OCR,
  checked against the page; all mathematics comes from zooms (300 dpi, 600 dpi where ξ/ζ was in doubt).
  Page comments for printed pages 487-504.
- Pass 3: `./scan validate` is clean; every reference has its target.
- The chapter runs to the foot of PDF 520 and ends with a short rule. The next entry starts
  on PDF 521, so nothing is left out and there is no `left-out.yml`.

## Checks made

- Every characteristic sum on PDF 511 and 516, and the list of 22 characteristics on PDF 516,
  was checked mod 2 against (p), (q), (r), (n), (d)-(g) and the assumed values on PDF 515. All
  agree, which supports the digit readings. So do (k_1) ... (k_2'') on PDF 520: each pair sums
  to (p+q+r) = (001/000), and (k_1) = (n+d+e+p+q+r) checks.
- ξ against ζ was settled on zooms throughout PDF 511-520 (ζ has one bow; ξ zigzags). Key
  places: (10) on PDF 511, the group headings on PDF 514 (√xζ, √zξ), and the three groups on
  PDF 517 ((√xζ) = (√zξ), (√yζ) = (√zη)).
- Displays counted page by page against the scan. They match, except on PDF 518: there the
  page sets "(k_1+q+e) = (n+d+q+r)" / "oder" / "(k_1+q+e) = (n+d+p+r)." as one block with
  "oder" in the margin, and the file has two displays with "oder" between them.

## Looks wrong in the original (kept as printed)

- PDF 518 (p. 502), last display: "k_2 = (n + d + e)." The parentheses round k_2 are missing,
  where every other characteristic has them. Marked with an `As printed` comment.

## Judgments for the reviewer

- **Footnote displays (PDF 513-514).** Footnote *) on PDF 513 sets two determinants and two
  equations as displays. PreTeXt allows no `md` in `fn` (tested: schema error), so they are
  inline `<m>` in the footnote, with a comment. This departs from the rule that displays stay
  displays.
- **Equations sharing one number** ((3), (7), (8), (14), (17), (19), (20), (21), (25)): each
  is one `md number="yes"` holding `aligned`/`gathered`, as in ch26. (21) nests an `aligned`
  inside a `gathered` to keep its two rows of three entries above its eight rows of pairs.
- **Numbering:** (1)-(25) form one consecutive run, so `number="yes"` throughout. PreTeXt shows
  them as 31.1-31.25. "(nach 8)" on PDF 511 is an xref with custom text "8".
- **Page references in the entry:** "S. 492, 493" (PDF 516) points to the paragraph on p. 492
  that begins "Führen wir als Variable" (`ch31-p-492`), where the criterion (5)/(d) = (a+b+c)
  is derived. "(S. 500)" (PDF 518) points to the paragraph "Es gilt nun von drei Abel'schen
  Functionen ..." (`ch31-p-500`). That theorem ("der Satz, dass ...") sits inside a running
  sentence with its proof, so it is left as a paragraph, not a `theorem` block. A reviewer may
  prefer a `theorem`.
- **References to ch6** (Theorie der Abel'schen Functionen, not yet transcribed): the title is an
  `xref` to ch6, with each article and page left as an XREF comment: Art. 23 / S. 134
  (PDF 503), Art. 7 / S. 113 (PDF 506), Art. 10 / S. 118 (PDF 506), Art. 5 / S. 107 (PDF 507).
  This assumes the page offset of 16 holds for ch6, as the page map says.
- **Horizontal rules** (PDF 505, 506, 507, and the closing one on 520) are XML comments only. They
  separate the parts of the argument, but PreTeXt has no element for them.
- **Gauss's notation** "p.p+1" and "p−2.p−3" (meaning p(p+1), (p−2)(p−3)) on PDF 507 are
  kept as printed with `\cdot`. So are "28.27" and "6.63" on PDF 510, where the dot multiplies.
  In the footnote's first equation (PDF 514), the low point in "αα'α'' . ββ'β''" is read as
  multiplication (`\cdot`).
- **Upright w** (the number of branch points, PDF 506) is `\mathrm{w}`.
- **"p ≧ 3"** (PDF 505) is printed as > with two bars above it. Written `\geqq` per the conventions.
- **"Abel-/schen"** divided at a line end (PDF 510, 517) is written "Abel'schen", as the entry
  spells it everywhere else.
- **Terms:** Abel'sche Functionen, Charakteristik, ungerade, gerade, Summe zweier
  Charakteristiken, zu einer Gruppe gehörig, Gruppencharakteristik, Moduln der Classe. The
  spaced "homogene" (PDF 507) is `em`.
- **Faint marks:** a speck over the 1 of "2^p + 1" (PDF 505); a blot on "Abel'schen" (PDF 515);
  "a_{2.2}" with a point for the comma (PDF 509), written a_{2,2}. All are kept at their
  sensible reading.

## Conventions to add

- The two-dot ellipsis ", . . ," in sequences (e_1, e_2, . ., e_p) is written `\ldots`.
- A characteristic (two rows of 0/1 digits in parentheses) uses the new macro
  `\Kar{0\,0\,1}{0\,0\,0}` (added to `docinfo/macros`), digits separated by `\,`.
- Riemann's degree mark, a number set above a function ("F(x, y, z)" with 2p−2 above it), is
  written `\overset{2p-2}{F(x, y, z)}`.

## Renumbered divisions

None (the chapter has no divisions).
