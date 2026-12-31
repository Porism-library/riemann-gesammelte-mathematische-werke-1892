# Notes: ch1, I. Grundlagen für eine allgemeine Theorie der Functionen einer veränderlichen complexen Grösse

Printed pages 3-48, PDF 19-64. Output: `source/entries/ch1.ptx`; one figure `assets/ch1-figure-1.{pdf,svg}`.
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the OCR text (Tesseract, with the library text as a check on PDF 20-22) of all
  46 pages, viewed every page image, wrote `manifest.md`.
- Pass 2: transcribed page by page. Prose came from the OCR, checked against the page image.
  Every display and every dense inline formula came from 250-300 dpi zooms, and doubtful glyphs
  (relation signs, primes, v/ν) from 600-dpi zooms.
- Structure: a chapter with an `introduction` (the source note
  "(Inauguraldissertation, ...)") and sections `ch1-art-1` ... `ch1-art-22`, each with an empty
  title, so PreTeXt prints 1.1 ... 1.22 where the page prints 1. ... 22. (each section has an
  `Original` comment). Then a section `ch1-inhalt` (the dissertation's own Inhalt, PDF 60-61) and a
  section `ch1-anmerkungen` (the editors' notes (1)-(7), PDF 62-64), each note a `paragraphs`
  titled "(n)" (`ch1-anm-1` ... `ch1-anm-7`).
- The marks (1)-(7) in the text are `xref`s to those notes, with custom text "(n)". Each note's
  "(zu Seite N.)" is an `xref` to the article on that page, with custom text "Seite N".
- The Inhalt is an `ol` (marker "1."). Each item's page number from the "Seite" column is an `xref`
  to its article, with the printed page number as its text. The leader dots are left out. The
  column head "Seite" is a one-word paragraph above the list.
- Page comments `<!-- page N (PDF M) -->` are placed at every page break, pages 3-48.
- Displays counted page by page against the scan: they agree (69 in the articles, 2 in the
  Inhalt, 5 in the Anmerkungen).

## Judgments a reviewer should check

- **Theorem-like blocks** (all `theorem` unless stated otherwise):
  - Headed "Lehrsatz I./II." (PDF 25, 26) and the numbered statements I.-V. (Art. 9, PDF 31-34),
    I.-III. (Art. 11, PDF 37-38) and I.-III. (Art. 15, PDF 44-45): these have the bare numeral
    as `title`, per the standing rule.
  - Headed "Lehrsatz." with no numeral (Art. 10, 12, 16, 18): no title.
  - Unheaded statements marked up as theorems:
    - the opening of Art. 7 (PDF 28; cited later as "Satz im Art. 7");
    - the closing statement of Art. 13 (PDF 41; cited in Art. 19 as "Lehrsatz im Art. 13");
    - the "Satz" of Art. 14 (PDF 43);
    - the statement inside Art. 15 I with its printed "Beweis:" (PDF 44). That one is a
      `theorem` with a `proof`, so PreTeXt prints "Beweis." for the page's "Beweis:".
    - the Lehrsatz of Art. 21 (PDF 56), announced as "in folgendem Lehrsatz".
  - "das Corollar" (PDF 28): a `corollary`.
  - The definition at the end of Art. 1 (PDF 21): a `definition`.
  - "Anm." at the end of Art. 13 (PDF 41, small type): a `remark` titled "Anm".
- **Statement V of Art. 9** (PDF 34) begins in the middle of a sentence, after a semicolon
  ("... zu beiden Seiten gleich; V. das Integral ..."). The `theorem` starts at "das Integral"
  (lowercase), and the paragraph before it ends with the semicolon.
- **Rows of asterisks** (`* * *`, two above and one below) after Art. 4 (PDF 23) and after Art. 15
  (PDF 45) divide the work into three parts. PreTeXt has no element for them, so each is kept as an
  XML comment only. A reviewer may prefer some visible mark.
- **Note mark on a heading**: the heading "16. (5)" (PDF 46) carries the mark of Anmerkung (5).
  It is moved to the start of the Lehrsatz statement, since a title holds no reference.
- **Footnote on the heading "Inhalt.*)"** (PDF 60): hung on the first word of item 1.
- **Lists**: the three unmarked hanging clauses on PDF 27 ("durch jeden Querschnitt ...") and on
  PDF 38 ("u kann nicht ...") are `ul marker=""`. Art. 12's conditions 1) and 2) are displays
  (PDF 39), labelled with `\tag*{1)}` and `\tag*{2)}`. Its conditions 3)-5) (PDF 40) are paragraphs
  starting "3)" ..., since an `ol` cannot start at 3.
- **Terms** marked where the text defines or names:
  - Function, stetig, continuirlich, functiones continuae, Abbildung (PDF 19-21);
  - Function again, in the definition (PDF 21);
  - Windungspunkt (PDF 24);
  - zusammenhängend, Einem Stücke angehörig, getrennt, Querschnitte, einfach / mehrfach
    zusammenhängende (PDF 25);
  - Ordnung des Zusammenhangs, nfach zusammenhängende Fläche (PDF 27);
  - Eine willkürliche Constante enthaltend (PDF 41);
  - Elementaroperationen, einfacher (footnote, PDF 53-54); Grössenoperationen (footnote, PDF 55);
  - Dirichlet'sches Princip (PDF 63).

  "Abbildung" and "einfacher" are the least certain.
- **Spaced type** (Sperrsatz):
  - stressed words are `em`: bestimmten (PDF 24), entstandene (PDF 26), den (PDF 30),
    nur (PDF 38), bestimmte and Theils (PDF 51), Ausdruck and jeden (PDF 54), allgemeinen (PDF 55),
    ausserhalb (PDF 64);
  - spaced personal names (Gauss on PDF 22, 59, 63) are plain text;
  - the spaced block heads "Lehrsatz", "Anm." are absorbed into the blocks.
