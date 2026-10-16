# How the chip system works

Psionic chips are the reason I picked this fork up. They are equipment that grants **real, working
mutations**, the same mutations a mutant rolls at character creation, to genotypes that can never
mutate at all. A True Kin with a chip in is not approximating a mutation. They have one.

This page is about how that system behaves and what it asks of a build. Every figure, meaning grades,
tiers, mutation levels, prices and drop rates, is in the repository's feature reference:

- [FEATURES §3, the Chip Interface and psionic chips](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#3-the-chip-interface--psionic-chips)
- [FEATURES Appendix B, every psionic chip](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-b-every-psionic-chip)

## What a chip actually is

Mechanically a chip is a piece of armour. It goes in a Chip Interface slot, weighs nothing, and gives
no AV and no DV, so wearing one costs you nothing at all except the slot it sits in. Like any
artifact it turns up unidentified, so you will be carrying chips you cannot use for a while.

The fiction is doing real work here, and it is worth reading the item description rather than
skipping it. The chip integrates itself with your flesh and grants knowledge lost eons ago.
*"Removing the chip, however, removes your ability to recall the knowledge."*

That last clause is the whole design. **A chip is a loadout, not progress.** You do not learn
anything and you keep nothing. Take the chip out and the mutation goes with it, immediately. Which
cuts both ways, and the upside is the one people miss: your mutations are now *reconfigurable*. A
mutant picks their mutations once, at chargen, and lives with them for the rest of the run. You can
change your mind in a corridor.

## The slot

Chip Interface is a body part like any other, and how many you get depends on your genotype rather
than your affinity. See
[FEATURES §3.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#31-body-slots-bodiesxml).

**The Psionic Adept has four, a True Kin two, and a Mutated Human none.** That is the genotype's
whole relationship with the system: the Adept runs an entire build out of chips, a True Kin makes one
real choice alongside its cybernetics, and a mutant is outside the system because it does not need to
be inside it. Chips grant mutations to genotypes that cannot mutate, and a mutant can pick these same
mutations at character creation. More on that on [Genotypes](Genotypes).

The slot is merged into the base humanoid anatomy, which means **every humanoid NPC in the game has
one**. That merge is also why the mutant used to have one: it shares that anatomy, and inherited the
slot by accident rather than by design.

No creature is ever generated carrying a chip, but the slot is a real door: **hand a chip to a
humanoid follower and they will equip it and gain the mutation.** That was traced through the code
first and has since been confirmed in play. Both halves are separately switchable:

- **True Kin Chip Interface slots**, your own
- **Chip Interface slots on other humanoids**, everyone else's

Both are new-character options, decided when a body is built and not afterwards. See
[The options](The-options).

## The asymmetry that governs every chip decision

This is the part I would most want to know before building around chips, and it is not obvious from
anywhere in the game.

Qud sorts its mutations into physical and mental, and it scales the two differently. The mental
category is tied to Ego and the physical category is tied to no attribute at all. That is Qud's own
arrangement, not this mod's. But it lands hard here, because it means **half your chips care who is
wearing them and half do not.**

A mental chip in a high-Ego character is genuinely stronger than the same chip in a low-Ego one. A
physical chip is exactly as good in either. The mod compensates by granting physical mutations at
higher levels than mental ones: a physical chip hands you more, precisely because nothing will ever
amplify it afterwards. The grade-by-grade numbers are in
[FEATURES §3.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#32-how-chips-work).

Two practical consequences:

**Ego is a chip stat, and Willpower is too.** Ego sets how hard your mental chips hit. Willpower
modifies the cooldowns on activated abilities, and most of what a chip gives you *is* an activated
ability, so Willpower decides how often you get to use the thing at all. Neither of those is obvious
from a chip's description.

**A low-Ego character is not shut out, but they are steered.** Guardians take an Ego penalty, and
that costs them real potency on mental chips and nothing whatsoever on physical ones. It is not a
punishment so much as a signpost toward a particular half of the catalogue.

## The split runs through the families, unevenly

There are twelve affinity families, each with three single-mutation chips and a chipset. The full
list is in
[FEATURES §3.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#33-the-12-affinity-families),
which marks each mutation physical or mental. I checked every one of them against the game's own
mutation categories and the reference is accurate, so you can trust those marks.

What the reference does not say, because it is a table of mutations rather than a table of families,
is how lopsidedly they clump:

| | Families |
|---|---|
| **Entirely mental** | Force, Mental, Temporal, Neutral Mind, Neutral Spirit |
| **Entirely physical** | Lightning |
| **Mixed** | Fire, Ice, Light, Acid, Blood, Neutral Body |

That table is the most useful thing on this page. **Lightning is the only family that asks nothing of
your Ego**, which makes it the one family a Guardian can commit to without fighting their own stat
spread. And five families are entirely Ego-scaled, so a low-Ego character wearing those is paying
full price for a fraction of the effect.

If you are building a caster, the reverse holds and the whole catalogue is open to you, with the five
all-mental families being where your Ego bonus compounds hardest.

## Single chips against chipsets

Every family offers both, and they answer different questions.

A **single chip** gives you one mutation from that family, at the family's full strength for its
grade. A **chipset** gives you all three of its family's mutations at once, each at a reduced level.
Same slot either way.

So the trade is breadth against depth, priced in slots, and how it resolves depends entirely on how
many slots you have. With one slot, a chipset is often the better buy simply because one mutation is
not a build. With four, you can afford to specialise, and stacking strong single chips beats
spreading thin. The levels for each are in
[FEATURES §3.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#33-the-12-affinity-families).

Each comes in three grades, basic then upgraded then perfected, and the grade sets the mutation level
rather than adding anything new. A perfected chip is the same mutation as its basic counterpart,
further along.

## Where chips come from

**Explore for surviving knowledge, rather than shopping for a finished build.** Chips cannot be
tinkered. In qualifying procedural ruins and historical-site dungeon floors, sealed mnemonic
caskets preserve chips that can change what you choose to wear. A casket is ordinary lootable
storage, not a recipe, a service or a repeatable reward.

The older sources remain: special artifact contents in chests and loose artifact loot in random
encounters. Some vanilla True Kin castes can also roll a chip in their starting equipment.
Higher loot tiers unlock better grades, but neither a particular mutation nor a useful replacement
is guaranteed. The exact eligible locations, grade boundaries, probabilities and within-family
weights are in
[FEATURES §3.4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#34-chip-drop-rates).

A Psionic Adept also starts with chips, but only the first of their affinity's family plus a couple
of neutral ones. The opening kit is meant to introduce your affinity rather than sample the whole
catalogue. Every starting kit is listed in
[FEATURES §7.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#71-starting-gear-18-new-tables).

One consequence worth planning around: **you cannot choose the mutation a cache will contain.**
You can choose to search old ruins, but you still build out of what the world hands you. The
reconfigurability above makes that bearable. A chip you cannot use yet is not wasted, it is inventory.

## Turning it off

*Psionic chips in loot* stops new random chip supply. The artifact tables change immediately;
mnemonic caskets follow the setting when an eligible zone is generated. Switching it back on does
not refill old ruins. Existing caskets and chips stay, and direct Psionic Adept starting gear is
unaffected. None of this creates a crafting route.

The slot options are separate and are decided at character creation. See
[The options](The-options) and
[FEATURES §1.4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#14-psionic-adept-new).

## Where to go next

- [Building with chips](Building-with-chips) for what to actually put in the slots you have
- [Choosing an affinity](Choosing-an-affinity) for which of the eighteen Psionic Adept affinities to
  take
- [Genotypes](Genotypes) for who gets how many slots
- [FEATURES Appendix B](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-b-every-psionic-chip)
  for every chip in the mod, with its family, grade and mutation level
