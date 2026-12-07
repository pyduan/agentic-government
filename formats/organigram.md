# The organigram of an administration

The kit's `ORGANIGRAM.md` maps repositories and who may do what. In an administration it carries
one more thing: the **rights matrix**, which the administration owns and only its designated owner
changes.

## Repositories

| Repository | Holds | Read | Write | Approves |
|---|---|---|---|---|
| `<org>/registry` | The shared registry: sources, journal, decisions, actions, meetings | all staff | the secretariat | the chief of staff |
| `<org>/<directorate>` | One per directorate: its files, its projects, its rules | the directorate, the cabinet | the directorate | its director |
| `<org>/restricted` | What only named people may see | named people | named people | the chief of staff |
| `<org>/intranet` | The staff's intranet, built from the registry | all staff | the operator | the secretariat |

Start with the registry and one directorate. Add rows as directorates join.

## Three rules

- **One owner per repository**, named, not "the IT team".
- **Restricted means restricted for the AI too.** An agent does not read a repository the person it
  works for cannot read, and does not copy from a restricted repository into an open one.
- **The file comes first.** Change the matrix here, then on GitHub, never the reverse, so the file
  always says who can see what.
