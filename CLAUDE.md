# CLAUDE.md

Guidance for an agent editing this repository.

## What this repository is

An [Agent Skill](https://agentskills.io) package: markdown only, nothing here executes. It gives an agent
the sales role for the board of a small Polish limited company. The paths in `SKILL.md` and `references/`
describe the company's own management repository, never this one.

The skill follows the sowa.sh standard (`https://sowa.sh/docs/standards`). It is one of twelve board
advisor skills (`cfo-advisor`, `accounting-advisor`, `tax-advisor`, `legal-advisor`, `growth-advisor`,
`sales-advisor`, `fundraising-advisor`, `partners-advisor`, `document-manager`, `board-secretary`,
`board-meeting`, `board-weekly-report`), each in its own repository. It was generalized from a private
skill used in one company; `references/provenance.md` says what was kept and what was added.

## Structure

- `SKILL.md`: the entry point, loaded whole, kept between 2,000 and 4,000 tokens (characters / 4).
- `references/`: one topic per file. `protokol.md` is shared by the whole family and is byte-identical
  in all twelve repositories.
- `evals/prompts.md`: Polish prompts with the expected answer below the frontmatter.
- `README.md`, `CHANGELOG.md`, `LICENSE`.

## Editing conventions

- **The skill's text is Polish; section headings the catalog reads stay English**: `When to use`,
  `When NOT to use`, `Hard rules`, `Quick start`, `Sources`, and in `README.md` `What's inside`,
  `Requirements`, `Not this` and the heading containing `non-negotiables`. This file is English.
- **No company data.** No company, person, client, bank or account names, and no real amounts. Company
  parameters come from the host's `company-context.md`; examples use invented numbers and say so.
- **`protokol.md` changes in all twelve repositories or in none.** Role IDs, confidence tags, the answer
  format and the consultation block are the family's shared contract.
- **Thresholds are the author's defaults and say so.** Do not present one as a norm or a measurement.
- **No legal or tax claim without the act, the article and the date**, confirmed by the author in the
  source. An unconfirmed claim is marked as unconfirmed or removed.
- **Hard rules and non-negotiables move together**: the same rules, in the same order, in `SKILL.md` and
  `README.md`, and the count in the README heading matches.
- **Keep the tables in sync** with `references/`: the reference directory in `SKILL.md` and the file
  table in `README.md`.
- **The description stays under 1536 characters.**
- **A prompt with recorded results is never reworded**; add a new one.
- **No claim of use the ledger does not back.**
- Commits follow Conventional Commits, in English, with no AI attribution.
