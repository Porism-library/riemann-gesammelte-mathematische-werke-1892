# ch5-figure-2: Pochhammer's double loop

- **Measuring.** The scan's paper is grey, darker than the ink threshold of 210, so
  `./fig sample` read every column as one solid run. The overlay in `compare.png` is red
  all over, and its match figures (20% / 96%) mean nothing. I could not re-run `init` with
  a lower `--ink`, because only `./fig` was allowed and `.fig.json` cannot be written. All
  coordinates were read by eye from `./fig zoom` pictures (6 to 8 pixels per unit), and
  the redraw was checked against the scan side by side, not through the overlay.
  The worker may want to set the folder up again with `--ink 160` and rebuild before review.
- **Structure.** The path is one closed curve, drawn as one closed spline in the order it
  is travelled. It crosses itself three times: in the middle at about (229,122), on the
  dashed line, and lower down at about (153,68) and (302,66). The arrows agree with this
  order: right along the top of the outer arc, then up and left through the middle, round
  a, right along the bottom, round b, then down and left through the middle.
- **Centre arrows.** Each is a straight stroke beside one strand, with its head partway
  along. The upper head's tip is at about (214,145) and its shaft runs on to (203,154);
  the lower head's tip is at about (212,102) and its shaft runs on to (206,97.5). Each is
  drawn as a line ending at the tip with `arrows="1"`, plus a plain line for the overrun.
  PreFigure's heads are smaller than the engraved ones.
- **Top arrow.** It lies inside the outer arc, just below its top, and curves slightly with
  it: a spline through (172,242.5), (200,245.3) and (232,245). As engraved, the head's
  tip seems to sit at about x 232, with a thin tail running on to (247.5,243.7), so I drew
  it like the centre arrows. The zoom does not show clearly where that tip is. The bottom
  arrow's head is at the end of its stroke (252,71).
- **Points a and b.** Small crosses at (88,123.5) and (371,121), each drawn as two short
  strokes. The dashed line from a to b falls about 3 units from left to right, as engraved.
  Dashes are about 8 units with gaps of about 11; the scan's dashes vary in length.
- **Labels.** a and b are italic lower-case letters, bold in the scan, set above and
  slightly left of their crosses.
- **Left out.** The "D"-like mark in the bottom-left corner (about x 0–10, y 15–30) is part
  of a letter cut by the crop, not part of the figure.
- **Annotations** are in German, the language of the text around the figure.
