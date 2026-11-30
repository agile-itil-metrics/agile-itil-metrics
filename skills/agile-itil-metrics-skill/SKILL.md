---
name: agile-itil-metrics-skill
description: Helps readers find the right topic, metric definition, formula, gaming vector, guardrail, discussion question, or AI prompt in the Agile ITIL Metrics book (a handbook of 88 topics on measuring agile and ITIL service work). Use when someone asks how to measure an agile or ITIL practice (flow, DORA, incidents, changes, service levels, customer experience, assets, cost, risk, people, AI) or how to build a metrics program without gaming. For writing or changing the book itself, use agile-itil-metrics-maintainer-skill.
---

# Agile ITIL Metrics: reader skill

Agile ITIL Metrics is a book in Markdown (not software): 88 topics in 12 parts, the metrics companion to the Agile ITIL Guide, which holds the practices. Read it at <https://agile-itil-metrics.github.io> or in a checkout. The authoring locale is `en-001`; other locales are translations or spelling variants.

## Find the answer

1. Read `spec/structure.md` (or the table of contents in `README.md`) to find the topic that owns the practice or metric. Each concept has one home topic. `spec/topics.tsv` is the machine-readable twin.
2. Open `locales/en-001/topics/<slug>/index.md`. A topic still marked `<!-- stub -->` is not yet written: say so rather than guessing. All 88 are currently drafted, but check.
3. Answer from the topic's `## Metric definitions` table (Metric, Definition, Formula, Unit, Data source, ITIL practice, Agile counterpart, Cadence). Always give the gaming vector and paired guardrail from `## Gaming vectors and guardrails` with the metric.
4. Cross-reference by number and title, for example "Topic 2.8 — DORA metrics".

## The twelve parts

1 Foundations of Measurement (why measure, Goodhart's law, outcomes over output, governance, data sources, statistics, frameworks); 2 Flow and Continuous Delivery Metrics (lead and cycle time, WIP, value stream, DORA, forecasting); 3 Service Desk, Incident, and Request; 4 Problem, Change, and Release; 5 Service Level, Availability, and Reliability; 6 Customer and Experience; 7 Asset, Configuration, and Financial; 8 Security, Risk, Compliance, and Supplier; 9 People, Teams, and Improvement; 10 Metrics in the Age of AI; 11 Building a Metrics Program; 12 Appendices (glossary, formulas reference, checklists, templates, maturity self-assessment, consolidated references, index). Each part opens with an N.0 introduction.

## Each content topic has the same 20 sections

Thesis, overview, key principles, metric definitions, recommendations (8 to 12), gaming vectors and guardrails, trade-offs, six discussion questions with facilitator briefings, four perspectives (product and delivery, service and operations, leadership and governance, customers and users), a fictional worked example, a sector lens (startup, small business, enterprise, government), business case, anti-patterns, a five-level maturity table, checklist, AI prompts, AI skills, key takeaways, references. For a single lookup across all metrics use the generated appendix of metric definitions (Part 12).

## Common tasks

- Pick metrics for a practice: find the home topic, take two or three metrics from its definitions table, and pair each with its guardrail.
- Run a team conversation: choose one or two of the six questions in the topic and use the briefing as facilitator notes; end with at most two actions.
- Use an AI prompt: copy a prompt from `## AI prompts`, fill every `[placeholder]` with your own data (strip personal and confidential detail first), and check the answer. Prompts ask the AI to list its assumptions and never to invent metrics, benchmark values or sources.
- Self-assess: use the topic's maturity table (Initiate, Develop, Standardize, Manage, Orchestrate); it is a conversation tool, not a certification.

## Rules for answering

- Never invent metrics, benchmark values or sources. If the book does not cover it, say so. Cited sources may still need verification; the changelog notes ongoing reference checks.
- Never recommend ranking individuals or tying pay or discipline to a single number. Metrics describe teams, services and systems (see Topic 1.2 on Goodhart's law and the psychology of metrics).
- The book speaks of "continuous delivery", and mentions sprints, Scrum or Kanban only as a team's own choice.
- Version-sensitive claims (ITIL, ISO/IEC, Scrum Guide editions) are dated in the book; do not generalise them. ITIL is a trademark of its owner.

## Troubleshooting

- Topic number mismatch: numbering comes from `spec/topics.tsv`; the first headline of each topic is its title.
- Wanting the practice rather than the measure: use the sibling Agile ITIL Guide.
- Errors or corrections: open an issue (see `CONTRIBUTING.md`); the project has a single maintainer (`MAINTAINERS.md`).
