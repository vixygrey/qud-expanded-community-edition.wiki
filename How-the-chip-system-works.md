# How the chip system works

Psionic chips are the reason I picked this fork up. They are equipment that grants **real, working
mutations** — the same mutations a mutant rolls at character creation — to genotypes that can never
mutate at all. A True Kin with a chip in is not approximating a mutation. They have one.

This page is about how that system behaves and what it asks of a build. Every figure — grades,
tiers, mutation levels, prices, drop rates — is in the repository's feature reference:

- [FEATURES §3 — the Chip Interface and psionic chips](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#3-the-chip-interface--psionic-chips)
- [FEATURES Appendix B — every psionic chip](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-b--every-psionic-chip)

## What a chip actually is

Mechanically a chip is a piece of armour. It goes in a Chip Interface slot, weighs nothing, and
gives no AV and no DV — so wearing one costs you nothing at all except the slot it sits in. Like any
artifact it turns up unidentified, so you will be carrying chips you cannot use for a while.

The fiction is doing real work here, and it is worth reading the item description rather than
skipping it. The chip integrates itself with your flesh and grants knowledge lost eons ago —
*"Removing the chip, however, removes your ability to recall the knowledge."*

That last clause is the whole design. **A chip is a loadout, not progress.** You do not learn
anything and you keep nothing. Take the chip out and the mutation goes with it, immediately. Which
cuts both ways, and the upside is the one people miss: your mutations are now *re-configurable*. A
mutant picks their mutations once, at chargen, and lives with them for the rest of the run. You can
change your mind in a corridor.

## The slot

Chip Interface is a body part like any other, and how many you get depends on your genotype rather
than your affinity — see
[FEATURES §3.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#31-body-slots-bodiesxml).
**The Psionic Adept has four, a True Kin two, and a Mutated Human none.** That is the genotype's
whole relationship with the system: the Adept runs an entire build out of chips, a True Kin makes one
real choice alongside its cybernetics, and a mutant is outside the system because it does not need to
be inside it — chips grant mutations to genotypes that cannot mutate, and a mutant can pick these
same mutations at character creation.

The slot is merged into the base humanoid anatomy, which means **every humanoid NPC in the game has
one**. That merge is also why the mutant used to have one: it shares that anatomy, and inherited the
slot by accident rather than by design. No creature is ever generated carrying a chip, so today that
is a door with nothing behind it — but it is a real door, and any future change or other mod that
populated it
would reach the entire world at once. Both halves are separately switchable:

- **your own Chip Interface slots** — the player's
- **Chip Interface slots on other humanoids** — everyone else's

Both are new-character options, so they are decided when a body is built and not afterwards. See
[FEATURES §13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does)
and
[§13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect--three-scopes).

## The asymmetry that governs every chip decision

This is the part I would most want to know before building around chips, and it is not obvious from
anywhere in the game.

Qud sorts its mutations into physical and mental, and it scales the two differently: the mental
category is tied to Ego, and the physical category is tied to no attribute at all. That is Qud's
own arrangement, not this mod's. But it lands hard here, because it means **half your chips care
who is wearing them and half do not.**

A mental chip in a high-Ego character is genuinely stronger than the same chip in a low-Ego one. A
physical chip is exactly as good in either. The mod compensates by granting physical mutations at
higher levels than mental ones — a physical chip hands you more, precisely because nothing will ever
amplify it afterwards. The grade-by-grade numbers are in
[FEATURES §3.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#32-how-chips-work).

Two practical consequences:

**Ego is a chip stat, and Willpower is too.** Ego sets how hard your mental chips hit. Willpower
modifies the cooldowns on activated abilities, and most of what a chip gives you *is* an activated
ability — so Willpower decides how often you get to use the thing at all. Neither of those is
obvious from a chip's description.

**A low-Ego character is not shut out, but they are steered.** Guardians take an Ego penalty, and
that costs them real potency on mental chips and nothing whatsoever on physical ones. It is not a
punishment so much as a signpost toward a particular half of the catalogue.

## The split runs through the families, unevenly

There are twelve affinity families, each with three single-mutation chips and a chipset — the full
list is in
[FEATURES §3.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#33-the-12-affinity-families),
which marks each mutation physical or mental. I checked every one of them against the game's own
mutation categories and the reference is accurate, so you can trust those marks.

What the reference does not say — because it is a table of mutations rather than a table of families
— is how lopsidedly they clump:

| | Families |
|---|---|
| **Entirely mental** | Force, Mental, Temporal, Neutral Mind, Neutral Spirit |
| **Entirely physical** | Lightning |
| **Mixed** | Fire, Ice, Light, Acid, Blood, Neutral Body |

That table is the most useful thing on this page. **Lightning is the only family that asks nothing
of your Ego**, which makes it the one family a Guardian can commit to without fighting their own
stat spread. And five families are entirely Ego-scaled, so a low-Ego character wearing those is
paying full price for a fraction of the effect.

If you are building a caster, the reverse holds and the whole catalogue is open to you — with the
five all-mental families being where your Ego bonus compounds hardest.

## Single chips against chipsets

Every family offers both, and they answer different questions.

A **single chip** gives you one mutation from that family, at the family's full strength for its
grade. A **chipset** gives you all three of its family's mutations at once, each at a reduced level.
Same slot either way.

So the trade is breadth against depth, priced in slots — and how it resolves depends entirely on how
many slots you have. With one slot, a chipset is often the better buy simply because one mutation is
not a build. With four, you can afford to specialise, and stacking strong single chips beats
spreading thin. The levels for each are in
[FEATURES §3.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#33-the-12-affinity-families).

Each comes in three grades — basic, then upgraded, then perfected — and the grade sets the mutation
level rather than adding anything new. A perfected chip is the same mutation as its basic
counterpart, further along.

## Where chips come from

**They drop, and that is the only way in.** No chip anywhere carries a tinkering recipe, and that is
deliberate rather than an oversight: it is what lets the *psionic chips in loot* option close the
supply completely. If tinkering were a route, switching the option off would leave a back door open
and the setting would be a half-measure.

Chips enter the world through the artifact tables, with higher tiers unlocking better grades — the
rates are in
[FEATURES §3.4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#34-chip-drop-rates).
Within a family every chip is equally likely and the chipset is the rarer result.

A Psionic Adept also starts with chips, but only the first of their affinity's family plus a couple
of neutral ones — the opening kit is meant to introduce your affinity rather than sample the whole
catalogue. Every starting kit is listed in
[FEATURES §7.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#71-starting-gear-18-new-tables).

One consequence worth planning around: because chips are drop-only, **you cannot go and get the one
you want.** You build out of what the world hands you, and the re-configurability above is what
makes that bearable — a chip you cannot use yet is not wasted, it is inventory.

## Turning it off

The whole economy is one checkbox. *Psionic chips in loot* takes chips out of the drop tables and,
since nothing can build them, out of the game. It applies immediately rather than needing a new
character, because population tables stay live after load — so you can switch it mid-run if the
chips are not for you. The slot options are separate and are decided at character creation. All of
it is in
[FEATURES §13](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does).

## Where to go next

- [Choosing an affinity](Choosing-an-affinity) — which of the eighteen Psionic Adept affinities to
  take, and how Ego, Willpower and Intelligence land on a chip-built character
- [FEATURES Appendix B](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-b--every-psionic-chip)
  — every chip in the mod, with its family, grade and mutation level
