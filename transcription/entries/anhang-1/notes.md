# Notes: anhang-1, "I. Zur Psychologie und Metaphysik" (PDF 525–536, pp. 509–520)

## What was done

- Read every page image (PDF 525–536) beside `./scan pagetext` (and the library text for PDF 525);
  zoomed where the punctuation or a word was in doubt (PDF 525 motto, 526, 527, 530).
- Wrote `source/entries/anhang-1.ptx`: the motto, the prose fragments, the lists, the Antinomien
  table, and the closing part "Allgemeines Verhältniss …", with a page comment at each printed page.
- `./scan validate`: clean, every reference has its target.
- Nothing was left out of PDF 525–536, so there is no `left-out.yml`. The page ends after the last
  paragraph on PDF 536; anhang-2 begins on PDF 537.
- There is no mathematics in this entry: no displays, no macros, no figures.

## Judgments for the reviewer

1. **Motto (PDF 525).** The Lucretius lines stand above the heading "I.", on a page that comes after
   the editors' introduction. They belong to neither neighbour, so they are transcribed here.
   The schema does not allow `epigraph` directly in a `chapter`, so they are a `poem` with
   `author` "Lucretius". It may be the motto of the whole "Fragmente philosophischen Inhalts";
   if the book prefers it in `anhang-einleitung`, move it there.
2. **Separating rules.** Short centred rules between fragments (PDF 526, 527, 530, 533, 534; one after
   the text on 536) are XML comments only, by analogy with the book's rule for rows of asterisks.
3. **Lists.** Numbered paragraphs ("1.", "2.", …; "a)", …) are `ol` with `marker="1."` / `marker="a)"`.
   On PDF 527 "stützt sich / 1. auf den engen Zusammenhang …" has only item 1; it is a one-item `ol`.
   Inline "wenn 1) … und 2) …" (PDF 532) stays in the text.
4. **References to list items.** "ad. 1." (PDF 529), "unter 4. und 5." (529), "unter 2. und 3."
   (530) refer to the list of the "allgemeinen Erfahrungen" (PDF 528–529). They are `xref`s with
   custom text to `anhang-1-erf-1` … `-5`.
5. **Antinomien (PDF 534–535)** are a `tabular` with two 50% columns. Each pair of paragraphs
   printed side by side is one row; the Roman numerals I.–IV. are rows spanning both columns.
   The heading "Thesis." / "Antithesis." printed again under "IV." on PDF 535 is repeated as an
   ordinary row. The last left-column paragraph ("Freiheit ist sehr wohl vereinbar …") has an empty
   right cell. The spaced "Thesis"/"Antithesis" are `em` (book convention for spaced common words).
6. **Terms** (decided by sentence): "Geistesmasse" (525, spaced, in quotes: "ich nenne es daher"),
   "Reproduction" (526, "welche darin besteht"), "Erdseele" (527, appositive naming), "porös" (529,
   "d. h."), "organischen" and "organisirenden" (529, "die sogenannten"), "Beseeltheit" (531, explained
   in the parenthesis), "Freiheit" (534, "d. h. nicht das Vermögen …"), "Grenzmethode" (535, "Die
   Methode besteht darin"). Not marked: "die Seelen der organischen Wesen, d. h. …" (527), which
   explains rather than defines. The reviewer may want fewer or more.
7. **Spaced type.** Herbart (525), Fechner (531, 533, footnote 530), Newton (535): names, plain.
   Spaced common words as `em`: "nicht ausreichend", "Neben" (527), "Zweckmässigkeit" (533).
8. **Book titles.** "Zend-Avesta" (530 text and footnote, 531) and "Nanna" (531) are `pubtitle`.
9. **Hyphens at line ends.**
   - PDF 531 "Fechner-" / "schen": joined as "Fechner'schen", the spelling printed six lines above (with a comment).
   - PDF 533 "Natur-" / "Erklärung": the hyphen is kept because of the capital E (with a comment).
   - PDF 531 "Zend-" / "Avesta": the hyphen is kept, since the word is hyphenated mid-line too.
   - PDF 531 "Natur-" / "erklärung": joined as "Naturerklärung", as printed mid-line on the same page.
10. **Dots.** "überflüssig . . . ." (527) and "sucht. . . ." (530) are written as "...." (four
    full stops), as the zooms show.
11. **Apostrophes.** "Fechner's", "Fechner'schen" use the keyboard apostrophe (validation's rule).

## Faint or broken marks (kept at their sensible reading)

- PDF 526: "schwächer,." — a low dot after the comma, a speck; written "schwächer," (comment).
- PDF 526: "übrigen. ," — a speck after the full stop; ignored.
- PDF 525: "die·Erscheinungswelt" — a speck between the words; ignored.
- PDF 528: "‚keine" and PDF 530 "‚unter", PDF 531 "‚derselben" — specks before the word; ignored.
- PDF 527: "Seelenleben·" — the full stop printed raised; written "." (comment).

## What looks wrong in the original (kept as printed)

- PDF 527: "Eine unmittelbare Consequenz dieser Erklärungsprincipien ist es dass …": no comma
  before "dass" (comment `As printed`).
- PDF 525: the motto has "disperta" and "contemta". Most editions of Lucretius (I, 52 f.) have
  "disposta" and "contempta". Kept, not commented, since it may be the edition the editors quoted.
- PDF 530: "noch mehr aber wenn man …": no comma before "wenn"; kept, no comment (common in the period).

## Renumbered divisions

None. The two headed parts are unnumbered `paragraphs`.

## Conventions to add

- **Short centred rules** between fragments (Anhang, PDF 526 ff.): an XML comment only, as for rows of
  asterisks.
- **Mottoes above a chapter heading**: `epigraph` is not allowed in a `chapter` by the schema in use;
  a verse motto is a `poem` with `author`.
- **Two-column Thesis/Antithesis layouts**: a `tabular` with one row per side-by-side pair of paragraphs.
