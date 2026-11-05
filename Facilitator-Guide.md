# Facilitator Guide

> **Owner:** Bill Eisenhauer
> **Last Updated:** August 6, 2026
> **Status:** 🚧 Ready for field testing
> **Contributors:** Bill Eisenhauer

---

> Use the simulator to surface mental models, not to identify a winner. The most valuable conversation is usually why participants interpreted the same evidence differently.

## Choose a format

| Format | Time | Suggested mode | Purpose |
|---|---:|---|---|
| Solo orientation | 10–15 minutes | Easy, then Hard | Learn mechanics before testing judgment |
| Pair exercise | 20–30 minutes | Hard | Compare evidence and intervention theories |
| Team workshop | 45–60 minutes | Hard first | Make assumptions and disagreements visible |
| Leadership discussion | 30–45 minutes | Hard | Connect investment choices to outcome evidence |

## Easy versus Hard

**Easy mode** previews every affordable card's marginal next-cycle effect against the current bundle. Use it to learn model relationships and discover combination effects.

**Hard mode** hides those results. Participants must interpret incomplete telemetry, make an allocation, and predict the post-intervention constraint before seeing the receipt.

Neither mode says what a real organization should do. Easy teaches the model; Hard tests reasoning inside the model.

## Workshop flow

```mermaid
flowchart LR
    A["State the outcome boundary"] --> B["Play cycle 1 silently"]
    B --> C["Compare diagnoses"]
    C --> D["Name assumptions"]
    D --> E["Play remaining cycles"]
    E --> F["Debrief constraint movement"]
    F --> G["Draft one real measurement experiment"]
```

In prose: agree on what counts as an outcome, let participants make the first decision independently, compare their diagnoses, expose assumptions, finish the scenario, then translate one insight into a measurement experiment rather than a broad prescription.

## Facilitation script

### Before cycle 1

Ask:

- What does this system count as value?
- Which signal are you trusting most?
- Which evidence is absent?
- Is your proposed intervention adding capacity, reducing load, improving yield, or improving diagnosis?

### Before running each cycle

Require a sentence in this form:

> We will invest in **[intervention]** because **[mechanism]**; afterward we expect **[stage]** to govern throughput, and we expect **[outcome and burden change]**.

### After each receipt

Ask:

- Did the mechanism work even if the prediction missed?
- Did the intervention move the constraint or only the queue?
- What new demand did the intervention create downstream?
- Which human attention pool changed?
- What would you instrument before spending again?

## Avoid these traps

- Do not equate the largest queue with the system constraint.
- Do not maximize the simulator score without articulating a causal theory.
- Do not treat a green Easy-mode card as universally good.
- Do not map simulator stages directly onto team performance.
- Do not use the exercise to justify a predetermined reorganization.
- Do not replace real discovery with the model's constants.

## Convert play into a field experiment

End with one small receipt template:

| Field | Team entry |
|---|---|
| Outcome boundary | |
| Probable constraint | |
| Confidence and missing evidence | |
| Bounded intervention | |
| Expected mechanism | |
| Expected next constraint | |
| Learning-window length | |
| Metrics and event sources | |
| Named owner | |
| Review date | |

The desired result is not agreement about the simulator. It is a safer, faster way to test a real operating assumption.

## Factory Lab

[Factory Lab](https://billeisenhauer.github.io/leverage-lab-web/factory/) runs the same way, with a different question: which kinds of change can ship without a person reading them? It works best after one Leverage Lab scenario, once the group agrees that human attention is capacity. New participants can read [Factory Lab in Plain English](Factory-Lab-in-Plain-English) first.

### Suggested order

| Scenario | Why play it | Mode |
|---|---|---|
| Lockdown | Most teams recognize it. It shows the cost of reading everything | Hard |
| Lights out | Shows how good the first cycle looks, and what was hidden | Hard, then replay in Easy |
| The silent charge or The quiet bump | Shows that some mistakes only one kind of check can see | Hard |

### Before each cycle

Require a sentence in this form:

> We will run **[room]** dark because the checks catch **[kind of mistake]** there and a mistake costs **[low / moderate / severe]**; we expect the next incident to come from **[room]**.

### After each receipt

Ask:

- Which number on the screen would you have trusted in week 6? Which would have misled you?
- Did an incident tell you something about the room, or about the checks?
- Where did your review time go: reading, or cleaning up incidents?
- Which room would you take back first, and what evidence would make you darken it again?

### After the debrief

Ask:

- Where did the 200 futures disagree with your single run?
- Which of your rooms map to the lab's severe rooms?
- What would you have to measure to know your real checks' catch rate?

### Traps specific to Factory Lab

- Do not judge a dark room by one quiet cycle. Most escapes take weeks.
- Do not treat the reported catch rate as the real one.
- Do not equate a small change with a safe change.
- Do not read "Looks good now, costs later" as "bad". It means the evidence isn't in yet.
- Do not treat reading everything as the safe answer. It moves the constraint to the reader.

### Convert play into a field experiment

End with one standing grant for a single kind of work:

| Field | Team entry |
|---|---|
| Kind of change | |
| Why the checks can judge it | |
| What it may not touch | |
| Evidence required before merge | |
| Who grants it | |
| Expiry date | |
| What revokes it (for example, the first escaped defect) | |
| How you'll measure the checks first | |

---

Related: [Constraint Learning Loop](Constraint-Learning-Loop) · [Simulator Model](Simulator-Model)
