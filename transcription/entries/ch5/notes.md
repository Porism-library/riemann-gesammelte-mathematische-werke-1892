# Notes: ch5, V. Selbstanzeige der vorstehenden Abhandlung (PDF 100-103)

## What was done

- Read job.yml, the skill's SKILL.md, scans.md, pitfalls.md, the book's conventions.md, and
  survey.yml (which assigns the "Anmerkungen zur Abhandlung IV." on PDF 102-103 to this entry).
- Pass 1: manifest in `manifest.md`.
- Pass 2: `source/entries/ch5.ptx`. Prose from `./scan pagetext` checked against the page
  images; every formula read from zooms (300 dpi, 600 dpi for the exponents of S and the last
  Π line). Structure: the Selbstanzeige is the chapter's `introduction`; the Anmerkungen are a
  `section` (`ch5-anmerkungen`) with one `paragraphs` per note, titled "(1)" to "(4)"
  (`ch5-anm-1` ... `ch5-anm-4`), following the conventions file.
- Two figures cropped from PDF 103: `assets/ch5-figure-1`, `assets/ch5-figure-2`.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: PDF 100: 1; PDF 102: 4; PDF 103: 2. The file has 7 `md`.
- Nothing left out; no `left-out.yml` needed (the entry fills PDF 100-103 from its heading to
  the rule at the foot of PDF 103; ch6 begins on PDF 104).

## Cross-references

- "Beiträge zur Theorie ... darstellbaren Functionen" (PDF 100, the quoted title): `xref` to `ch4`,
  inside `<q>`.
- "Inaug. Diss." (PDF 101): `xref` to `ch1`; "(Art. 20)": `xref` to `ch1-art-20`.
- "(Zu Seite 73.)" → `ch4-art-3`; "(Zu Seite 81.)" → `ch4-art-7`; note (3) "(Zu Seite 82.)" →
  `ch4-art-7` (the mark (3) is on p. 82 in art. 7); note (4) "(Zu Seite 82.)" → `ch4-art-8`
  (the mark (4) is in art. 8, also p. 82). Per conventions: the article printed on that page.
- "aus (3)" (note 1) and "Formeln (3) auf S. 73" (note 2): both to `ch4-eq-3a` (ch4 tags
  two lines (3); the first, ch4-eq-3a, is taken as the target).
- ch4's marks (1)-(4) are written there as `<!-- XREF: ch5, Anmerkungen zur Abhandlung IV, (n) -->`;
  the targets are `ch5-anm-1` ... `ch5-anm-4`. I did not edit ch4.

## Looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 103, note 2: "in dem Viereck 0, ∞ 1, 1/x": no comma after ∞.
- PDF 103, note 2: the list of coefficients prints Latin "a_γ" (closed bowl with tail, clearly
  different from the α beside it at 600 dpi) where α_γ is meant.

## Faint or broken marks (kept at the sensible reading, comment in the file)

- PDF 101: a small low speck after "Transformationen" (before "ersten und zweiten Grades"),
  like a comma or point; no punctuation transcribed.
- PDF 102, last Π line: in e^{πi(α'+β+γ)} the prime touches the α and the pair looks like "d";
  read α'.
- PDF 102, first Π line: a speck on the minus in Π(−α' − β' − γ'); ignored.
- PDF 103, "Auch diese": blot on the "d"; read "diese".

## Judgments for the reviewer

- The quoted paper title on PDF 100 is set spaced (Sperrsatz) as a title; kept plain inside
  `<q>` and made the link text of an `xref` to ch4 (with `<m>` inside the link text).
- "Die für sie jetzt gewöhnliche Benennung hypergeometrische Reihe" (PDF 100, plain type):
  marked `<term>hypergeometrische Reihe</term>` as a name being introduced.
- "in seiner Integralrechnung" (Euler, PDF 101) and "Abhandlung über Kugelfunctionen"
  (Dirichlet, PDF 103) are descriptions rather than printed titles: left plain, not `pubtitle`.
- "Dirichlet's Werke": only "Werke" in `pubtitle`, following ch3's "Gauss, Werke".
- "Kön. Soc." (the Göttingen society) is not a publication: plain.
- The source line "(Göttinger Nachrichten, 1857, Nr. 1.)" is a paragraph at the head of the
  introduction, as ch4 does for its source line.
- Note 1's four lines are one display with two aligned column pairs; the relations on PDF 103
  are aligned on the second "=" as printed.
- Figures: no caption is printed (empty `caption`), set after the paragraph they stand beside.
  The crop of figure 2 cannot avoid a corner of the "P" and the full stop of the display
  "(1 − e^{2απi})(1 − e^{−2βπi}) P." at its lower left, which touch the figure's box.
- Page 86 (PDF 102) prints no page number; the page comment uses the page map's 86.

## Renumbered divisions

None.

## Conventions to add

- Anmerkungen printed after a different entry (here IV's after V): the section is titled as
  printed ("Anmerkungen zur Abhandlung IV"), ids use the host entry's prefix (`ch5-anm-n`),
  and each "(Zu Seite N.)" links into the entry the notes belong to.
