# Notes: ch14, XIV. Ein Beitrag zur Elektrodynamik

Printed pages 288-293, PDF 304-309. Source: `source/entries/ch14.ptx`.

## What was done

- Pass 1: manifest in `manifest.md` (two unnumbered sections, 29 unnumbered displays, no
  figures, footnotes, numbered items or bibliography).
- Pass 2: prose from `./scan pagetext`, checked line by line against zooms; every display
  read from zooms at 300 dpi (600 dpi for the first P display on PDF 307). Words hyphenated
  at line ends were joined (mitzutheilen, Zusammenhang, Lichtgeschwindigkeit,
  Differentialquotienten, Dichtigkeiten, Potentialfunction, aufheben, vernachlässigen,
  Wissenschaften, Gesellschaft, Poggendorff's, dahinfallen); none occurs hyphenated mid-line.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays per page, page vs file: 304: 1/1, 305: 5/5, 306: 8/8, 307: 5/5, 308: 7/7, 309: 3/3.

## Structure

- Text before the first heading is the chapter's `introduction` (with the source line
  "(Aus Poggendorff's Annalen der Physik und Chemie, Bd. CXXXI.)" as its first paragraph).
- "Erfahrungsmässiges Gesetz der elektrodynamischen Wirkungen." (PDF 305) and "Ableitung
  dieses Gesetzes aus der neuen Theorie." (PDF 306), bold and unnumbered, are sections
  `ch14-sec-gesetz` and `ch14-sec-ableitung`; PreTeXt numbers them 14.1, 14.2 (as ch13 did
  with its unnumbered "Plan der Untersuchung").
- The editor's closing note (PDF 309: short centred rule, small type, signed "W.") is the
  chapter's `conclusion` (`ch14-editor-note`), since it follows the last section; the
  signature is kept as text at the end of its last paragraph, as nachtraege-2 does.

## Renumbered divisions

None (the two sections were unnumbered in print; nothing refers to them).

## Title

The page prints "Ein Beitrag zur Elektrodynamik." with k (title and running heads, PDF
304-309); survey.yml and the placeholder had "Electrodynamik". The title is written as
printed. The comment in `main.ptx` before the include still says "Electrodynamik"; I did
not change it (only macros may be changed there). A reviewer may want survey.yml and that
comment corrected.

## Looks wrong in the original (kept as printed)

- PDF 307, first display, `P = -\int_0^t \Sigma\Sigma\varepsilon\varepsilon' F(t - r/\alpha, \tau) d\tau`:
  the first argument of F is a Latin t at 600 dpi (crossed stem, unlike the τ beside it).
  Since τ is the variable of integration and the same expression appears with τ − r/α in
  the next display but one (PDF 307) and in the editor's note (PDF 309), τ is probably
  meant. "As printed" comment in the source.

## Faint marks (kept at the sensible reading, not questions)

- PDF 306: a speck over the first e of "demselben" (line "tentialfunction, wenn sich in
  demselben"); not an accent.
- PDF 308: "von" in "von gleicher Ordnung" has a blotted o.
- PDF 308: a speck over τ in "τ + σ" of the second display; read τ.
- PDF 307: "verschwindet." — the stop is set slightly high; a full stop.
- PDF 309: a speck to the right of Riemann's last display, level with the next text line;
  not punctuation, and none is written.

## Judgments for the reviewer

- PDF 305: "(n — 1) ten Ordnung" written `<m>(n - 1)</m>ten` (the space before "ten" is
  treated as typographic).
- PDF 305: `e^{-\frac{c}{\beta}}` read from the small raised fraction.
- PDF 306: last display `-\varepsilon\varepsilon' F(t - r/\alpha, t)` has second argument
  t (not t'); this is what the page prints and is consistent with "zur Zeit t", so no comment.
- ΣΣ (letter-size slanted capital sigma) is `\Sigma\Sigma`, as in ch13. Products are
  written as printed (cc, rr, αα, εε').
- PDF 308: "F'(τ, τ+σ) − F'(τ, τ) durch σ dd'(1/r)/dτdτ" is one display line, with "durch"
  as `\text{ durch }`.
- Spaced names (Kohlrausch, Weber, Busch, Bradley's, Fizeau, Riemann, Clausius) are plain
  text, per the conventions.
- No `term`: the entry defines no term (β, d, d', F, H, P are letter assignments).

## Conventions to add

None needed beyond the existing file (ε `\varepsilon`, ϱ `\varrho` used as it says).
