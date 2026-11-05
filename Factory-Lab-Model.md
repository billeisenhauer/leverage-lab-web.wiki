# Factory Lab Model

> **Owner:** Bill Eisenhauer
> **Last Updated:** November 5, 2026
> **Status:** ✅ Implemented, illustrative
> **Contributors:** Bill Eisenhauer

---

> Leverage Lab asks where the constraint is. Factory Lab zooms into its Build and Verify stages and asks which work can merge without a person reading it, and when you would find out you were wrong.

## The proposition

Escaped defects surface weeks after they merge. A factory judged on what it can see is judged before the evidence exists. The lab makes that delay visible: in its *Lights out* scenario, the first six weeks surface 15 harm and merge 75.

## How it differs from Leverage Lab

| | Leverage Lab | Factory Lab |
|---|---|---|
| Unit of work | An outcome moving through six stages | A change landing in one of six rooms |
| Main decision | Where to invest | Which rooms run dark, and which checks to build |
| What's hidden | The governing constraint | Defects still in production, and what the checks really catch |
| Feedback | Immediate, at the end of the cycle | Delayed by weeks, by kind of defect |
| Results | One seed | One seed, then 200 futures in the debrief |

## The model in one screen

```mermaid
flowchart LR
    A["Change arrives in a room"] --> B{"Room lit?"}
    B -->|Yes| C["Waits for you; you read it"]
    B -->|No| D["Checks only; adds unread code"]
    C --> E{"Defect caught?"}
    D --> E
    E -->|Yes| F["Fixed, merged"]
    E -->|No| G["Merged; surfaces weeks later as harm"]
    G --> H["Incident takes your time; a dark room may lapse to lit"]
```

In prose: every change lands in a room. Lit rooms queue for the owner, who skims when the queue outgrows the week. Dark rooms rely on the automated checks and add unread code, which makes that room's later defects more likely and worse. Escaped defects surface after a delay set by their kind, and incidents take time from the next week's review.

The constants, equations and limits are on the site's [method page](https://billeisenhauer.github.io/leverage-lab-web/factory/method/), and tests fail if those tables drift from the model.

## Four scenarios

| Scenario | Starting position | What it teaches |
|---|---|---|
| Lights out | Every room dark, no checks, no lapse rule | Value looks excellent while harm piles up unseen |
| Lockdown | Every room lit | Reading everything makes you the constraint, and a long queue makes you skim |
| The silent charge | Billing dark; error tracking blind to silent data errors | Only reconciling with the provider sees this kind of defect |
| The quiet bump | Dependency bumps dark; a compromised release arrives in week 8 | Consequence isn't size; a cooldown outlasts a pulled release |

## Easy-mode labels

Easy mode runs each choice through 24 futures of the rest of the run and labels it by net (value minus harm). The label that matters most is **looks good now, costs later**: the next cycle improves, and the run ends worse. A second label, **pays on average, worse worst case**, marks choices whose median gain hides a heavier tail.

## Using it with a team

- Play *Lockdown* first. Most teams recognize it.
- Before each cycle, ask the group which room will produce the next incident, and why.
- After the debrief, ask which of the factory's reported numbers you would have trusted in week 6.
- Map the six rooms to your own system. The useful argument is about which of your rooms belong in which consequence band.

## Model limits

The lab leaves out money, morale, specific tools, prompt injection, credential theft, rollback and dependencies between rooms. There is one owner. **Easy mode reveals this model's answer, not reality's answer.**

---

Related: [Simulator Model](Simulator-Model) · [Human-Agent Delivery System](Human-Agent-Delivery-System) · [Run Factory Lab](https://billeisenhauer.github.io/leverage-lab-web/factory/)
