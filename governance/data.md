# What may go to a model

Classify before you connect. Three levels, set by the administration:

| Level | Examples | Hosted model | Local model |
|---|---|---|---|
| **Open** | Published texts, public procedures, the administration's own notes once public | yes | yes |
| **Internal** | Drafts, meeting minutes, project files | only under a contract the administration accepts | yes |
| **Restricted** | Personal data of citizens or agents, security, anything classified | **no** | only on a machine the administration owns, if its rules allow |

The operator refuses a task that would send data above the level its model allows, says why and
names this file. When in doubt, the level is the higher one.

Running restricted work locally is the reason for [`models/`](../models/README.md).
