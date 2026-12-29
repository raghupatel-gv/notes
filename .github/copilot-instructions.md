# Copilot Instructions

## Documentation and Notes

- This repository publishes a MkDocs Material site. Documentation lives in `docs/`, with topic notes in `docs/Notes/`.
- Write and maintain notes using clear Markdown: one descriptive H1 per page, a logical H2/H3 hierarchy, concise paragraphs, and bullets or numbered steps for lists and workflows.
- Use blockquotes for sample interview answers, tables for comparisons, and inline code for filenames, extensions, commands, and UI paths when helpful.
- Preserve the meaning and useful details in source material when reorganizing or formatting it. Do not remove content unless requested.
- When adding a note, link it from `mkdocs.yml` navigation and the appropriate overview page (`docs/index.md` and/or `docs/Notes/index.md`). Check that each linked file exists and use paths relative to the containing Markdown file.
- Keep navigation numbering consecutive when entries are numbered.
- Before finishing documentation changes, review the rendered Markdown structure and run `git diff --check`. Run the MkDocs build when the required tooling is available.
