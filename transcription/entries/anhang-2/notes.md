# Notes: anhang-2, II. Erkenntnisstheoretisches (PDF 537–541, pp. 521–525)

## What was done

- Pass 1: read all five page images beside `./scan pagetext 537 541`; manifest written.
- Pass 2: prose from the OCR, checked line by line against the page images and zooms of
  every paragraph with spaced type, quotation marks or doubtful words. OCR errors corrected
  from the image: "Begriffissystem" → Begriffssystem (537), "griftssysteme" → Begriffssysteme
  (537), "effeetus" → effectus (540), "Subjeets" → Subjects, "Kegel" → Regel, "von den
  ungereimten" → von dem ungereimten, "nondun" → nondum, "fingoe" → fingo, "dedueitur" →
  deducitur, "elanga" → élança, "conjeetures" → conjectures, "Mee. ceel." → Méc. cél. (all 541).
  Words hyphenated at line ends were joined (none of them is hyphenated mid-line anywhere).
- Pass 3: `./scan validate`: clean, every reference has a target.

The entry begins at the heading "II. Erkenntnisstheoretisches." at the top of PDF 537 and
ends with the rule after "behalten." on PDF 541; the whole of both pages belongs to it, so
nothing was left out and there is no `left-out.yml`.

## Displays

None on any page (0 in the file). Mathematics: only `<m>a</m>`, `<m>b</m>`, `<m>c</m>` in
the footnote (PDF 540).

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 540, thesis III: "andere Betrebungen widerstreiten": "Bestrebungen" is meant.
- PDF 541, Arago quotation: "dans la region": French "région", accent missing.

## Faint or stray marks (kept at the sensible reading, with a comment)

- PDF 538: a speck before "eines" ("Uebergang ·eines"), left out.
- PDF 538: "kann...." is printed as a full stop followed by three dots; kept as four periods.
- PDF 541: the comma after "könnte" is partly broken; kept.
- PDF 541: a stray dot to the right of "Arago, Oeuvres complètes T. 3. 505:", left out.

## Judgments for the reviewer

1. **Structure (PDF 537–541).** The fragments are separated only by short centred rules,
   which are XML comments (as the conventions say for rows of asterisks). The bold heading
   on PDF 537 is the title of a `paragraphs` block that I end at the first rule (after
   "kann....", PDF 538). It is possible the editors meant it to head everything up to the
   next rule, or the whole entry. The centred heading "Causalität." (PDF 540) is a second
   titled `paragraphs` block, covering theses I–IV and their footnote.
2. **Numbered questions and theses.** "I. Wann ist ...", "II. Woraus ..." (PDF 539) and
   "I."–"IV." under Causalität (PDF 540) are kept as plain text at the start of each
   paragraph, not as a list or as blocks.
3. **Footnote of three paragraphs (PDF 540).** The `*)` note runs over three paragraphs in
   the print ("Diese Sätze gelten ...", "Wenn zwei Dinge a und b ...", "Es ist unnöthig
   ..."). `fn` cannot hold a `p`, so they are run together into one note, with a comment.
4. **Small-type paragraph (PDF 540).** "Man pflegt im Deutschen sowohl actio ..." stands
   below the footnote, after a centred rule, in small type. I take it as a fragment of its
   own (not part of the footnote), placed in reading order after the Causalität block,
   with a comment noting the small type.
5. **Terms.** Marked as `term`, from the sentences (none is set off typographically except
   the first): "Naturwissenschaft ist der Versuch ..." (537, spaced); "der Grad der
   Möglichkeit (der „Wahrscheinlichkeit“)" (537); "bildet die „Erklärung“ der unerwarteten
   Wahrnehmung" (537); "Man pflegt jetzt unter Hypothese ... zu verstehen" (541). The second
   and third are borderline.
6. **Spaced type.** Names (Herbart, Kant, Leibnitz, Spinoza, Newton, Arago, Laplace,
   Napoleon) are plain; common words are `em`: Begriffe (537), auch die, weil nur dadurch
   ... werden kann, alle (538), Sinnendingen, gegeben, Qualität, quantitative (539), sich
   selbst ×2, Streben (540), Erfahrung, jede beliebige andere (541). "genaue" before
   "Begriffe" (537, line end) looks unspaced on a zoom, so it is plain.
7. **Foreign text.** The Newton quotation is `foreign xml:lang="la"`, the Arago and Laplace
   quotations `xml:lang="fr"`, and the two Latin principles in quotation marks (540) `la`.
   The single Latin words actio, effectus, agere, actio mutua are plain, as printed (roman).

## Renumbered divisions

None.

## Conventions to add

- **Small type**: a paragraph printed in small type outside a footnote (here PDF 540) is
  an ordinary `p` with a comment saying it is set small. The conventions do not yet say how
  small type is marked.
- **Rules between fragments**: short centred rules separating the fragments of the
  Nachlass are XML comments only, like rows of asterisks.
