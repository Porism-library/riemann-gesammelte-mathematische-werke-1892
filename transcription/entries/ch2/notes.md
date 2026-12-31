# Notes: ch2 (printed pp. 49–54, PDF 65–70)

## What was done
- I read all six pages from their images. I took the prose from `./scan pagetext` and checked it against the page images. I read every formula on PDF 66–68 from 300-dpi zooms.
- I wrote the entry into `source/entries/ch2.ptx` with a page comment for each printed page. `./scan validate` is clean, and every reference has its target.
- Display count: PDF 67 has 6 displays and PDF 68 has 6; the file has 12 `md`. There are 3 footnotes. The two conditions on PDF 69 are a list (`ol`, marker "1)").
- The entry ends on PDF 70 with a short rule. There are no Anmerkungen and nothing left out, so there is no `left-out.yml`.

## Judgments for the reviewer
- **Title** (PDF 65): the page prints "ponderabeln". The job's title has "ponderablen", but I kept the scan's spelling. Line-end hyphens "Span-/nungselectricität" are joined.
- **Sub-heading** (PDF 65): the small-type line "(Amtlicher Bericht … 1854.*)" is a plain first paragraph, with its footnote. It is not an `introduction`, because a chapter cannot have bare paragraphs after an introduction.
- **Terms** (PDF 65): "Den ersten Theil nennt man die disponible Ladung, den zweiten den Rückstand." I marked both as `<term>`. The print does not set them off.
- **"Coulomb-/schen"** (PDF 70, line 7): the line break falls after "Coulomb-", which has no apostrophe. I joined it to the spelling the entry uses elsewhere, "Coulomb'schen" (PDF 66 twice, PDF 70), and left a comment.
- **Speck after "Einflüsse"** (PDF 66, about line 27): a faint raised dot, which the OCR read as an apostrophe. I treated it as a blemish and left a comment.
- **"sowohl"** (PDF 70, "und sowohl einem grösseren"): there is a slightly wider gap after "so", but the letters are not spaced. I did not treat it as Sperrsatz.
- **ξ / ζ** (PDF 67): read on a zoom as "= αξ, αη, αζ" and "durch ξ, η, ζ". The first letter has the extra middle bulge of ξ; the third matches the ζ of the list.
- **Signs** (PDF 67–68): checked on zooms. Components are −∂u/∂x − β²∂ϱ/∂x. In equilibrium ∂u/∂x + β²∂ϱ/∂x = 0, u + β²ϱ = Const., and u − β²(Δu) = Const. These agree with ϱ = −Δu, so there is no misprint.
- The OCR missed the "u" in "von einem bestimmten Zeitpunkte an u" (PDF 67); the page prints it, and the file has it.
- Spaced personal names (Kohlrausch, Ohm, Weber, Kirchhoff, Franklin'sche) are plain text, following the conventions.
- "4π^te Theil" (PDF 66) is written `<m>4\pi^{\text{te}}</m>`.
- Footnotes (PDF 69): "Abhandlungen d. k. sächs. Ges. d. W." and "Poggendorff's Annalen" are `pubtitle`. The "Ges." and "I." are read on a zoom.

## What looks wrong in the original
- Nothing confirmed.

## Unreadable
- None.

## Renumbered divisions
- None.

## Conventions to add
- An entry's small-type sub-heading under the title (a report or lecture line) becomes a plain first `p`, with a comment, when the entry has no divisions.
