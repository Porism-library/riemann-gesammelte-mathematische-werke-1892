# Notes: vorrede-2 (Vorrede zur zweiten Auflage, pp. VI–VII, PDF 12–13)

## What was done
- Pass 1: read both page images beside `./scan pagetext 12 13`; manifest written.
- Pass 2: the whole preface transcribed in `source/entries/vorrede-2.ptx`, from its heading
  (top of PDF 12) to the signature "H. Weber." (PDF 13). Nothing else is printed on these
  pages apart from the running head and page number on PDF 13 (left out), so no `left-out.yml`.
  Page comments: page VI (PDF 12), page VII (PDF 13, placed mid-sentence before "von Dedekind").
  End-of-line hyphens joined (Entwicklungsgang, Wissenschaft, Differentialgleichungen,
  Mannigfaltigkeiten, wissenschaftlichen, Zustimmung, mehrfach, Anmerkungen, Anwendung,
  verfolgen, vollständig); "nicht-euklidische" is hyphenated mid-line and kept.
- Pass 3: `./scan validate` clean, every reference has its target.

## OCR corrections checked on zooms
- PDF 12: the OCR dropped φ in "Functionen φ der Theorie der Abel'schen Functionen"; the page
  prints a curly φ, written `\varphi` (conventions).
- PDF 12: "konnte" is followed by a period on the page (OCR lost it); "XXXIT" is "XXXI".
- PDF 13: "ete." is "etc."; quotes are German „…“, written `<q>`.

## Judgments for the reviewer
- PDF 12, last line of the third paragraph: a raised dot between "Bedeutung" and
  "hingewiesen" (OCR: "Bedeutung - hingewiesen"). Read as a stray inked space, not a hyphen
  or a word; transcribed as a word space with a comment.
- PDF 12: a small speck above the space after "auf" ("auf seine"); ignored, with a comment.
- References: "Fragment XXV" → ch25; "Nr. XXX (jetzt XXXI)" → link on XXXI to ch31;
  "Dem XXV. (jetzt XXVI.) Fragment" → link on XXVI. to ch26 (the old numbers XXX and XXV
  are the first edition's and left unlinked); "Fragment über die Grenzfälle der elliptischen
  Modulfunctionen" → ch28 (the printed words as custom link text); "Nr. XXII" → ch22.
  "Commentatio mathematica etc." is the title of ch22, kept in `<q>` as printed, not a
  `pubtitle` (it is not a cited book or journal).
- Place/date and signature are two plain paragraphs (PreTeXt's preface has no closing
  element); a comment records that the signature is set flush right in bold and "Marburg"
  spaced.

## Unreadable
Nothing.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Signature of a preface ("Place, date." / "Name."): two plain `p` elements with an
  `Original` comment on the layout (proposed, used here).
