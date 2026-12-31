# Notes: ch15

## What was done
- Pass 1: read PDF 310-313 (OCR text and page images) and wrote manifest.md.
- Pass 2: transcribed the whole entry into `source/entries/ch15.ptx`. The prose comes from the OCR text, checked line by line against 278-300 dpi zooms. All mathematics comes from zooms, at 600 dpi for the doubtful subscripts on PDF 312.
- Pass 3: `./scan validate` is clean and every reference has its target. The first run warned "title containing m but no shorttitle", so I added a `shorttitle` that copies the running head the original prints ("Beweis des Satzes, dass eine einwerthige etc.").
- Display count: 13 in the scan (PDF 310: 1, 311: 3, 312: 9, 313: 0) and 13 `md` in the file.
- No figures, no cross-references to other entries, no left-out.yml (the entry fills its pages alone).

## Looks wrong in the original (kept as printed)
- PDF 312, line 12 ("Auf dieselbe Weise ..."): "von θ_1 und m_2": m_3 is required (the following display has θ_1 c_1^ν + m_3 a_3^ν). I confirmed the 2 at 600 dpi. There is an `As printed` comment.

## Judgments for the reviewer
- PDF 312: θ_1 and θ_2 (gcds) are printed as a closed, upright-looking theta, not the script ϑ the conventions give for the theta function. I wrote `\theta`.
- PDF 312: "c_1 und a_3": the subscript is an old-style 3 that looks like an 8 at this size. I read it as 3, matching the display's a_3^ν and the other old-style 3s (b_3 on PDF 311).
- PDF 312: the display "a_1^ν = ..., a_2^ν = ..." ends with a raised dot. I read it as the closing full stop, with a comment.
- PDF 310: in the display x_ν = Σ a_μ^ν ξ_μ für ν = 1, 2, ..., n, the words "für ν = 1, ..." are part of the display (`\text{für }`, separated by `\quad`).
- PDF 310: "das bei diesen 2n Modulsystemen periodisch sich wiederholende Grössengebiet" is a name the author gives ("nennen"), so it is a `<term>` inside `<q>`.
- PDF 310: the opening "..." of the extract is `<ellipsis/>`.
- The two source lines under the title are paragraphs, as in ch11. "Riemann's" and "Weierstrass" are spaced names, which the conventions make plain text.
- PDF 311: "Man kann zunächst leicht beweisen, dass ..." states a lemma in running prose, with no heading or separate setting. I left it as prose, not a `lemma` block.
- Specks treated as noise (each with a comment): after "ich" at a line end (PDF 310), over the u of "Modulsystemen" (PDF 310), and over the o of "wiederholende" (PDF 310; the OCR reads "wiederhölende").
- The ξ of the coordinates matches the zigzag ξ described in the conventions.

## Conventions to add
- Upright θ (closed oval with a bar), used for the gcds θ_1, θ_2 on PDF 312: `\theta`, distinct from the theta function's `\vartheta`.

## Renumbered divisions
None.
