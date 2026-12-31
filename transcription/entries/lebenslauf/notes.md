# Notes: Bernhard Riemann's Lebenslauf (PDF 555-574, printed 539-558)

## What was done

- Read the skill, `scans.md`, `pitfalls.md`, and `transcription/conventions.md`.
- Pass 1: looked at every page image (PDF 555-574) beside `./scan pagetext`. Manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/lebenslauf.ptx`. The prose comes from the OCR, checked line by line against the page images, with zooms wherever the OCR and the image disagreed or a mark was unclear. Line-end hyphens are joined; hyphens printed mid-line are kept (Gymnasial-Unterrichtes, Experimental-Physik, März-Revolution, Kaiser-Deputation, Doctor-Promotion, Naturforscher-Versammlung, Facultäts-Sitzung, Theta-Functionen, Mecklenburg-Schwerin, mathematisch-physikalisch(-astronomisch)).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Nothing is left out: PDF 555 is the half-title, PDF 556 is blank (both get page comments), and the entry runs to the end of PDF 574, below which the page is blank. There is no `left-out.yml`.

## Structure

- The title is taken from the half-title (PDF 555). The text page (PDF 557) prints no heading.
- No byline. The survey says the author is Dedekind, from the first preface. An appendix takes no `author` element, and job.yml lists no authors, so there is only a comment.
- No mathematics apart from "<m>5/4</m> Stunden" (PDF 566, printed as a small slanted fraction ⁵/₄). There are no displays (0 on every page), no figures, no tables, no numbered items, and no terms defined (I read the text once for definitions; there are none).
- 5 footnotes (PDF 562, 563 ×2, 570, 574). All are marked `*)`/`**)` in print and numbered by PreTeXt here.
- The gravestone inscription (PDF 574) is set as a `blockquote` with four `p`s, one per printed centred line. Print sets the last line, and "Prof. zu Göttingen", in smaller type; that is not shown. The footnote mark `*)` on the last line keeps its footnote there.

## Judgments a reviewer should check

- **PDF 563, the letter of 28 December 1853.** Its quotation holds two footnotes. The schema allows no `fn` inside `q`, so this one quotation is marked with `<lq/>` … `<rq/>`. Every other quotation is `<q>`.
- **PDF 564: a quotation inside a quotation.** „um die Sache vom Halse los zu werden“ is nested `<q>` inside the letter's `<q>`. Print uses the same German double marks for both.
- **PDF 560: a paragraph break.** "Ostern 1849 kehrte Riemann …" is printed with only a slight indent. The line before it ("Mittags 1 Uhr.") is short, so I took it as a new paragraph.
- **PDF 561: no break.** "Im Herbst 1850 …" starts flush left after a quotation that fills its line, so I kept it in the same paragraph.
- **PDF 559: a range.** "1846—1847" is written with `<ndash/>`, since the dash marks a range; print uses the same long dash as elsewhere.
- **Links to Riemann's own works in this book**, each an `xref` with `text="custom"` over the printed words:
  - ch1: dissertation title (PDF 561)
  - ch12, ch13: the two footnote titles (PDF 563)
  - ch13: "über die Hypothesen der Geometrie" (PDF 565, 571)
  - ch2: "über die Verbreitung der Electricität in Nichtleitern" (PDF 565). This is probably the 1854 Naturforscher-Versammlung lecture, which is ch2. Please check.
  - ch20: "über den Rückstand in der Leidener Flasche" (PDF 566). This is probably the unpublished paper on the residual charge, ch20 "Neue Theorie des Rückstandes …". Please check.
  - ch3: Nobili'sche Farbenringe (PDF 566)
  - ch4: Gauss'sche Reihe (PDF 567)
  - ch14: "Ein Beitrag zur Electrodynamik" (PDF 569)
  - ch7: Häufigkeit der Primzahlen (PDF 570)
  - ch15: letter to Weierstrass on multiply periodic functions (PDF 570)
  - ch8: Luftwellen (PDF 570)
  - ch10: Ellipsoid (PDF 571)
  - ch22: "Lösung", the Paris prize answer (PDF 571)
  - ch11: Theta-Functionen (PDF 572, 573)
  - ch17: Minimalflächen (PDF 573)
  - ch18: Mechanik des Ohres (PDF 573)

  Mentions of the Abel'sche Functionen (lectures and work in progress, PDF 567-568) are not linked, because they are not clearly the paper ch6.
- **`pubtitle`** is used for: *Théorie des Nombres* (PDF 559), *Annalen der Physik und Chemie* (PDF 565), *Poggendorff's Annalen* (PDF 566), *Life of Newton* (PDF 569). The Latin motto (PDF 571) is `foreign xml:lang="la"` inside `q`.

## What looks wrong in the original (kept as printed)

- PDF 562: "Habilitationschrift" (in Riemann's letter). Elsewhere the entry has "Habilitationsschrift". Kept, with an "As printed" comment.

## Faint marks read at their sensible reading (comments in the source)

- PDF 557: a speck above the a of "Später".
- PDF 558: a speck above the e of "des Lyceums".
- PDF 559: a speck after "körperliche".
- PDF 565: a speck above the h of "hören".
- PDF 566: a speck above "welcher", and one before "zum".
- PDF 568: "erst drei, dann vier, und die letzten". After "vier" there is only a faint low dot, read as a broken comma.
- PDF 570: a speck after "Akademie".
- PDF 572: a speck above the n of "an Stelle".

## OCR errors corrected from the image (for the record)

- bezwecki → bezweckt
- Sefter → Seffer
- au → an
- in Sommersemester → im Sommersemester
- immatrieuliren → immatriculiren
- Quiekborn → Quickborn
- Funetionen/Funcetionen → Functionen
- Prineipien → Principien
- Naturauftassung → Naturauffassung
- Blectrieität/Eleetrieität → Electricität
- tbeils → theils
- die Riemann → dass Riemann
- flören → hören
- Gedaukengang → Gedankengang
- Publieiren → Publiciren
- Manuseript → Manuscript
- abschieken → abschicken
- tlüssigen → flüssigen
- Lehranıte → Lehramte
- Feliei → Felici
- bier → hier
- the lost line ends on PDF 565 and 574

## Conventions to add

- A printed fraction in running text (⁵/₄) is written `<m>5/4</m>`.
- A quotation that contains a footnote is marked with `<lq/>` … `<rq/>` instead of `<q>`, since the schema allows no `fn` in `q`.

## Renumbered divisions

None.
