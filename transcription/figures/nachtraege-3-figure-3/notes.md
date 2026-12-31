# nachtraege-3, Fig. 3: notes

Measured: A = (37, 262), B = (176, 487.5), D = (175, 41), O = (175.5, 262), where B D and
A C cross. Strokes are about 2.5 units thick. The arcs were traced with `sample` and `zoom`.
Angle labels: nu twice at B and twice at D, mu twice at A and twice at C, a one-half in each
of the four right angles at O. The lower-left one-half, in front of the O, is poorly printed.

## Corner C (correction round 1)

The crop stops at x = 312, just before C. There the arc B C is at y ≈ 277.5 and the arc C D
at y ≈ 245, both still closing in (zoom `right-edge`). If the arcs keep their slope at the
edge (about -3.4 and +3), they meet the line A C (y = 262) at x ≈ 316 to 318. Mirroring A
about B D gives x ≈ 314. I set C = (316.5, 262) and closed both arcs and O C to it, so the
drawing is now a closed quadrilateral. The annotations describe C as the right corner on
B C, C D and A C, with nothing about a cut.

**Not settled: the corner and the letter C are not visible.** `./fig build` only accepts a
canvas 312 units wide, the crop's size; I tried 345 and the build refused it. So the corner
at x ≈ 316 falls about 4 units outside the picture, and a label C to its right
(x ≈ 330) cannot be shown. I did not move a C into the drawing, because the scan has no
letter there. To fix this, the crop `assets/nachtraege-3-figure-3.pdf` needs to be cut
wider from pdf page 665 (printed page 83), about 30 to 40 units more on the right. Then the
canvas can be widened and a label C added at about (330, 262). I could not look at the full
page here.

The build's overlay shows the whole scan area red, because the grey paper counts as ink at
the current threshold (the "15 %" coverage figure comes from this). The black lines lie on
the scan's lines. Setting the folder up again with a lower `--ink` would give a cleaner
overlay.

The annotations now say "mü" and "nü" everywhere (tri-AOB used to say "mü pi" and "nü pi").
