# nachtraege-4-figure-7: notes

- **Measuring.** `./fig sample` was no use. The scan's paper is darker than the ink threshold of 210, so every column came back as a single run of 1032 units, and the build overlay is solid red over most of the figure. (Where the paper is paler, at the top and bottom edges, the redraw shows blue.) The red and blue in compare.png therefore say nothing about fit. I could not re-run `init` with a lower `--ink` (only `./fig` is allowed). I measured every line from `./fig zoom` images at 2 to 8 pixels per unit, and checked the result by eye against the side-by-side panels.
- **Layout.** There are five rows:
  - **Top row:** a slightly rising line with a small arc over each of α, β, γ, δ and x. Heavier doubled strokes lie under αβ, γδ and from x to the right.
  - **Rows (δ), (γ), (β), (α):** each has its row label and a ∞ with no line at it, the plain segment for the cut it does not touch, and the deformed path.
- **What the text fixed.** Dashed lines run in the second sheet, as the text says. The cuts are αβ, γδ and x∞. I read which strand joins which from the 8-unit zooms:
  - **Row (γ):** the small dashed circle round γ runs on into the outer dashed strand, which ends at the start of the right-hand line at x. The strand from γ itself runs to the dashed hook round x. That hook becomes solid where it crosses the line.
  - **Row (α):** the same pattern holds round α and x.
  - **Row (β):** the arc over α crosses the line and goes on dashed as the lowest strand. It turns solid at x and comes back as the solid curve to β.
- **Unsettled.**
  - The line ends in the rows have no dots in the scan, so none are drawn.
  - The small arcs in the top row are only about 7 to 10 units high; their exact shape is approximate.
  - The labels are set at scale 2.5 to match the size of the printed letters. Their positions are glyph centres read from the zooms.
  - The rejoin near x in row (δ) is approximate: the lower solid curve meets the line with a slight bend.
