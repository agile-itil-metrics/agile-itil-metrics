---
name: agile-itil-metrics-maintainer-skill
description: Helps maintainers and agents write, review, rename, translate, or publish Agile ITIL Metrics topics against the spec — the 20-section template, hard rules, manifest, locale tooling, and quality gates (bin/check). Use when drafting or editing a topic, changing the structure, adding a locale, running the gates, or deploying the site. For reading or applying the book's content, use agile-itil-metrics-skill.
---

# Agile ITIL Metrics: maintainer skill

A book, not a website: 88 Markdown topics in 12 parts, plus translated locales and a SvelteKit site in `agile-itil-metrics.github.io/` that is only a rendering of the book. Spec-driven; the single maintainer is named in `MAINTAINERS.md` (bus factor one, see `GOVERNANCE.md`).

## Read first

1. `spec/index.md` — governing spec and golden rules; the spec wins over any file. Then `spec/structure.md` (manifest, with `spec/topics.tsv`), `spec/topic-template.md`, `spec/conventions.md`, `spec/maturity-model.md`, `spec/locales.md`, `spec/roadmap.md`.
2. `AGENTS.md` (operating instructions; `CLAUDE.md` points to it), `STYLE_GUIDE.md`, `tasks.md` (live checklist), `AI_STATEMENT.md`, `CONTRIBUTING.md`.

## Layout

- `locales/en-001/topics/<slug>/` holds `index.md`, `README.md -> index.md` (relative symlink) and an immutable `.locale-peer-id`. `en-001` is the hand-authored source. `en-us`, `en-gb`, `en-gb-oxendict` are derived by `bin/localize` and never edited by hand. Translated locales (for example zh-cn, hi-in, cy-gb, it-it, tr-tr, th-th and their `-001` copies, plus many sibling-copy drafts) reuse slugs and peer ids and carry `locale.json` and `slugs.tsv`.
- `spec/` — specification and the site specs; `skills/` — the two skills only (no copied skills here); `docs/audits/`; `_sources/`; `llms.txt`, `llms.json`, `sitemap.xml`, `sitemaps/`; top-level public-repo files (`GOVERNANCE.md`, `SECURITY.md`, `CODEOWNERS`, `CHANGELOG.md`, `NEWS.md`, `RFC.md`, `INSTALL.md`, `BENCHMARKS.md`, `COMPARISONS.md`).
- `bin/` — `check`, `check-locales`, `scaffold`, `scaffold-locale`, `build-readme`, `build-llms`, `localize`, `copy-locale-topics`, `build-locale-files`, `build-appendix-metrics`, `build-appendix-references`, `build-appendix-index`, `build-appendices-<locale>` and `build-appendices-i18n`, `deploy-site`.

## Hard rules (spec golden rules and AGENTS.md)

No em-dashes (U+2014; en-dashes only in numeric ranges) and no stock LLM phrasing. Follow the template exactly. Never invent sources, URLs, figures, benchmark values or quotations. Every metric in the definitions table appears in the gaming-vector table with a guardrail. Metrics describe teams, never rank individuals. Verify every Wikipedia link (5 to 12 per topic, repeated in references). Cross-references carry number and title. Fictional examples only, numbers labelled illustrative. Never write "agile delivery" (write "continuous delivery"); "sprint", "burndown", "iteration", Scrum and Kanban only inside a conditional "if your team chooses to use ..." sentence (the gate enforces this). One writer per file.

## Write one topic

1. Read the topic's scope in `spec/structure.md`, the matching Agile ITIL Guide topic (`~/git/agile-itil-guide/agile-itil-guide`) and any Software Engineering Metrics topic; summarize and cite, do not duplicate.
2. Replace the stub in `locales/en-001/topics/<slug>/index.md` and remove `<!-- stub -->`. Use the 20 sections in order (`spec/topic-template.md`); roughly 3,000 to 6,000 words.
3. `bin/check --links`; fix everything. `bin/build-readme`; tick `tasks.md`; update `CHANGELOG.md`. Appendices 12.2, 12.6, 12.7 are generated: rerun `bin/build-appendix-metrics`, `bin/build-appendix-references`, `bin/build-appendix-index` after topic changes.
4. Commit one logical change at a time with the harness `Co-Authored-By` trailer.

## Structure and locale changes

- Structure: edit `spec/structure.md` and `spec/topics.tsv` together, then `bin/scaffold` (creates missing stubs, never overwrites), `bin/build-readme`, `bin/check`; refresh glossary, index and `llms.*` (`bin/build-llms`).
- English variants: `bin/localize` (or `--check`, exit 1 if stale).
- Translations: `bin/scaffold-locale <locale>`, translate, `bin/copy-locale-topics <locale> <locale>-001`, `bin/build-appendices-i18n <locale>` (or the per-locale script), `bin/build-locale-files <locale>`, then `bin/check-locales <locale>`.

## Gates

```
bin/check              # offline structure, counts, style, skill links
bin/check --strict     # also fail on stub topics (use before release)
bin/check --links      # also resolve every Wikipedia link (network)
bin/check-locales [locale ...]   # per-locale files, 88 topics, peer ids, sitemap
```

Site (inside `agile-itil-metrics.github.io/`, pnpm): `pnpm install`, then the scripts in its `package.json` (check its `AGENTS.md`). Publish with `bin/deploy-site` (git subtree push to the `site` remote, `--dry-run` available); never push to the site repository directly.

## Pitfalls and known drift

- `spec/index.md` names Part 2 "Flow and Agile Delivery Metrics" in its overview while README and structure use "Flow and Continuous Delivery Metrics"; the spec says `structure.md` is authoritative.
- `tasks.md` Phase 0 still shows `bin/build-llms`, `bin/localize` and skills unchecked although they exist, and notes first-draft citations "from memory" that need verification.
- `.locale-peer-id` files are immutable; derived locales are overwritten on each `bin/localize`.
- The repo is on one maintainer's machine with uncommitted work common: check `git status` before editing and keep changes scoped.
