# Contributing to Riemann

Thanks for your interest in improving these notes and slides on the Riemann zeta function and P vs. NP. Corrections, clearer explanations, and fixes are all welcome.

## Ways to contribute

- Fix a typo, broken link, or formatting problem in the notes, README, or site.
- Correct a formula or an error in the math.
- Improve a slide, plot, or explanation in the Beamer sources (`*.tex`).
- Update the "Latest Developments" section when there is credible news.

## How to submit a change

1. Fork `sdcastillo/Riemann` and create a branch from `main`.
2. Make one focused change per pull request.
3. Write a clear title and describe what changed and why.
4. Open a pull request against `main`. A template will guide you.

For larger changes, such as a new section or deck, open an issue first so we can agree on the scope.

## Content standards

- **Be accurate.** Cite a source for factual claims, especially news and dates.
- **Separate claims from results.** Describe AI-assisted or unrefereed proofs of open problems (Riemann Hypothesis, P vs. NP, and others) as claims unless they have been independently verified or accepted by the relevant authority, such as the Clay Mathematics Institute.
- **Date time-sensitive statements.** Use wording like "as of Dec 17, 2026".
- **Keep math readable.** State definitions before using them, and keep notation consistent with the existing notes.

## Technical notes

- The site is built with Jekyll (`_config.yml`, `Gemfile`). To preview locally, run `bundle install` and then `bundle exec jekyll serve`.
- Beamer slides are LaTeX sources (`riemann_zeta_beamer.tex`, `p_vs_np_beamer.tex`, and the styled variants). Make sure they compile before submitting changes.
- Avoid adding large binary files. If you change a PDF or PowerPoint deck, update its source too and do not add a duplicate copy.

## Licensing

By contributing, you agree that your contributions are licensed under the same terms as the project:

- Code (Beamer/LaTeX sources, Python, Jekyll files): MIT License, see [LICENSE](LICENSE).
- Notes, slides, and text: CC BY 4.0, see [LICENSE-NOTES.md](LICENSE-NOTES.md).

## Conduct

Be respectful and constructive. Critique ideas, not people. Mathematical disagreement is normal. Personal attacks are not.
