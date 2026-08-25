# Building with chips

[How the chip system works](How-the-chip-system-works) covers what a chip is and how the system
behaves. This page is about what to actually do with the slots you have.

Everything below is reasoned from the game's own data — vanilla's mutation categories and its
chargen price list — rather than from a hundred hours of play. That makes it a defensible starting
point rather than settled advice, and I would rather say so than have it read as tested.

## The budget is slots

Chips weigh nothing, cost almost nothing to buy, and take no AV or DV away from you. So none of the
usual constraints apply, and the only thing you are ever spending is **slots**. How many you have
depends on your genotype and not your affinity —
[FEATURES §3.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#31-body-slots-bodiesxml)
has the counts.

That gradient changes the question completely. With a single slot you are making one decision and
want it to cover as much ground as possible. With the Psionic Adept's several you are assembling
something, and can afford to specialise. Almost every disagreement about what the "best" chip is
comes down to people answering from different slot counts.

## Vanilla's price list is the closest thing to a ranking

Here is the thing that makes chip choice tractable, and it is not written down anywhere in the mod.

**This mod prices every chip of a given grade identically.** A perfected chip costs what every other
perfected chip costs, whichever mutation it happens to grant, and occupies the same one slot.
**Vanilla does not agree.** At character creation Qud charges wildly different mutation-point prices
for those same mutations — some of them cost five times what others do.

So there is an arbitrage sitting in plain sight: identical slot, identical price, very different
valuations by the game's own reckoning. Four of the mutations in the chip catalogue sit at the top
of vanilla's scale:

| At vanilla's ceiling | Family |
|---|---|
| Freezing Ray | Ice |
| Teleportation | Light |
| Domination | Mental |
| Temporal Fugue | Temporal |

and two sit at the very bottom — **Kindle** in the Fire family and **Acid Slime Glands** in the
Acid family.

Treat that as a proxy rather than a verdict, because it is measuring something slightly different.
Vanilla is pricing a mutation you will raise over a whole run, while a chip hands you a fixed level
and the mod grants physical mutations at higher levels precisely because nothing will scale them
afterwards. It is a starting ranking, and a good one, but the Ego question below can overturn it.

## Which chipsets are worth a slot

A chipset gives you all three of its family's mutations for one slot, each at a lower level than the
single chip would grant. So a chipset's worth tracks **the whole family**, and the families are not
remotely equal. Ordered by what vanilla charges for their three mutations together, richest first:

| Family | Scaling |
|---|---|
| **Mental** | entirely Ego-scaled |
| **Temporal** | entirely Ego-scaled |
| **Ice** | mostly physical |
| **Light** | mostly Ego-scaled |
| **Blood** | mostly physical |
| **Lightning** | entirely physical |
| **Force** | entirely Ego-scaled |
| **Neutral Spirit** | entirely Ego-scaled |
| **Neutral Body** | mostly physical |
| **Fire** | mostly Ego-scaled |
| **Acid** | mostly physical |
| **Neutral Mind** | entirely Ego-scaled |

Read that with the Ego column and the whole thing resolves into advice:

**If your Ego is high**, the two richest families are also the two that scale with you. Mental and
Temporal chipsets are the best slot-for-slot purchase in the mod for a caster, and it is not close.

**If your Ego is low**, ignore the top two entirely — you would be paying full price for a fraction
of the effect. **Ice is your family.** It sits near the top of vanilla's valuation *and* is mostly
physical, which is a combination nothing else manages. Lightning is the only family that asks
nothing of your Ego at all, and Blood and Neutral Body also lean physical.

**Neutral Mind sits at the bottom**, and that is worth reading carefully rather than as a warning.
Its mutations are cheap because they are narrow, not because they are bad — a narrow effect you
actually need is worth more than a broad one you do not. It is a poor chipset and can be a fine
single chip.

## Singles or chipsets, by how many slots you have

The trade is breadth against depth, and slot count decides it.

**One slot** — take a chipset, nearly always. One mutation is not a build, and three shallow ones
cover far more situations than one deep one. No playable genotype is in this position; it is where
every humanoid NPC sits, and where a True Kin lands after filling the other slot.

**Two slots** — one chipset for coverage and one strong single for the thing you actually want to be
good at. This is the True Kin shape, and it is the most flexible of the three.

**Several slots** — specialise. Stacked single chips beat spreading thin, because chipsets grant
their mutations at reduced levels and you are now paying that reduction several times over for
breadth you no longer need. This is the Psionic Adept's advantage and the reason the genotype plays
differently rather than just more.

Grades cut across all of this: basic, upgraded and perfected are the same mutation further along, so
upgrading a chip you already rely on deepens a build **without spending another slot**. When slots
are scarce, hunting grades beats hunting variety.

## What to look for as a run goes on

**Early**, you take what drops. A Psionic Adept's opening kit contains only the first chip of their
own family plus a couple of neutral ones
([FEATURES §7.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#71-starting-gear-18-new-tables)),
so it is an introduction rather than a foundation.

Those openers are not equal, and it is worth knowing which end you started at. A Fire Adept opens
with **Kindle** — the cheapest mutation in the entire catalogue by vanilla's pricing — while a
Mental Adept opens with **Sunder Mind**, near the top. If you took Fire, expect to replace your
starting chip sooner than most, and do not read its weakness as the system being weak.

**Later**, the four ceiling mutations above are what to keep an eye out for, and they are spread
across four different families, so no single affinity has a claim on them.

## None of this locks you in

The reason chip advice matters less than chargen advice: **chips come out again.** Nothing here is a
commitment. A chip you cannot use yet is inventory rather than a mistake, a build you regret is a
minute's work to undo, and a family that turns out not to suit you costs you nothing but the
looking.

Chips are also **drop-only** — none of them can be tinkered — so you cannot go and fetch the one you
want. Which means the honest version of all the advice above is: know what you are hoping for, and
build well out of what you are handed.

## One caveat before you commit to Acid

The corrosive gas chips grant a mutation class vanilla itself never grants, and I have not yet
established what they actually produce in play. It is being tracked as
[#226](https://github.com/vixygrey/qud-expanded-community-edition/issues/226). Until that is
settled I would not build a run around that family's gas line.

## Where to go next

- [How the chip system works](How-the-chip-system-works) — the mechanics underneath all of this
- [Choosing an affinity](Choosing-an-affinity) — the chargen decision, where Ego is settled
- [FEATURES §3.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#33-the-12-affinity-families)
  — every family, with the mutation levels each grade grants
- [FEATURES Appendix B](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-b--every-psionic-chip)
  — every chip in the mod
