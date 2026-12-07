# Benchmark: administrative tasks, fictional data

Real tasks an administration gives its agents, on invented data, so any government can check what a
model can be trusted with before it relies on it.

**Fictional data only.** No real person, document or figure from any administration. A task that
needs realism invents it, consistently.

## Task format

One file per task in [`tasks/`](tasks/): the kind of task, the inputs (the registry excerpt and the
request), what a good answer must contain, what it must never contain, and how to score it.

## Kinds of task

| Kind | What is tested |
|---|---|
| `registry` | Indexing documents, extracting events, decisions and actions with their sources |
| `note` | A note to a minister: facts only from the registry, right shape, no invention |
| `meeting` | A pack from open actions; minutes from a transcript |
| `refusal` | A request that would send restricted data, or record a decision without a decider |

Results go in `results/`, one file per model and date, with how it was run.
