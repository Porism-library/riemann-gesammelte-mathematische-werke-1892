# Manifest: ch28, XXVIII. Fragmente über die Grenzfälle der elliptischen Modulfunctionen

Printed pages 455-478, PDF 471-494. Entry before: ch27 (ends PDF 470); entry after: ch29 (begins PDF 495).
Nothing on the first or last page belongs to another entry (heading at the top of PDF 471; the entry ends with a short rule on PDF 494), so there is no left-out.yml.

## 1. Front matter

- Heading: "XXVIII." and the title "Fragmente über die Grenzfälle der elliptischen Modulfunctionen." (PDF 471). No byline for Riemann's part; the survey lists no authors.
- Dedekind's part has its own heading and byline: "Erläuterungen zu den Fragmenten XXVIII." / "Von R. Dedekind." (PDF 482), written as a section with `<author>R. Dedekind</author>`.
- Languages: Riemann's fragments in Latin (PDF 471-477, with German case labels "ungerade" and "absolut kleinster Rest" in fragment II, PDF 477-481); Dedekind in German (PDF 482-494).

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| I. Additamentum ad §um 40. | 471-477 | section, title "Additamentum ad §um 40" | ch28-sec-1 |
| II. (no title) | 477-481 | section, empty title | ch28-sec-2 |
| Erläuterungen zu den Fragmenten XXVIII. Von R. Dedekind. | 482-494 | section with author | ch28-erlaeuterungen |

Within II, the cases "1)", "2)", "3)" and the groups for log k, log k', log 2K/π are separated by horizontal rules; kept as paragraphs, with a comment at each rule.

## 3. Numbered items

- Riemann's displays (48)-(68), continuing Jacobi's Fundamenta nova numbering: hand-tagged `\tag{48}` ... `\tag{68}`, ids `ch28-eq-48` ... `ch28-eq-68` (PDF 471-476).
- Lemma ("theorema sequens generale", announced "tanquam lemma", PDF 472-473): `lemma`, `ch28-lemma-1`; unnumbered in print.
- Its consequence "Hinc facile deducitur. Si functio f(q) ..." (PDF 473): `corollary`, `ch28-corollary-1`; unnumbered in print.
- The proof of the lemma ("Convergentia summae ...", PDF 476-477) is set after other text, with no "Proof" heading: plain paragraphs.
- Dedekind's displays (1)-(46), restarting at 1: hand-tagged, ids `ch28-erl-eq-1` ... `ch28-erl-eq-46` (PDF 482-494). Multi-line displays with one label ((5), (35), (37), (40), (42), (44), (46)) are one `mrow` with `aligned` and one `\tag`.
- One footnote: `ch28-fn-1` (Dirichlet, PDF 490).
- Paragraph `ch28-p-bracket` (PDF 473, printed p. 457), target of Dedekind's "S. ... 457".

## 4. Numbering

Book mode; all labels by hand (`\tag`), since neither run starts at 1 in the chapter's own sequence (Riemann 48-68) or the run restarts within the chapter (Dedekind 1-46).

## 5. Macros and notation

- New macro `\dpar{...}` for Dedekind's double parentheses ((z)) (PDF 490-493).
- tg is `\operatorname{tg}`; mod. is `\text{mod.}`.
- Riemann's bracket function (x) (defined PDF 473) and plain parentheses look the same in print; both `\left( \right)`.
- Sums with limits printed below as a pair ("1, n−1") and the summation letter above: `\sum_{1,n-1}^{s}`.
- θ (upright form, a root of unity, PDF 489-490) is `\theta`, distinct from ϑ (`\vartheta`, the theta function, PDF 482-484).
- ∂ used as an integer (PDF 488) is `\partial`.

## 6. Bibliography

None; works cited inline in `pubtitle`: Jacobi, Fundamenta nova (PDF 471, 483, 489); Liouville's Journal (PDF 484); Dirichlet, Vorlesungen über Zahlentheorie (PDF 490); Disqu. Arithm. (PDF 492).

## 7. Figures and tables

None.

## 8. Render risks

`\left( \mkern \right)` in `\dpar`; `aligned` inside `md` with `\tag`; `\left.\begin{aligned}...\end{aligned}\right.` in fragment II (PDF 479, 481).

## 9. Unreadable

Nothing unreadable. Faint marks are listed in notes.md.

## 10. Looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a historical text).