- **Cited works**:
  - Gauss's prize essay (PDF 22) is plain text after its opening „, since that quotation mark is
    never closed. The inner quotation, „Astronomische Abhandlungen ... 1825.", is a `q` holding
    `<pubtitle>Astronomische Abhandlungen</pubtitle>`.
  - Titles of single papers in the Anmerkungen ("Allgemeine Lehrsätze ...", "zur
    Functionentheorie") are `articletitle`; books and journals are `pubtitle`.
  - "Theorie der Abel'schen Functionen, Abh. VI dieser Ausgabe" (PDF 63): "Abh. VI" is an `xref`
    to `ch6`, followed by `Nr. 3<!-- XREF: ch6, Nr. 3 -->` and `Nr. 4, Art. 1<!-- XREF: ch6, Nr. 4, Art. 1 -->`.
- **Greek letters, written as printed**:
  - ϱ is `\varrho`, ϰ is `\varkappa`, φ is `\varphi`, ε is `\varepsilon` (per conventions);
  - the plane of Art. 14 (PDF 42-43) is an italic capital Lambda, `\Lambda`, and its points are
    italic Theta, `\Theta`.
  - In Art. 6 (PDF 26), ν_1, ν_2, ν_3 are read as ν (rounded bottom). In Art. 18 (PDF 50-51),
    μ + νi and "Function ν" are Greek, while "v = β + ν" has a Latin v; this was checked on zooms.
- **Lower primes**: O_, X_, ds_, ξ_ with one to three subscript commas (PDF 29) are written
  `O_{\prime}`, `O_{\prime\prime}`, ... .
- Four-dot leaders "...." inside formulas are `\ldots`, and "····" is `\cdots`.
- The comma after "dT" in the display for N (PDF 49) has a speck beside it, so it looks like ";";
  it is read as a comma.

## Faint or broken marks (kept at the sensible reading)

- PDF 42, "0 < φ ≦ π": a faint speck above the first "<", which is not a bar. Read as "<".
- PDF 45, "T stetig ist, nur" and "werden; folglich": specks, no meaning.

## Questions for a person (reading changes the mathematics)

- **PDF 47, "M' < M und M ≦ M'"**: the first sign looks like a plain "<", with only a faint
  smudge above it. The argument needs M' ≦ M (from it, M = M' follows). It is transcribed as
  `\lt`, with an "As printed" comment. Is it a worn double-barred sign?

## What looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 24: "auf der Rechten mit a_1, a'_2, ... a'_n". The first has no prime at 600 dpi; a'_1 is meant.
- PDF 42: "denke man sich um den Punkt O": O without a prime (zoomed); the branch point O' seems meant.
- PDF 51: "Halten wir uns zunächt": "zunächst" is meant.
- PDF 60 (Inhalt, item 7): "in allen Punkten von T'": a mark like a prime after T. The surface T
  seems meant; it may be a speck.
- PDF 22 (footnote): the opening quotation mark before "Allgemeine Auflösung" is never closed.
- Not marked as misprints, but worth a look:
  - PDF 57, "die bestimmten Bedeutungen von z, Q für die Punkte O_0, O'": Q is printed where w or
    t might be expected.
  - PDF 62, note (3): "(cb)" and then "(bc)" for the same stretch.

## Conventions to add

- **Old ≤ signs with the bars above**: a "<" with one bar above (PDF 27) or two bars above
  (PDF 42, 47, 48) means "not greater than". Written `\leqq`, like the double-barred sign with
  the bars below that the conventions file already names.
- **A ">" with a single bar below** (PDF 48, "π_1 > p_1 ≥ 0"): written `\geq`.
- **Variant Greek letters as printed**: ϱ `\varrho`, ϰ `\varkappa`, φ `\varphi`.
- **Spaced personal names** (Gauss, Riemann ...): plain text. Spaced common words for stress:
  `em`.
- **Lower primes** (X with subscript commas): `X_{\prime}`, `X_{\prime\prime}`.
- **Editors' Anmerkungen**: each note is a `paragraphs` titled "(n)", with id `chN-anm-n`. The text
  mark is `<xref ref="chN-anm-n" text="custom">(n)</xref>`, and "(zu Seite N.)" is an `xref` to the
  article on that page.
- **Asterisk rows between groups of articles**: an XML comment only, until the book chooses a mark.

## Renumbered divisions

- The articles "1." ... "22." are sections `ch1-art-1` ... `ch1-art-22`, which PreTeXt numbers
  1.1 ... 1.22 (chapter prefix).
- Every in-entry citation "Art. n" is an `xref` with custom text "Art. n". "Art. 9, III" and the
  like point to the theorem's id, e.g. `ch1-art9-satz-3`.
- Another entry that cites "Grundlagen, Art. n" should point to `ch1-art-n`.

## Figures

- PDF 62 (Anmerkung 3): cropped with `./scan crop 62 62 320 142 107 1`, giving
  `assets/ch1-figure-1`. It is a `figure` with an empty caption (the original prints none), at
  37% width, with a written `description`.
- I did not render the crop to check its edges; the box was read off a 300-dpi zoom with about
  2 pt of margin.

## Left out

Nothing besides running heads, page numbers and the signature lines "Riemann's gesammelte
mathematische Werke. 2 / 3" and "1*", "2*", "3*" (PDF 19, 33, 35, 49, 51). No `left-out.yml` is
needed: PDF 19 begins with the entry's heading and PDF 64 ends with it.
