# Emmy Noether — mathematical works in translation

Editions of Emmy Noether's collected mathematical works: the German source text, thirteen AI-translated collections in eleven languages (Chinese and Interslavic each in two scripts), and partial translations in three more languages. Each collection includes papers 1-43; the lectures "Algebra der hyperkomplexen Größen" (winter semester 1929/30) written up by M. Deuring; H. Kapferer's paper with its supplement written jointly with E. Noether; bibliography and the lists of short communications, book reviews and books produced with Emmy Noether's participation.

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Noether_Papers_original_and_English.epub) (EPUB, 1.6 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Noether_Papers_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

Every collection is published as two text layers, each as a PDF, a single editable LaTeX file and a source archive:

- **Base text** keeps the readings of the original printings; editorial notes discuss the readings in question.
- **Text with emendations** applies the editorial corrections; each correction is explained in an editorial note.

[Read the editions online](https://kokunoyumeto.github.io/emmy-noether/) · [Visual edition chooser](index.html) · [Drafts and excerpts](#working-texts-by-language) · [Machine-readable catalogue](catalogue/editions.json)

## How this was made: AI's failure modes, and what we do about them

Everything here was produced by AI: the German text was transcribed by AI from Noether's printed pages, the
translations are AI translations, and the corrections, checks and typesetting were done by AI. AI translation of
mathematics fails in known ways, and a reader is right to expect them. The editions went through several rounds, each
built against some of these failures; the figures below are the measured ones from our working records.

**Reading the formulas and the translations**

A change of letter can change the assertion. A subscript can switch from *n* to *r*, a Fraktur letter can become an ordinary italic, and a missing quantifier can make a theorem appear weaker. Comparisons with the German printing also reveal missing sentences, footnotes and displays.

In the French and Spanish versions of Paper 30, check the letters naming the quantities and the subscripts against the German. In the Chinese version of Paper 24, check the exponents and the distinction between a positive and a nonnegative integer. The [differences by language](#known-differences-between-editions) identify further passages, including earlier translations made through English.

The base text preserves the readings of the printing. The edition with emendations gives editorial readings and explains them in notes. Formula comparisons, structural tests and checks of display widths cannot establish the accuracy of a whole translation.

**The rounds, with the models and their settings**
1. **First pass (July and August 2026; first releases 13-22 August).** The German text was transcribed by AI from the printed originals (German
   editions NOETH-DE-ED-0001 to ED-0040) and translated into each language with the Codex workflow, while we were still
   learning it: mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra). The Chinese compilation
   and script-conversion program: OpenAI Codex GPT-5.6 Sol at reasoning effort ultra (12 August 2026).
2. **Corrections and typesetting, 23-24 October 2026:** OpenAI Codex GPT-6 Astra at reasoning effort ultra.
3. **The German against the printed pages, 26 October 2026.** The German text was sent page by page, with the page
   images, to Claude Opus 5.5 at effort max (Anthropic Message Batches API): 785 page requests in 5 batches, one of them a rerun of Papers 2-19. Of its
   2,615 findings, 1,432 were accepted, 566 accepted with a different reading, 234 recorded as misprints of the print
   (kept in the base text, corrected in the text with emendations) and 383 rejected; every printed page was then
   compared by Claude Opus 5.5 at effort max, which added 651 corrections of its own. The result is the German release
   noether-de-2026-10-26 in two layers.
4. **Corrections to the translations available on 26-27 October 2026 (rounds r3 to r7):** Claude Opus 5.5 at effort
   max, with one Claude Opus 5.5 agent at effort max per edition family for the hand rounds. Formulas were synchronized
   automatically where the comparison could pair them, then by hand: the r6 hand round edited 458 entries (about 1,500
   lines with the twin editions), found 141 already right and deferred the rest; the r7 round changed 2,570 lines
   (layouts of displays and tables, renamed letters, leftovers) and deferred 18 entries. The release filter kept 64,840
   changed lines and held 1,515 whose automated edits it could not verify. Releases noether-<lang>-2026-10-27 to
   -2026-10-27-r4.
5. **The PDF rule, 15 November 2026 (r8):** Claude Opus 5.5 at effort high. Displays more than 2pt too wide set one
   size smaller, paragraphs that ran over set with wider spacing, no word or formula changed. Before: Korean 13 lines
   over 2pt (up to 52.8pt), Russian, Ukrainian and Interslavic 1-2 (32.5pt), Chinese 1 (6.9pt); after: 0, and no page
   with ink more than 10pt past the text block. Releases noether-<lang>-2026-11-15.
6. **The deferred entries, 15 November 2026 (r9):** the 18 entries deferred in r7 and the places noted then as possibly
   not what the German says, each compared with the German. Passages translated anew by Claude Opus 5.5 at effort max
   (lemmas restored to their full generality, the P30 and P41 arguments, the P24 Satz IV passage in seven editions,
   missing sentences and displays); letters and fonts set as printed; the Paper 2 star restored in five editions.
   Applied through the same release filter by Claude Opus 5.5 at effort high: 1,978 lines changed in the released text
   (both layers, all editions), none reverted; of the 2,333 formulas in the edits, 2,118 (91 %) are character for
   character those of the German lines named. The filter now holds 1,418 lines (r7: 1,515). Releases
   noether-<lang>-2026-11-15-r2, built again under the PDF rule.

**What is still open**
- New translations from the German of Papers 23-43 where an edition still rests on the earlier English translation
  (Spanish, Russian, Ukrainian, Interslavic, Chinese; parts of French and Japanese).
  Papers 23-31, 33, 35 and 36 are corrected against the German in the [selected papers of 22 December 2026](#selected-papers-19071930)
  (all of these languages but Interslavic); the collected editions do not have these corrections yet.
- The 1,418 lines the release filter holds, Paper 2 footnote marks in some editions, and in the Korean edition the
  displays (2.)-(4.) of the Paper 2 footnote, which the release check cannot yet place.
- The partial translations (Arabic, Persian, Indonesian, Turkish) have not been through these rounds.
- No translation has been reviewed by a person. Corrections are welcome as GitHub issues.

## Selected papers 1907–1930

**New on 23 December 2026: the English, unstiffened and revoiced.** The first English version of these papers was accurate, but often stiff, and it did not always sound like Emmy Noether. The running text and the notes were therefore translated again from the German, so that her voice comes through. The two versions say the same thing; the differences are not corrections of errors.

- **German and English in one linked PDF:** [636 pp.](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-selected-papers-1907-1930-german-english.pdf) · [LaTeX sources (ZIP)](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-selected-papers-1907-1930-german-english-latex.zip)
- **Before and after:** [passages side by side](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-before-and-after.pdf), her German, the first English and the English now (7 pp.)
- [Release of 23 December 2026 with checksums](https://github.com/KokunoYumeto/emmy-noether/releases/tag/noether-selected-2026-12-24)

The German has its stressed words back in 196 places where the print sets them in italics or with wider spacing, and 237 misprints of the print are marked and listed. The LaTeX archive tells how the edition was made: the models with their settings and costs, the instructions as they were sent, what we tried, and a guide for doing the same with another book or another language.

### In all languages, 22 December 2026

Thirty-three papers (1–16, 18–31, 33, 35 and 36) in the German original and in translations into English, Spanish, French, Russian, Ukrainian, Vietnamese, Chinese (simplified and traditional characters), Japanese and Korean, in one linked PDF; the same texts are also published in two volumes. Every paper is linked across the languages, and the printed page numbers in the margin lead to the same passage in the German. Each language has its own contents, a glossary with references to mathematical literature in that language, and a guide to the notation.

**The words, side by side.** The glossary of this book is not a list for it alone: [the German words of all our books side by side](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) shows where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 that table is also the common list from which our translations start: one English word for one meaning, and the authors' own words kept with a note. All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

- **All languages in one PDF:** [3,260 pp. (53 MB)](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-22/noether-selected-papers-1907-1930.pdf) · [LaTeX sources (ZIP)](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-22/noether-selected-papers-1907-1930-latex.zip)
- **Volume 1**, German, English, Spanish, French, Russian, Ukrainian, Vietnamese: [PDF, 2,210 pp.](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-22/noether-selected-papers-1907-1930-volume-1-es-fr-ru-uk-vi.pdf) · [Hexagon 2612.03292v2](https://hexagonmath.org/2612.03292v2)
- **Volume 2**, German, English, Chinese (both scripts), Japanese, Korean: [PDF, 1,678 pp.](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-22/noether-selected-papers-1907-1930-volume-2-zh-ja-ko.pdf) · [Hexagon 2612.05784](https://hexagonmath.org/2612.05784)
- [Release of 22 December 2026 with checksums](https://github.com/KokunoYumeto/emmy-noether/releases/tag/noether-selected-2026-12-22)
- **Glossaries as tables:** the terms in German, English and eight more languages with references, and German–English–Arabic–Persian: [glossary/](glossary/)

For this volume Claude Opus 5.6 at effort extra high read every one of these papers in Spanish, French, Russian, Ukrainian, Vietnamese, Chinese, Japanese and Korean whole beside the German and corrected it. For these 33 papers the volume has the newer text. The collected editions below hold Papers 1–43 and keep the text of their release dates until they take over the corrections.

## Read or download an edition

The collection readers include Papers 1–43. Some passages are abridged. See [the differences by language](#known-differences-between-editions), especially for Papers 31 and 40–43. The [Vietnamese edition](https://github.com/KokunoYumeto/emmy-noether-vi) (436 pp.) and [Indonesian edition](https://github.com/KokunoYumeto/emmy-noether-id) (466 pp.) each have two full readers with editable sources.

| Language | Base text | Text with emendations | Release |
|---|---|---|---|
| English | [PDF, 463 pp.](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/01-noether-en-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/02-noether-en-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/03-noether-en-base-sources.zip) | [PDF, 468 pp.](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/04-noether-en-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/05-noether-en-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/06-noether-en-emendations-sources.zip) | [noether-en-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-en/releases/tag/noether-en-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-en) |
| Français (French) | [PDF, 496 pp.](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/01-noether-fr-texte-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/02-noether-fr-texte-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/03-noether-fr-texte-base-sources.zip) | [PDF, 501 pp.](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/04-noether-fr-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/05-noether-fr-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/06-noether-fr-emendations-sources.zip) | [noether-fr-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-fr/releases/tag/noether-fr-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-fr) |
| 한국어 (Korean) | [PDF, 518 pp.](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/01-noether-ko-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/02-noether-ko-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/03-noether-ko-base-sources.zip) | [PDF, 524 pp.](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/04-noether-ko-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/05-noether-ko-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ko/releases/download/noether-ko-2026-11-15-r2/06-noether-ko-emendations-sources.zip) | [noether-ko-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-ko/releases/tag/noether-ko-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-ko) |
| 简体中文 (Chinese, Simplified) | [PDF, 426 pp.](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/01-noether-zh-Hans-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/02-noether-zh-Hans-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/03-noether-zh-Hans-base-sources.zip) | [PDF, 431 pp.](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/04-noether-zh-Hans-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/05-noether-zh-Hans-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/06-noether-zh-Hans-emendations-sources.zip) | [noether-zh-Hans-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/tag/noether-zh-Hans-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-zh-hans) |
| 繁體字形式 (Chinese, Traditional characters) | [PDF, 426 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/01-noether-zh-Hant-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/02-noether-zh-Hant-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/03-noether-zh-Hant-base-sources.zip) | [PDF, 431 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/04-noether-zh-Hant-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/05-noether-zh-Hant-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-zh-Hant-2026-11-15-r2/06-noether-zh-Hant-emendations-sources.zip) | [noether-zh-Hant-2026-11-15-r2](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/tag/noether-zh-Hant-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/modern-latex-manuscripts/tree/main/editions/noether/2026-10-24-r2/zh-Hant) |
| Español (Spanish) | [PDF, 478 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/01-noether-es-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/02-noether-es-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/03-noether-es-base-sources.zip) | [PDF, 483 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/04-noether-es-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/05-noether-es-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-es-2026-11-15-r2/06-noether-es-emendations-sources.zip) | [noether-es-2026-11-15-r2](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/tag/noether-es-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/modern-latex-manuscripts/tree/main/editions/noether/2026-10-24-r2/es) |
| Русский (Russian) | [PDF, 523 pp.](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/01-noether-ru-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/02-noether-ru-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/03-noether-ru-base-sources.zip) | [PDF, 528 pp.](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/04-noether-ru-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/05-noether-ru-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ru/releases/download/noether-ru-2026-11-15-r2/06-noether-ru-emendations-sources.zip) | [noether-ru-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-ru/releases/tag/noether-ru-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-ru) |
| Українська (Ukrainian) | [PDF, 501 pp.](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/01-noether-uk-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/02-noether-uk-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/03-noether-uk-base-sources.zip) | [PDF, 507 pp.](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/04-noether-uk-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/05-noether-uk-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-uk/releases/download/noether-uk-2026-11-15-r2/06-noether-uk-emendations-sources.zip) | [noether-uk-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-uk/releases/tag/noether-uk-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-uk) |
| Medžuslovjansky (Interslavic, Latin script) | [PDF, 481 pp.](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/01-noether-isv-Latn-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/02-noether-isv-Latn-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/03-noether-isv-Latn-base-sources.zip) | [PDF, 486 pp.](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/04-noether-isv-Latn-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/05-noether-isv-Latn-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/06-noether-isv-Latn-emendations-sources.zip) | [noether-isv-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-isv/releases/tag/noether-isv-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-isv) |
| Меджусловјанскы (Interslavic, Cyrillic script) | [PDF, 502 pp.](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/01-noether-isv-Cyrl-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/02-noether-isv-Cyrl-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/03-noether-isv-Cyrl-base-sources.zip) | [PDF, 507 pp.](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/04-noether-isv-Cyrl-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/05-noether-isv-Cyrl-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-isv/releases/download/noether-isv-2026-11-15-r2/06-noether-isv-Cyrl-emendations-sources.zip) | [noether-isv-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-isv/releases/tag/noether-isv-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-isv) |
| 日本語 (Japanese) | [PDF, 422 pp.](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/01-noether-ja-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/02-noether-ja-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/03-noether-ja-base-sources.zip) | [PDF, 427 pp.](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/04-noether-ja-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/05-noether-ja-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-ja/releases/download/noether-ja-2026-11-15-r2/06-noether-ja-emendations-sources.zip) | [noether-ja-2026-11-15-r2](https://github.com/KokunoYumeto/emmy-noether-ja/releases/tag/noether-ja-2026-11-15-r2) · [repository](https://github.com/KokunoYumeto/emmy-noether-ja) |
| Tiếng Việt (Vietnamese) | [PDF, 436 pp.](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/01-noether-vi-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/02-noether-vi-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/03-noether-vi-base-sources.zip) | [PDF, 436 pp.](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/04-noether-vi-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/05-noether-vi-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-vi/releases/download/noether-vi-2026-12-17/06-noether-vi-emendations-sources.zip) | [noether-vi-2026-12-17](https://github.com/KokunoYumeto/emmy-noether-vi/releases/tag/noether-vi-2026-12-17) · [repository](https://github.com/KokunoYumeto/emmy-noether-vi) |
| Bahasa Indonesia (Indonesian) | [PDF, 466 pp.](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/01-noether-id-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/02-noether-id-base.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/03-noether-id-base-sources.zip) | [PDF, 466 pp.](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/04-noether-id-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/05-noether-id-emendations.tex) · [sources ZIP](https://github.com/KokunoYumeto/emmy-noether-id/releases/download/noether-id-2027-01-02/06-noether-id-emendations-sources.zip) | [noether-id-2027-01-02](https://github.com/KokunoYumeto/emmy-noether-id/releases/tag/noether-id-2027-01-02) · [repository](https://github.com/KokunoYumeto/emmy-noether-id) |

Page counts are those of the published PDFs; the SHA-256 checksums are listed in each release and in the catalogue.

The Traditional-character Chinese edition is generated from the Simplified Chinese text by the script-conversion program published with both editions ([program](https://github.com/KokunoYumeto/emmy-noether-zh-hans/releases/download/noether-zh-Hans-2026-11-15-r2/08-noether-chinese-script-code-2026-10-24-r2.zip)); it is not a separate translation and has no regional localization.

## German source text

The German text of the works, compared page by page with the printed originals (release [noether-de-2026-10-26](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/tag/noether-de-2026-10-26)): text as printed, [PDF, 458 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/01-noether-de-base.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/02-noether-de-base.tex); text with the misprints corrected, [PDF, 458 pp.](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/04-noether-de-emendations.pdf) · [LaTeX](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/05-noether-de-emendations.tex); [sources ZIP](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/03-noether-de-sources.zip) · [list of changes](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/download/noether-de-2026-10-26/08-noether-de-corrections.json). The formulas of the translations follow this text. AI-transcribed LaTeX text of the original printings (German editions NOETH-DE-ED-0001 to ED-0040); comparison with the printed pages and corrections: Claude Opus 5.5 (Anthropic, effort max), 26 October 2026. Earlier working sources are kept in [modern-latex-manuscripts/sources/noether](https://github.com/KokunoYumeto/modern-latex-manuscripts/tree/main/sources/noether).

## Partial translations

| Language | Scope | Files |
|---|---|---|
| العربية (Arabic) | Works 1-8 complete and 50 of the 197 segments of work 9; editable LaTeX sources, no PDF. | [02-noether-ar.tex](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/ar/current/02-noether-ar.tex) · [03-noether-ar-sources.zip](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/ar/current/03-noether-ar-sources.zip) · [02-noether-ar.tex (emendations)](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/ar/corrected/02-noether-ar.tex) · [03-noether-ar-sources.zip (emendations)](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/ar/corrected/03-noether-ar-sources.zip) |
| فارسی (Persian) | Works 1-8 complete and 50 of the 197 segments of work 9; editable LaTeX sources, no PDF. | [02-noether-fa.tex](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/fa/current/02-noether-fa.tex) · [03-noether-fa-sources.zip](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/fa/current/03-noether-fa-sources.zip) · [02-noether-fa.tex (emendations)](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/fa/corrected/02-noether-fa.tex) · [03-noether-fa-sources.zip (emendations)](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/fa/corrected/03-noether-fa-sources.zip) |
| Türkçe (Turkish) | Paper 36; editable LaTeX source, no PDF. | [02-noether-tr.tex](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/tr/current/02-noether-tr.tex) · [03-noether-tr-sources.zip](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/main/editions/noether/2026-10-24/tr/current/03-noether-tr-sources.zip) |

## Working texts by language

The [source archive](https://github.com/KokunoYumeto/modern-latex-manuscripts/tree/main/working-texts/noether) contains separate AI-translated drafts and excerpts. Each link below downloads editable LaTeX with a guide to the text. The nine alternative readings of the emended edition still need comparison with the German. The reader PDFs above retain their own source files.

The Indonesian and Turkish selections below supplement the independent texts of Paper 36. For Arabic and Persian, the text of Paper 9 is in the [partial translations](#partial-translations).

| Language | What the archive contains and where to compare |
|---|---|
| [English](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-en.zip) | Notes in Papers 2, 4, 5, 13 and 40. Compare the placement of notes and the numbering at the start of each paper. |
| [Spanish](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-es.zip) | Paper 31, §§4–6. The second text also has readings in Papers 2 and 30 and elsewhere. Check those passages and the note sequence against the German. |
| [French](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-fr.zip) | Formulae and notes in Papers 24, 30 and 31. The texts differ in the mathematical displays as well as in note placement. |
| [Russian](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-ru.zip) | Papers 41–43 in full-length draft form. The other text has separate formula and note readings. Compare both for Papers 2, 4–6, 9, 13, 30 and 31. |
| [Ukrainian](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-uk.zip) | Full-length drafts of Papers 41–43. Notes and formulae elsewhere, particularly in Papers 2, 4–6, 9, 13, 30 and 31, still need comparison. |
| [Japanese](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-ja.zip) | Papers 40 and 41 and passages in Papers 13, 30, 32, 35 and 42. Check the end of each paper and the correspondence of its notes. |
| [Chinese, Simplified](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-zh-Hans.zip) | Paper 31, §§4–6, and readings in Papers 4, 13, 24, 31, 35 and 40. Compare formulae in both texts. |
| [Chinese, Traditional characters](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-zh-Hant.zip) | Paper 31, §§4–6, and readings in Papers 4, 13, 24, 31, 35 and 40. The Chinese translation underlies both scripts. |
| [Interslavic, Cyrillic script](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-isv-Cyrl.zip) | An alternative Cyrillic text with different mathematical notation. The Latin-script reader remains a separate witness. Check the formulas and the extent of Papers 41–43. |
| [Arabic](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-ar.zip) | Papers 1–8 in two layers. Separate excerpts from Papers 19, 30 and 40 and the bibliography. The public partial text also has 50 of the 197 segments of Paper 9. |
| [Persian](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-fa.zip) | Papers 1–8 in two layers. Separate excerpts from Papers 19, 21, 30 and 40. The public partial text also has 50 of the 197 segments of Paper 9. |
| [Indonesian](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-id.zip) | All 257 source units, including the bibliography and 384-term source-cited glossary, in German source order. The two 466-page readers and their assembled LaTeX are available in the [Indonesian edition](https://github.com/KokunoYumeto/emmy-noether-id). |
| [Turkish](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-tr.zip) | 111 units. Papers 1–18, parts 1–8, 11 and 15 of Paper 19 and parts 1–2 of Paper 20. The first gap is P19-09. |
| [Vietnamese](https://github.com/KokunoYumeto/modern-latex-manuscripts/raw/refs/heads/main/working-texts/noether/noether-vi.zip) | All 257 source units, including the bibliography, in German source order. The two 436-page readers and their assembled LaTeX are available in the Vietnamese edition. |

## Authors and provenance

The mathematical works are by Emmy Noether and the co-authors named in them: Werner Schmeidler (Paper 17), R. Brauer (Paper 32), and R. Brauer and H. Hasse (Paper 38). B. L. van der Waerden prepared Paper 34 from Noether’s lectures of 1927/28. The 1929/30 lectures were written up by M. Deuring. Work 45 is by H. Kapferer, with a supplement written jointly with E. Noether. Original publication details, signatures and citations are given in the texts.

All translations listed here are AI-translated.

| Edition | Translation | Corrections and typesetting |
|---|---|---|
| English | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| French | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Korean | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Chinese, Simplified | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026. Compilation and script-conversion program: OpenAI Codex (GPT-5.6 Sol, reasoning effort ultra), 12 August 2026 |
| Chinese, Traditional characters | Generated from the Simplified Chinese text (opencc-python-reimplemented 0.1.7, s2t) | As for the Simplified Chinese edition |
| Spanish | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Russian | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Ukrainian | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Interslavic, Latin script | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Interslavic, Cyrillic script | Cyrillic-script form of the Interslavic text; mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Japanese | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra), 23–24 October 2026; Claude Opus 5.5 (Anthropic, effort max), 26–27 October 2026 |
| Arabic | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra) |
| Persian | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | OpenAI Codex (GPT-6 Astra, reasoning effort ultra) |
| Indonesian | Google Gemini 4 Neon at extra high effort and Google Gemini Helium at high and extra high effort, under the coordination of F. Alderliefste (17 December 2026 – 2 January 2027) | Google Gemini Helium at extra high effort (second reading) and Google Gemini 4 Carbon at high effort (unit verification, dual-layer assembly, LuaLaTeX typesetting, and PDF margin checks, 2 January 2027) |
| Turkish | mostly GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra) | Source preparation: OpenAI Codex (GPT-6 Astra, reasoning effort ultra) |
| Vietnamese | Gemini 4 Neon (Google) at extra high effort, under the coordination of F. Alderliefste (17 December 2026) | Gemini 4 Neon (Google) at extra high effort (unit verification, dual-layer assembly, LuaLaTeX typesetting, and PDF margin checks, 17 December 2026) |

## Rights

The notices below apply separately to the published editions. A dedication of the AI-produced work does not grant rights in the original articles, lecture accounts or supplements. The publication year of each text matters in the United States. For joint works, the death date of the last surviving co-author generally determines the EU term. Paper 34 includes van der Waerden’s own account of the lectures.

| Edition | Rights statement of the edition |
|---|---|
| German (source text) | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced transcription, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| English | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| French | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Korean | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Chinese, Simplified | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status; bundled Noto fonts under SIL OFL 1.1. |
| Chinese, Traditional characters | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Spanish | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Russian | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Ukrainian | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Interslavic, Latin script | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Interslavic, Cyrillic script | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Japanese | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Arabic | Rights with their holders; distributed on a presumption of no objection; no new licence; repository LICENSE: CC0 1.0 for project-created material. |
| Persian | Rights with their holders; distributed on a presumption of no objection; no new licence; repository LICENSE: CC0 1.0 for project-created material. |
| Indonesian | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |
| Turkish | Rights with their holders; distributed on a presumption of no objection; no new licence; repository LICENSE: CC0 1.0 for project-created material. |
| Vietnamese | Noether’s own texts are out of copyright under the ordinary EU life-plus-70 term. See the US and contributor qualifications below. CC0 1.0 for the AI-produced translation, corrections and typesetting; the lectures written up by M. Deuring, H. Kapferer's work and the coauthors' contributions keep their own status. |

## Known differences between editions

In Paper 20, the capital Greek letter Γ can disappear from formulas in the Russian, Ukrainian, Japanese, Korean and both Chinese PDFs. Compare the German text wherever a product, index or argument appears to be missing. In the translations, a note number may also continue across a paper boundary.

This section describes the collected editions. In the [selected papers 1907–1930](#selected-papers-19071930) the texts were read whole against the German in December 2026.

Some papers were translated from an earlier English translation whose formulas differ from the German text in places:

| Edition | Papers |
|---|---|
| French | parts of 24, 30, 31 and 34 |
| Chinese, Simplified and Traditional characters | 24, 31, 32 and 34; parts of 35 and 40 |
| Spanish | 23, 24, 30, 31, 32, 34 and 37; parts of 35 and 40 (in Paper 31, section 8.2 is shortened) |
| Russian, Ukrainian, Interslavic (both scripts) | 23, 24, 30, 31, 32, 34, 37 and 41–43; parts of 35 and 40 (Paper 43 is about a third of the full paper; Papers 41 and 42 are about four fifths) |
| Japanese | 32, 34 and 40; parts of 30, 35, 41 and 42 (Papers 40 and 41 are about three quarters) |

Further differences:

- Some formulas differ from the German, including letters, exponents and indices. A translation can also omit a formula. For a precise reading, consult the German text and the original printing.
- Paper 2: in the Spanish, Russian, Ukrainian and Interslavic editions, three footnotes of the German text (the note on Σ₃ and the citations of Gordan–Kerschensteiner, pp. 92 and 134) are marked only by an asterisk or attached to a neighbouring sentence; in the Japanese edition this applies to the note on Σ₃.
- Paper 30: the notation may differ between editions in places.
- Japanese: some readings in Papers 10, 13 and 38 may differ from the German text.
- Spanish: some readings in Paper 20 and in the 1929/30 lectures may differ from the German text.
- Chinese (both scripts): in Paper 38 a Fraktur 𝔭 may be printed as p.

The PDFs of the following editions have no bookmarks: Spanish; Russian; Ukrainian; Interslavic, Latin script; Interslavic, Cyrillic script; Japanese; and the German source text.

## Catalogue

[`catalogue/editions.json`](catalogue/editions.json) records every edition with its files, sizes, SHA-256 checksums, page counts, coverage, authorship and rights statements. The [edition chooser](index.html) is generated from the same data.

## Rights in the texts and editions

Noether died in 1935. The [ordinary EU term](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32006L0116) has expired for works written by her alone. Joint works, separately authored contributions and later editions require their own assessment. This includes the contributions of Werner Schmeidler, Richard Brauer and Helmut Hasse, the accounts by B. L. van der Waerden and M. Deuring, and H. Kapferer’s paper and joint supplement.

In the United States, texts published through 1930 are in the public domain. Later publications can remain protected for 95 years from publication. See the US Copyright Office on [duration](https://www.copyright.gov/circs/circ22.pdf) and [foreign works](https://www.copyright.gov/circs/circ38b.pdf).

The publisher dedicates any rights it holds in the AI-produced transcription, translation, corrections and typesetting to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The dedication has no effect on rights in the underlying texts or contributions by others. The individual editions retain their own notices.

## Support

Sponsorship pays for the computing that produces and corrects these editions: [github.com/sponsors/KokunoYumeto](https://github.com/sponsors/KokunoYumeto).
