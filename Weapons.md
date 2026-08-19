# Weapons

By sheer volume this is the largest thing the mod does, and one change inside it is the most likely
of anything here to alter what you build. Every figure — tier, damage, penetration, weight, price —
is in [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons).

## Two different things were done

Worth telling apart, because they answer different complaints about vanilla.

**Families that existed and stopped short were finished.** Qud has a habit of giving a weapon line
bronze and iron and then simply not continuing, or offering it one-handed and never two. Those lines
now run the whole ladder — bronze, iron, steel, carbide, folded carbide, fullerite, crysteel,
flawless crysteel, zetachrome — so a weapon you liked early does not quietly stop being an option.
Vinereapers, maces, war hammers and the two-handed long swords are all in this group.

**Families Qud never had at all were added**: greataxes, halberds, katanas, rapiers, wristblades and
greathammers. I checked each of those against the game's own blueprints and vanilla has none of
them.

In both cases the stats are **derived rather than invented**. Tier decides the material, and the
material decides the numbers, on a curve that runs the length of the game. So a new steel halberd is
not somebody's opinion about how good a halberd should be — it is what the tier says, which is the
whole reason the original mod's conventions were worth keeping.

## The Agility change, which is the real story

Several of these families **scale off Agility while keeping their own tree's skill**. That sounds
like a footnote and is not.

| Tree | Agility weapons |
|---|---|
| **Axe** | vinereapers, halberds |
| **Long Blades** | katanas, rapiers |
| **Cudgel** | war hammers, greathammers |

All three of those are Strength trees in vanilla. An Agility character could buy into them, but
every weapon they would actually swing scaled off a stat they had not raised, so in practice the
trees were closed. **Now they are not.** Cleave, Dismember, Hook and Drag, Bludgeon, Conk, Backswing
— an Agility build can reach all of it and hit with the weapon too.

If you have ever wanted to play a fast character with an axe, this is the change that lets you, and
it is worth knowing before you spend your chargen points rather than after.

(Wristblades scale off Agility as well, but they sit in Short Blades, which is an Agility tree
already. Nothing unusual is happening there.)

## One hand or two

Most families now offer both, which is the choice vanilla often did not give you.

The trade is consistent across the mod: **two-handed variants hit harder and penetrate better**,
one-handed variants keep vanilla's penetration and leave your other hand free. So it is the familiar
question — a shield, or a second weapon, or more force — asked in families where it could not
previously be asked at all.

Worth pairing with the armour side of the same decision: greatshields give the highest armour values
in the game and want a hand to hold them, so a two-handed weapon and a greatshield are competing for
the same slot.

## Vibro weapons are a separate proposition

Eight of them — battle axe, greataxe, vinereaper, halberd, greatsword, rapier, katana and
wristblade. They all sit at the same tier, cost the same, and run on an energy cell, spending charge
with every swing. Their penetration is not a fixed number: it is set to whatever the target's armour
happens to be.

**None of them appears in a single drop table.** I checked every population table in the mod and
there is not one entry. You will never find one, never buy one, and never take one off a corpse.

They are **tinker-only**, and all eight are buildable. So a vibro weapon is a plan rather than a
find: if you want one, that is a Tinkering investment you make deliberately, and no amount of
looting will substitute.

## What this does to a run

Early on the effect is mostly that your weapon line continues — the thing you picked in Joppa has a
steel version, then a carbide one, rather than being replaced by whatever the tables happen to
offer.

Later it is the opposite: the top of the price curve is deliberately flattened, so high-tier weapons
are attainable rather than theoretical, and the choice between them is about what you want the
weapon to *do* rather than what you can afford.
[FEATURES §9](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#9-economy--value-curve) has the curve.

## Where the numbers are

- [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons) — every family, every tier, with damage,
  penetration, weight and price
- [FEATURES §9](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#9-economy--value-curve) — the value curve and where it is bent
- [FEATURES Appendix A](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-a--every-merged-vanilla-melee-weapon) — every
  vanilla weapon this mod retunes
- [What this mod changes](What-this-mod-changes) — the rest of what you installed
- [Effect ammunition](Effect-ammunition) — if you would rather shoot things
