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
- **A Chip Interface slot.** The slot is merged into the base humanoid anatomy, so a Mutated Human
  has one too. The whole psionic chip system is open to you — you are not locked out of it for not
  being an Adept, you simply have fewer slots to spend. [How the chip system
  works](How-the-chip-system-works) covers the rest.
- **Every weapon and armour family, at every tier**, in the drop tables from the start.
- **Six retuned skill trees**, and prices across the top of the economy pulled down.
- **A building in Joppa** with a becoming nook in it.

## What your own genotype gets

**Mutated Human** — more mutation points than vanilla gives, more skill points every level, a wider
hit-point roll, a standing reputation bonus with Joppa, and Menacing Stare on top of the shared
three. Figures in [FEATURES §1.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#12-mutated-human).

**True Kin** — more skill points per level, a steadier hit-point roll than vanilla, twice the
cybernetics licence points, and **two** Chip Interface slots rather than one. That last pairing is
the interesting one: more licence points and more chip slots make the True Kin the genotype this
mod changes most without changing what it is. [FEATURES §1.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#13-true-kin).

**Psionic Adept** — the new genotype, with the most chip slots and eighteen affinities to pick from.
It has [its own page](Choosing-an-affinity).

## Weapons and armour

Vanilla leaves a lot of its own weapon families unfinished — a line will exist in bronze and iron
and then simply stop, or exist one-handed and never two. **This mod finishes them**, across every
tier from bronze to zetachrome, with the stats falling out of the tier rather than being invented
for each one. It also adds classes vanilla never had: katanas, rapiers, halberds, greataxes,
greatswords, war hammers, greathammers and wristblades.

The theme worth knowing about is **Agility**. Vinereapers, halberds, rapiers, katanas and war
hammers all scale off Agility while keeping their tree's own skill — so Axe and Cudgel builds
become available to a character who could never have run them in vanilla. That is the single change
here most likely to alter what you build.

Armour fills empty space rather than extending it. **Vambraces** are a full tier line for the arm
slot, which vanilla only ever puts bucklers in. **Greatshields** trade dodge for the highest armour
values in the game. **Nanoweave and flexi** gear does the opposite, giving up armour for *positive*
dodge, which vanilla's metal armour never does. Weave cloaks now run the whole ladder rather than
stopping at ironweave.

Details in [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons) and
[§6.3](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#63-armor).

## Skills

Six trees are retuned, and nothing is removed. The change that matters most: **Axe and Cudgel
powers now accept Strength *or* Agility** for their attribute requirements, which is what opens
those trees to the Agility weapons above. Long Blades and Multiweapon Fighting get their
requirements eased. Tinkering's ladder is cheaper to climb, and Disassemble comes free with the
tree.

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
draws the same line. [FEATURES §6.7](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#67-ammo--arrows-and-shells-live-bullets-still-disabled).

## You can turn nearly all of it off

Eleven options sit in Qud's own options menu under **Mods**. If you want the weapons and armour but
not the chip economy, or vanilla's skill requirements back, or Joppa left alone, you can have that.

**When a change takes effect is the part people get caught by**, and it comes in three kinds. Some
apply immediately, some need a restart because Qud builds the thing once per session, and some are
read at character creation and cannot be changed in an existing save at all. Which is which is in
[FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect--three-scopes); every option and
its default is in [§13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does).

The Psionic Adept is deliberately outside all eleven. Its skills, reputation, chip slots and skill
points are what the genotype *is* rather than additions to a vanilla one, so there is no vanilla
behaviour to restore and switching them off would leave a genotype with nothing in it.

## Where to go next

- [Choosing an affinity](Choosing-an-affinity) — if you are rolling a Psionic Adept
- [How the chip system works](How-the-chip-system-works) — the chips, which are open to every
  genotype
- [Building with chips](Building-with-chips) — what to put in the slots you have
- [FEATURES §0](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#0-at-a-glance) — the whole mod on one screen, in figures
- [README](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/README.md) — installing, credits, and the compatibility detail
