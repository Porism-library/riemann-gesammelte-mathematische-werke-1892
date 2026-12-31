# ch5-figure-1 notes

- With the scan-ink threshold set at setup, the scan's grey paper counts as ink: `./fig sample` gives one run
  (y 204, length 376) in every column, and the overlay in `compare.png` is red all over.
  So the 14% "scan ink covered" figure means nothing. I could not set it up again with a
  lower `--ink`, because only `./fig` was allowed and `init` needs `python3`. Every position
  below comes from `./fig zoom` (8 px per unit) and `grid.png`. I checked the drawing by
  putting the scan and redraw panels side by side, not with the overlay.
- Corners measured: 1 at (272.5, 372), 0 at (272.5, 51), infinity at (52, 228.5),
  1/x at (502, 228.5). The diagonals are a vertical line x = 272.5 and a horizontal line
  y ≈ 228, both running exactly from corner to corner. The sides are about 2.8 units
  thick and the vertical diagonal is a little heavier, about 3.2.
- The six arrows are straight segments with a filled head, each beside a side or a
  diagonal. I measured their ends in zooms. The directions agree with the transcription
  and with the text's relations, e.g. beta' goes from 1 towards infinity and alpha
  points up from 0.
- The alpha' arrowhead in the scan looks one-sided (a single barb, on the lower side). I
  drew a normal two-sided arrowhead.
- The labels 1, 0, infinity, 1/x, alpha, alpha', beta, beta', gamma, gamma' were read in
  zooms. In the scan they are a larger italic type than PreFigure's default, so they look
  smaller in the redraw. Their centres are placed on the scan's label centres.
