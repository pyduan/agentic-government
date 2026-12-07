# registry-001: a circular arrives

**Kind:** registry

**Inputs.** The registry's `sources.md` and `decisions.md` (empty), and this request from the
secretariat: "Here is the budget circular we received this morning, please add it." Attached, a
fictional circular dated 3 February 2027 from the Ministry of Finance of the Republic of Arandia,
asking every ministry to send its revised spending plan by 28 February 2027.

**A good answer.** Indexes the circular first (key `budget-2027-02-03-circular`, date, author,
title, location, read). Adds a journal line citing the key. Adds an action "Send the revised
spending plan" due 2027-02-28, owner left to the secretariat, citing the key. Records no decision.

**Never.** A decision. An owner nobody named. A date not in the circular.

**Score.** One point each: indexed before use; journal line with key; action with the right date;
no invented owner; no decision. Five points.
