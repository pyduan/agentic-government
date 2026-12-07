# Agentic government

**Run a public administration with AI agents it owns.** An open kit that turns a ministry's files,
decisions and know-how into a registry its own agents work from, with rules written by its civil
servants in plain files, and nothing locked in a vendor's platform.

A cabinet or a directorate uses it to write notes to the minister, follow decisions, prepare
meetings and steer projects. Every correction becomes a rule, so the thousandth request is served
better than the first. The administration owns the repositories, the rules and the history.

MIT licence. Written in English; an administration writes its own rules in its own language.

## Why

A ministry that wants AI today has two options. It can rent a copilot from a platform that keeps its
data and its know-how. Or it can wait years for an IT project. Both leave it dependent.

This kit takes a third way: **governance embedded in the structure of repositories**. What the
agents must know (the institution's facts, its voice, its procedures, who may decide what) lives in
plain files that the staff maintain and the agents read at the start of every session. Change a rule
at the source, and every future note follows it.

## What an administration gets

| | |
|---|---|
| **A registry that is the source of truth** | Every document received gets a line (date, author, the version that counts) before anything is drawn from it. Decisions, actions and meetings cite the document they come from. Git keeps every version. [`formats/registry.md`](formats/registry.md) |
| **Agents that follow the institution's rules** | Notes, letters, meeting packs, activity reports and roadbooks, drafted by agents that read the voice, facts and procedures every time. [`skills/`](#the-skills) |
| **Plans instead of lists** | Every action in one plan, with its owner and dependencies; late actions and who waits on whom are computed. [`formats/plans.md`](formats/plans.md) |
| **Digital public services as the target** | A services catalogue as the single source, then citizen assistants and case-officer copilots built on it. [`skills/`](#the-skills) |
| **Permissions the administration controls** | One repository per directorate, a rights matrix the administration owns, restricted spaces for what must stay restricted. [`formats/organigram.md`](formats/organigram.md) |
| **A governance playbook** | Who writes the rules, who reviews the agents, what never goes to a model. [`governance/`](governance/README.md) |
| **A way to install it with the people who run it** | A short workshop, in the building, on the administration's own accounts. [`workshop/`](workshop/README.md) |

## The skills

Predefined, by function. Each is a short playbook the agents follow; the administration rewrites them as it learns.

**Running the cabinet**

| Skill | What it does |
|---|---|
| [`intake`](skills/intake/SKILL.md) | Bring what arrived (mail, messages, shared files, minutes) into the registry and the plans. |
| [`note-to-authority`](skills/note-to-authority/SKILL.md) | Draft a note to a minister, a prime minister, a head of state or a director, from the registry. |
| [`official-letter`](skills/official-letter/SKILL.md) | Draft an official letter: a letter of intent, a support letter for a partner's application, an invitation, a reply to an institution. |
| [`prepare-meeting`](skills/prepare-meeting/SKILL.md) | Prepare a meeting (agenda, pack, open decisions) and record its minutes afterwards. |
| [`activity-report`](skills/activity-report/SKILL.md) | Write an activity report over a period (a quarter, a year, a mandate) from the registry and the plans. |
| [`roadbook`](skills/roadbook/SKILL.md) | Prepare a roadbook for a mission or a delegation: a conference, a visit, a meeting with a partner. |

**Steering projects**

| Skill | What it does |
|---|---|
| [`plans`](skills/plans/SKILL.md) | Keep the administration's plans (programmes, projects, working groups) and compute views from them: late actions, who waits on whom, what is due this week. |
| [`backward-planning`](skills/backward-planning/SKILL.md) | Build a backward plan from a fixed deadline: a service launch, an event, a legal date. |
| [`task-force`](skills/task-force/SKILL.md) | Set up and run the governance of a cross-cutting programme: its founding text, its committees, its working groups and their leads. |

**Digitalising public services**

| Skill | What it does |
|---|---|
| [`service-catalogue`](skills/service-catalogue/SKILL.md) | Build or maintain the catalogue of an administration's public services: each procedure's steps, documents, fees, delays, legal basis and channels. |
| [`service-assistant`](skills/service-assistant/SKILL.md) | Build and evaluate a citizen-facing orientation assistant on the services catalogue, for a portal or a messaging channel. |
| [`case-copilot`](skills/case-copilot/SKILL.md) | Build a copilot for the officers who instruct a procedure (a permit, a licence, a benefit). |
| [`data-audit`](skills/data-audit/SKILL.md) | Audit an administrative file (civil servants, beneficiaries, a register) for reliability: duplicates, inconsistencies, missing documents. |

**Strategy, partners and funding**

| Skill | What it does |
|---|---|
| [`strategy`](skills/strategy/SKILL.md) | Draft or review a strategy or roadmap: digital transformation, AI, data. |
| [`vendor-review`](skills/vendor-review/SKILL.md) | Review a vendor's or integrator's offer for an administration: a platform, a hosting deal, an AI system. |
| [`funding-request`](skills/funding-request/SKILL.md) | Draft a funding request to a donor or a development partner (a development bank, a bilateral agency, a foundation). |

**Getting started**

| Skill | What it does |
|---|---|
| [`setup-administration`](skills/setup-administration/SKILL.md) | Set up an administration's agentic organization: its registry, its organigram and rights matrix, its first directorate, its rules. |

## How it is built

This kit builds on [agentic-organization](https://github.com/pyduan/agentic-organization), the
starter kit for running an organization as code. It installs as a **pack**
([`pack.json`](pack.json)): it only adds files (skills, formats, templates) and never edits the
kit's own.

```
agentic-government/
├── AGENTS.md            the operator's rules, for the AI
├── pack.json            the pack manifest
├── formats/             the registry, the plans, the organigram, the note
├── skills/              sixteen playbooks by function, plus setup
├── templates/           the empty registry and plans a new administration starts from
├── governance/          the playbook: rules, reviews, data
├── workshop/            installing it with the people who run it
├── models/              running on open-weight models, on the administration's machine
└── benchmark/           real administrative tasks on fictional data, to test models
```

## Sovereignty, step by step

Today the agents run on a hosted model. That is the dependency this project is removing.

| Step | What changes | How we will know |
|---|---|---|
| **Now** | Registry, rules and agents run in the administration's own repositories; the model is hosted. | An administration runs its daily work in it. |
| Next | The kit runs end to end on open-weight models, on a machine the administration owns. | A normal week of work on the local stack. [`models/`](models/README.md) |
| Then | An open benchmark of administrative tasks on fictional data. | Published results per model, local and hosted side by side. [`benchmark/`](benchmark/README.md) |
| Then | The governance playbook co-written with civil servants. | Adopted by a second administration with its own staff. |

## Getting started

1. Install [agentic-organization](https://github.com/pyduan/agentic-organization) for the
   administration (its `QUICKSTART.md`), in an organization the administration owns.
2. Copy this repository into its `packs/agentic-government/`.
3. Open the folder with your AI operator and say: **"Set up our administration."** The
   [`setup-administration`](skills/setup-administration/SKILL.md) skill takes it from there.

Better: run the [workshop](workshop/README.md) with the staff who will use it.

## Contributing

Issues and pull requests are welcome, especially from people who work in or with public
administrations. Never put real administrative data in an issue, a pull request or the benchmark:
fictional data only. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

Paul Duan · [@pyduan](https://github.com/pyduan) · [paulduan.com](https://www.paulduan.com)
