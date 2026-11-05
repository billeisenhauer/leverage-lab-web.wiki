# Factory Lab in Plain English

> **Owner:** Bill Eisenhauer
> **Last Updated:** November 5, 2026
> **Status:** 🚧 Living guide
> **Contributors:** Bill Eisenhauer

---

> **The short version:** When agents write the code, you have to decide which of it you'll read before it ships. Some kinds of change are safe to let through on automated checks alone. Others look fine for weeks and then hurt customers. Bad news arrives late, so trust has to be earned one kind of work at a time.

## The basic idea

A software factory is a system where agents do much of the building. Code is cheap to produce, but a person's attention is not. Reading every change keeps you safe and makes you the bottleneck. Reading nothing ships a lot and lets mistakes through.

The hard part is timing. Most mistakes that slip through don't show up right away. A wrong calculation might take weeks to notice. A security hole might take months. So a factory can look excellent for a month while problems pile up underneath.

Factory Lab lets you feel that delay without paying for it.

## Lit and dark rooms

The lab splits work into six **rooms**: docs, dependency updates, internal tools, product features, sign-in, and billing.

Each room is either:

- **lit**: you read every change before it ships; or
- **dark**: changes ship when the automated checks pass, and you glance at a list later.

Lit is safer but costs your time. Dark is faster but trusts the checks.

```mermaid
flowchart LR
    A["A change arrives"] --> B{"Is the room lit?"}
    B -->|Yes| C["You read it"]
    B -->|No| D["Automated checks only"]
    C --> E["Ships"]
    D --> E
    E --> F{"Was there a hidden mistake?"}
    F -->|No| G["Value"]
    F -->|Yes| H["Harm, weeks later"]
```

In prose: every change either waits for you or relies on the checks. Either way it ships. If it carried a mistake nobody caught, the harm shows up later, sometimes much later.

## Two questions for every room

Before you darken a room, ask:

1. **Can the checks tell good work from bad here?** Tests catch a broken calculation well. They rarely catch a change that does exactly what it was told, when what it was told was wrong.
2. **How much does a mistake cost?** A typo in the docs costs almost nothing. A billing error can charge customers twice.

Rooms where the checks are strong and mistakes are cheap are good candidates for dark. Rooms where either answer is bad should stay lit, or get better checks first.

Size is not the same as risk. A one-line update to the package your sign-in runs on is tiny and critical.

## What you can and can't see

The factory reports a **catch rate**: how many problems the checks caught, compared with problems that have already reached customers. It looks good early, because the late problems haven't arrived yet.

The lab shows the difference:

| You can see | You can't see, until later |
|---|---|
| Problems the checks caught | Problems that slipped through and haven't surfaced |
| Incidents that reached customers | Harm still waiting in production |
| The catch rate the factory reports | What the checks really catch, unless you measure them |

**Hard mode** shows only the left column, as a real factory would. **Easy mode** shows both.

## Your time is the scarce thing

You have 12 hours a week to read changes. If lit rooms need more than that, a queue builds. When the queue gets long, you start skimming, and skimming catches less. Incidents also take your time, so a factory with many incidents leaves you less time to prevent the next one.

## Unread code

Every change that ships dark is code nobody has read. A little is fine. A lot makes that room's later changes more likely to break, and its problems worse when they do. The **rebuild drill** card is the way to pay it down: rebuild a part from its spec and tests, and write down everywhere the agent had to guess.

## The checks, in plain terms

| Card | What it's for |
|---|---|
| Prove tests fail first | Makes sure a new test actually tests something |
| Second-maker review | A different AI model reads the change cold and compares it with the request |
| Holdout scenarios | Acceptance tests the building agent can't see or change |
| Reconcile with the provider | Compares your billing totals with the payment provider's own records |
| Release cooldown and pinning | Waits a few days before using a new package version |
| Staging and canary | Ships to a small slice first, so problems hurt fewer people and show up sooner |
| Decidable-cold slips | Makes each question for you quick to answer |
| Split critical packages out | Sends updates to sign-in and payment packages to you |
| Cap open changes | Stops new work when you already have a week of reading waiting |
| Measure the checks | Shows what the checks really catch |
| Rebuild drill | Pays down unread code |

Each check covers some kinds of mistake and not others. Knowing which is most of the game.

## The four scenarios

| Scenario | The situation | The lesson |
|---|---|---|
| Lights out | Everything ships on green | The first month looks great; the bill comes later |
| Lockdown | You read everything | Nothing breaks, and nothing much ships |
| The silent charge | Billing ships on green | Some mistakes are invisible to error tracking |
| The quiet bump | Package updates ship on green | One update isn't what it says it is |

## Many futures

One run can be lucky. At the end, the lab replays your decisions 200 times with different luck and shows the range of outcomes, next to two simple policies: read everything, and read nothing. A plan that's usually fine but sometimes disastrous shows up here.

## How it connects to Leverage Lab

[Leverage Lab](Leverage-Lab-in-Plain-English) asks which part of delivery sets the pace. Factory Lab zooms into two of its stages, **Build** and **Verify**, where agents now do much of the work. At the end, it translates your run into Leverage Lab's terms: how much your factory built, how much of it was sound, and how much of your attention it took.

## What the lab is for

It's a small teaching model, not a forecast. Its numbers are made up to show relationships. It teaches that:

- the first month of a factory is weak evidence;
- a reported catch rate flatters the checks;
- consequence and size are different things;
- reading everything moves the bottleneck to you; and
- autonomy holds up when it's granted one kind of work at a time, and taken back when that work causes harm.

## Put in one paragraph

Decide which kinds of work can ship without you reading them. Start with work where the checks are strong and mistakes are cheap. Build checks aimed at the mistakes you can't afford. Protect your own time, because a long queue makes you careless. Measure what your checks really catch, and don't trust a good first month. When a kind of work causes harm, take it back and look again.

---

Go deeper: [Factory Lab Model](Factory-Lab-Model) · [Facilitator Guide](Facilitator-Guide#factory-lab) · [Run Factory Lab](https://billeisenhauer.github.io/leverage-lab-web/factory/)
