# ch20-figure-1 — notes

- **The overlay can't be used for this crop.** The paper is grey, darker than the ink threshold of 210, so `./fig sample` returns one run covering the whole column, and the overlay in `compare.png` is solid red (13% / 100%). I could not re-run `init` with a lower `--ink` because only `./fig` is allowed. So everything was measured by eye from `./fig zoom` pictures (3.5 and 8 px/unit), and the redraw was checked by eye against the scan, not by the overlay. A reviewer should compare `redraw.png` and the scan side by side, or rebuild with `--ink 160` or so to get a usable overlay.
- **The four panels** each have a heavy outer pair of verticals (about 4 units wide) and a thin inner pair (about 1.5 units). The verticals in C and D lean slightly, as in the scan.
- **Panel A**: low stub at y≈56, a straight line from the left inner line (72,56) to the right inner line (210,322), and a high stub at y≈322 out to the outer line.
- **Panel B**: an S-curve traced every 10–25 units. It is level at y≈100 on the left and y≈275.5 on the right, and runs to the right outer line.
- **Panel C**: the three curves cross at about (786,189). The dotted level line (y 190.6 to 188.6, a slight tilt as printed) passes through that crossing. Curves 1 (heavy) and 2 (thin) both end at b (854.5,262.5) on the thin right line, and the heavy stub goes on to the outer line. Curve 2 starts on its own at about (719,117), just right of the left inner line, as printed. The dashed line runs from (712.5,36) to (853.5,327), just under c.
- **Not settled**:
  - Above b the scan prints a blotted mark like a flagged "b" or a "γ". I read it as the label b, as the transcription's description does.
  - Between c and b, the thin right line looks heavier and slightly broken. It may be the dashed line partly overlapping the line, or just ink. I drew only the thin line.
  - The dash and dot patterns (7/3 dashed, 5/3 dotted) are estimates.
- **Labels**: the panel letters are bold italic in the scan and are set here as plain `<m>A</m>` and so on. The labels a, b, c are italic; 1, 2, 3 are numerals.
