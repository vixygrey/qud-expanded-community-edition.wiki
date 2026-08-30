# What this mod changes

The mod is named for its headline genotype, and so is most of this wiki so far. That gives a
misleading impression, so this page exists to correct it: **the Psionic Adept is the smallest part
of what you installed.** The weapons, the armour, the chips, the retuned skill trees, the prices and
the building in Joppa all reach whatever you happen to be playing. If you never roll an Adept at
all, nearly everything here still applies to your run.

## Two things before your first run

**Start a new character.** Some identifiers changed while this fork was being built, and Qud writes
those into save files, so an existing save will not pick the mod up correctly. Saves from Mura's
original will not carry across either.

**Do not enable this and the original *Caves of Qud Expanded* at the same time.** A fork defines the
same things its parent does, so the two collide and the result is undefined — whichever loads first
wins. Pick one. The other two mods in the family, *The Grand Bazaar* and *Experience Curve Beta*,
are unaffected and fine to run alongside. The full reasoning, and how that was checked, is in the
[README](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/README.md#compatibility-with-the-other-expanded-mods).

## What every character gets

Whatever genotype you pick, from the moment you start:

- **Three skills free** — Staunch Wounds, Cooking and Gathering, and Meal Preparation. The last one
  needs the first to function, which is why both are granted rather than just the useful-sounding
  one.
- **Every weapon and armour family, at every tier**, in the drop tables from the start.
- **Seven retuned skill trees**, and prices across the top of the economy pulled down.
- **Finesse**, sold by all four melee trees, which is what lets an Agility character get damage out
  of a blade rather than only accuracy.
- **A building in Joppa** with a becoming nook in it.

## What your own genotype gets

**Mutated Human** — more mutation points than vanilla gives, more skill points every level, a wider
hit-point roll, a standing reputation bonus with Joppa, and Menacing Stare on top of the shared
three. **No Chip Interface slot**: chips exist for genotypes that cannot mutate, and this one can
pick the same mutations at chargen. Figures in [FEATURES §1.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#12-mutated-human).

**True Kin** — more skill points per level, a steadier hit-point roll than vanilla, twice the
cybernetics licence points, and **two** Chip Interface slots, which no other playable genotype but
the Adept has at all. That last pairing is
the interesting one: more licence points and more chip slots make the True Kin the genotype this
mod changes most without changing what it is. [FEATURES §1.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#13-true-kin).

**Psionic Adept** — the new genotype, with the most chip slots and eighteen affinities to pick from.
It has [its own page](Choosing-an-affinity).

## Weapons and armour

Vanilla leaves a lot of its own weapon families unfinished — a line will exist in bronze and iron
and then simply stop, or exist one-handed and never two. **This mod finishes them**, across every
tier from bronze to zetachrome, with the stats falling out of the tier rather than being invented
for each one. It also adds classes vanilla never had: katanas, rapiers, halberds, greataxes,
greatswords, war hammers, greathammers and wristblades — and three two-handed finesse lines,
**glaives**, **spears** and **quarterstaves**, one for each melee tree that had none.

The theme worth knowing about is **Agility**, and it now has a name: **Finesse**. Buy it in a melee
tree for 250 skill points at Agility 19, and the weapons in that tree carrying the `Finesse` tag roll
penetration against Agility instead of Strength — which is what turns Agility from a stat that helps
you hit into one that helps you hurt. All four melee trees sell it. [Weapons](Weapons) has the list
of which weapons carry the tag, and it is not every weapon in a tree.

Armour fills empty space rather than extending it. **Vambraces** are a full tier line for the arm
slot, which vanilla only ever puts bucklers in. **Greatshields** trade dodge for the highest armour
values in the game. **Nanoweave and flexi** gear does the opposite, giving up armour for *positive*
dodge, which vanilla's metal armour never does. Weave cloaks now run the whole ladder rather than
stopping at ironweave.

Details in [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons) and
[§6.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#63-armor).

## Skills

Seven trees are retuned, and nothing is removed. The change that matters most: **Axe and Cudgel
powers now accept Strength *or* Agility** for their attribute requirements, which is what opens
those trees to the Finesse weapons above — and with Finesse now sold in both, that relaxation
finally rewards the character who takes it. Long Blades and Multiweapon Fighting get their
requirements eased.

**Tinkering is vanilla's**, deliberately. An earlier version of this mod lowered the Tinker I/II/III
attribute gates and made Disassemble free; nothing anywhere recorded why, and an undocumented cut is
a defect rather than a feature, so those are vanilla's numbers again. *Reverse Engineer* costing 200
instead of 100 is the one Tinkering change that stayed, and it is the other half of the Cooking
offset below.

The one cost is deliberate: Butchery and Spicer cost more than vanilla charges, offsetting the free
Cooking and Gathering everybody now starts with. [FEATURES §4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#4-skills-skillsxml).

## Prices

The top of the price curve is flattened, so late-tier gear is something you can actually buy rather
than something you theoretically could. Every grenade in the game is repriced to a flat rate by
grade. [FEATURES §9](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#9-economy--value-curve).

## The building in Joppa

A walled amenity building near Argyve's workshop, and it is more useful than "a house" suggests. It
holds a bed, storage, an oven and a few furnishings — but the real content is **a becoming nook and
a cybernetics rack, in Joppa, from turn one.** For a True Kin with doubled licence points, or an
Adept, that removes a long early journey from the start of every run.
[FEATURES §8](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#8-world-changes--joppa-jopparpm).

## Ammunition that does something

Mura wrote a file of effect arrows and shells years ago and had to disable all of it when a Qud
change broke it. Most of it is back: arrows that freeze, burn, blind, gas or mire what they hit,
shotgun shells that do the same across a spread, and a slug that rusts what the target is carrying.
Some of the originals were cut rather than revived, because the mechanism genuinely does not survive
being fired. [Effect ammunition](Effect-ammunition) covers what to load and when.

The shells are craftable and the arrows are not, which is not an oversight — Tinkering is Qud's
artifact skill, and a cartridge is recovered technology in a way a fletched stick is not. Vanilla
draws the same line. [FEATURES §6.7](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#67-ammo--arrows-shells-and-one-slug-live-bullets-cut).

## The people you meet stopped sounding alike

Qud names most of the humans it generates from a pool of syllables, and the pool is small — 29
openings and 24 endings. That is about 93,500 whole names, so it is almost never the *name* you
notice repeating. It is the syllable: there is a coin-flip chance of meeting a second person whose
name opens the same way inside seven introductions.

So the openings and endings are wider now — 68 and 36 — and the middle syllables are left nearly
alone, because the middle is not where you notice it. A repeated opening now takes eleven
introductions to become likely rather than seven.

The second half of this is one I did not expect to find. **Qud already rolls a gender for almost
everyone it generates** — 117 of the 126 human blueprints are a male-or-female coin flip — and then
ignores it completely when naming them. Vanilla's endings are 23 hard stops out of 24, so every
villager ends up sounding the same way regardless of who they are.

Names now follow the gender the game had already given someone. Women draw mostly from open,
vowel-final endings; the genders that are neither draw from an even mix. It is a lean rather than a
rule — about one name in five still takes a hard ending, so a name never states someone's gender
outright.

**What this does not touch**, which is most of the game: anyone written by hand keeps their name, so
Mehmet, Argyve and Barathrum are exactly as they were. Snapjaws, robots, animals, plants, Templars
and Mechanimists all have their own syllable pools and never touched this one. Village and site
names come from a separate pool again. And your own character's random name is generated before the
game knows anything about you, so it is unaffected either way — type one in if you want a particular
sound.

Both halves are separate options, both on by default, and switching either off restores vanilla
exactly. [FEATURES §15](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#15-name-pools-namingxml).

## You can say who your character is

Qud has thirteen genders. It has a separate pronoun system on top of them, with neopronoun sets
written out in full. It has grammar tables for every one — what a stranger calls you, what your
sibling is, what your parent is. All of it is **switched off**, and has been for as long as the game
has shipped it: character creation never offers the choice, so the game quietly rolls a gender for
you from four options and moves on.

Character creation now asks. Two rows, between **Name** and **Pet**:

**Gender** offers thirteen. Vanilla's four — male, female, neuterperson, nonspecific — plus nine this
mod makes reachable:

| | |
| --- | --- |
| ey / em / eir | already written into the game, hidden behind one attribute |
| xe / xem / xyr | shipped as pronouns, never offered as a gender |
| ze / zir / zir | the same |
| sie / hir / hir | the same |
| fae / faer / faer | new |
| e / em / eir | new (Spivak — one letter from ey/em, and a distinct set) |
| ve / ver / vis | new |
| per / per / pers | new |
| ne / nem / nir | new |

**Pronoun Set** offers fourteen, and defaults to *from gender*, which is what you want unless you
want something else. Qud tracks the two separately, so you can take one gender's grammar and another
set of pronouns.

Every gender added here uses the game's own words for a person — `person`, `child`, `friend`,
`sibling`, `parent` — because Qud had already written them for `ey/em` and there was no reason to
invent different ones.

**The hindren third gender is deliberately not on the list.** It is called *hartind*, its word for a
child is *faun*, and it belongs to them rather than to everyone. Its pronouns are they/them, which
the list already offers.

Both rows are options and both are on by default. Turning them off hides the rows and the game picks
for you again, as vanilla does. A character who already has a gender keeps it either way.

## How your own name sounds

The naming changes above use the gender the game gave someone. That works for everyone in Qud except
you, because your name is generated *before* your character exists — there is nothing to look at when
it picks one.

So there is an option for it instead: **Masc** for the hard-stopped endings vanilla has always used,
**Femme** for the open, vowel-final ones, or **Random**, which splits evenly between those two and a
mixed pool and is what you get if you never touch it.

**Re-rolling in character creation follows it**, so you can keep pressing until you like what you
see, and whichever name you were shown is the one you keep. Leave the Name row on `<random>` and it
applies when you enter the world.

**It follows you afterwards too.** Renaming yourself in game draws from the same pool rather than
from whatever your gender would suggest — that was the point of making it a separate choice — and
changing the option mid-run takes effect on your next rename.

It changes nothing about anyone else in the world, and it does nothing at all if you type a name in,
which remains the surest way to get the one you want.

## You can turn nearly all of it off

Twenty-four options sit in Qud's own options menu under **Mods**. If you want the weapons and armour but
not the chip economy, or vanilla's skill requirements back, or Joppa left alone, you can have that.

**When a change takes effect is the part people get caught by**, and it comes in three kinds. Some
apply immediately, some need a restart because Qud builds the thing once per session, and some are
read at character creation and cannot be changed in an existing save at all. Which is which is in
[FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect--three-scopes); every option and
its default is in [§13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does).

The Psionic Adept is deliberately outside all twenty-four. Its skills, reputation, chip slots and skill
points are what the genotype *is* rather than additions to a vanilla one, so there is no vanilla
behaviour to restore and switching them off would leave a genotype with nothing in it.

## Where to go next

- [Mutations](Mutations) — the three physical mutations this fork adds
- [The world around you](The-world-around-you) — what changed outside your pack
- [Choosing an affinity](Choosing-an-affinity) — if you are rolling a Psionic Adept
- [How the chip system works](How-the-chip-system-works) — the chips, which are open to every
  genotype
- [Building with chips](Building-with-chips) — what to put in the slots you have
- [FEATURES §0](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#0-at-a-glance) — the whole mod on one screen, in figures
- [README](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/README.md) — installing, credits, and the compatibility detail
