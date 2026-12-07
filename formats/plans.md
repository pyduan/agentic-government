# Plans

An action lives in **exactly one plan**: a programme, a project, a working group. Views (late
actions, who waits on whom, this week's dues, a steering committee pack, a dashboard) are computed
from the plans, never kept by hand. A separate action list beside the plans becomes a copy that
drifts, and then nobody knows which one is true.

## Where plans live

`plans/<kind>/<slug>.md`, kind being `programmes`, `projects` or `groups`. A directorate's plans
live in its own repository; the organigram says which.

## One plan

```markdown
---
title: Online birth certificates
owner: Director of civil registry
programme: service-digitalisation
due: 2027-06-30
---

## Actions

- [ ] Check the catalogue record with the registry office @desk-officer due:2027-03-15 ^bc1
      Source: [copil-2027-03-14-minutes]
- [ ] Publish the service on the portal @portal-team due:2027-04-30 after:bc1 ^bc2
- [ ] Train the counter staff @director due:2027-05-15 after:plans/projects/portal-launch#pl4 ^bc3
```

- `@owner` is a person or a role the organigram names. `due:` only at the precision decided.
- `after:` declares a dependency, in the same plan (`after:bc1`) or another one
  (`after:<path>#<id>`). A slip upstream shows in every plan downstream.
- `^id` never changes once cited.
- Each action that comes from a document cites its key.
