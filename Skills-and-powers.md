# Skills and powers

Seven trees are retuned and **nothing is removed**. Three new powers are added, one each to Tactics,
Customs and Folklore, and the tinkering ladder.

Every threshold and every price is in
[FEATURES §4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#4-skills-skillsxml).

## Finesse, and why Agility characters were stuck

This is the single most important change in the mod for how a character plays, so it is worth
understanding rather than just buying.

In Caves of Qud, a melee weapon rolls **penetration** against a stat, and the damage die is rolled
once per penetration. So the stat a weapon penetrates with does not add damage, it *multiplies* your
whole output.

Vanilla uses Strength for that on every melee weapon in the game. Which means an Agility build pays
for accuracy and dodge and gets no damage scaling whatsoever. Agility helps you hit. It never helped
you hurt.

**Finesse is sold by all four melee trees.** A weapon carrying the finesse tag rolls penetration
against your Agility instead, when Agility is the higher of the two. Each such weapon says so in its
own description.

It is **not** every weapon in a tree. Daggers, knives, wristblades and spears in Short Blade; rapiers
and katanas in Long Blade; vinereapers and glaives in Axe; maces and quarterstaves in Cudgel. The
halberd and the war hammer are deliberately left off, because a halberd is not a finesse weapon in
any reading of the genre.

See [Weapons](Weapons) for what carries the tag.

## The retunes

**Axe and Cudgel powers now accept Strength or Agility** for their attribute minimums, with the
thresholds unchanged. That is what opens those two trees to a finesse character, and with Finesse
sold in both, the relaxation finally rewards the person who takes it.

**Long Blade and Multiweapon Fighting** get their requirements eased. *En Garde!* in particular used
to demand a high score in both stats at once, and now wants one of them.

**Two costs go up rather than down.** Butchery and Spicer cost more than vanilla charges, offsetting
the free Cooking and Gathering that every genotype now starts with. Reverse Engineer is the other
half of that offset.

**Tinkering is otherwise vanilla's, deliberately.** An earlier version of this mod lowered the Tinker
gates and made Disassemble free, and nothing anywhere recorded why. An undocumented cut is a defect
rather than a feature, so those are vanilla's numbers again.

Both halves of the retune are optional and under separate switches, because their scopes differ:
costs apply immediately, requirements need a restart.

## Three new powers

### Wary, in Tactics

Every time you enter a cell you search again, with a bonus, for hidden things in that cell and the
eight around it.

This is for anyone tired of walking over the same tile three times to find what is under it. It is a
second look, taken automatically, at the moment you arrive.

[FEATURES §46](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#46-wary--a-second-look-vixy_tacticswary).

### Take the Measure, in Customs and Folklore

Examine a creature and learn how their faction actually regards you, and what they personally hold
against you.

**The gap this fills is resolution, not absence.** Qud does tell you how something feels about you.
It renders it through a five-value step, so an enormous span of reputation, from nearly hated to
nearly allied, collapses into the single word *Neutral*. You cannot tell whether you are one favour
from friendship or one insult from a fight.

This reads the real numbers, including the personal ledger described in
[What people make of you](What-people-make-of-you).

[FEATURES §59](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#59-take-the-measure-coreskillsxml-vixy_customsregard).

### What lies past sharp

Six item upgrades ship in Caves of Qud **complete**: the gate is written, the effect works, and the
presentation is finished so the item reads correctly. Every one of them carries a comment from the
developers saying it is not used in the base game. The only missing piece was any way to reach them.

Four of them are genuine second rungs on ladders whose first rung you can already tinker today, and
those four are now teachable by named people rather than dropped in a table.

See [Keeping your gear working](Keeping-your-gear-working).

[FEATURES §45](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#45-what-lies-past-sharp-vixy_teachupgrade-vixy_upgradediskfilter).

## Three skills free at the start

Staunch Wounds, Cooking and Gathering, and Meal Preparation. The last one needs the first to
function, which is why both are granted rather than only the useful-sounding one.

Mutated Humans also get Menacing Stare.

## Where to go next

- [Weapons](Weapons) for which weapons carry the finesse tag
- [Keeping your gear working](Keeping-your-gear-working) for the upgrade ladder
- [Genotypes](Genotypes) for the skill points each one gets
- [The options](The-options) for the two switches that control the retunes
