# AGENTS.md

Guidance for AI agents (and people) editing this awesome list.

- `README.md` is the list. Edit it directly.
- Entry format: `- [Name](https://url) - Description starting with a capital letter and ending with a period.`
- Add entries to an existing section. Keep each section or subsection to about 15 entries; prefer replacing a weaker entry over growing the list.
- Keep the shared section order: Foundations, topic sections, Datasets, Software, Methods, Guidelines, Companies, Organizations, Ethics & Policy, Journals, Education, People, Related Awesome Lists.
- No duplicate links within the README. Check before adding.
- Use plain Markdown links only. GitHub sanitizes README HTML ([github/markup](https://github.com/github/markup#github-markup)) and strips `target="_blank"`, so links cannot be forced to open in a new tab; HTML anchors also fail markdownlint and awesome-lint.
- Only add resources you have opened and confirmed are live, reputable, and on-topic. Disclose any affiliation in the pull request.
- Put per-entry caveats in a footnote (`[^id]`), not a longer description.
- Before committing, run `pre-commit run --all-files` and `npx awesome-lint`.
- Use Conventional Commits with a scope and a short body, e.g. `feat(readme): add X to Datasets`.
- Do not change `LICENSE`, `CODE_OF_CONDUCT.md`, or the workflows unless asked.
