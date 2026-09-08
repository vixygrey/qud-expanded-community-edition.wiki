# Weapons

By sheer volume this is the largest thing the mod does, and one change inside it is the most likely
of anything here to alter what you build. Every figure, tier, damage, penetration, weight and price,
is in [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons).

## Two different things were done

Worth telling apart, because they answer different complaints about vanilla.

**Families that existed and stopped short were finished.** Qud has a habit of giving a weapon line
bronze and iron and then simply not continuing, or offering it one-handed and never two. Those lines
now run the whole ladder, from bronze to zetachrome, so a weapon you liked early does not quietly
stop being an option. Vinereapers, maces, war hammers and the two-handed long swords are all in this
group.

**The vinereaper is the exception worth knowing.** Vanilla stops it at iron and steel, and above
those it is **tinkerable rather than lootable**. A carbide vinereaper is something you build, not
something you find. The vibro vinereaper is still found, because it is a powered device that happens
to be shaped like one.

**Families Qud never had at all were added**: greataxes, halberds, katanas, rapiers, wristblades and
greathammers, plus three two-handed finesse lines, **glaives** for Axe, **spears** for Short Blades
and **quarterstaves** for Cudgel. I checked each against the game's own blueprints and vanilla has
none of them.

The three finesse lines exist for one reason: before them, an Agility character in those trees had
nothing two-handed to swing. Short Blades is the finesse tree and had no two-handed weapon at all.

In both cases the stats are **derived rather than invented**. Tier decides the material, and the
material decides the numbers, on a curve that runs the length of the game. So a new steel halberd is
not somebody's opinion about how good a halberd should be. It is what the tier says, which is the
whole reason the original mod's conventions were worth keeping.

## Finesse, which is the real story

Vanilla rolls **penetration** against Strength for every melee weapon in the game, and the damage die
is rolled once per penetration, so Strength does not merely add damage, it multiplies it. An Agility
build pays for accuracy and dodge and gets no damage scaling at all. That is why "an Agility axe
character" was never really a build.

**Finesse** is the fix. It is a skill power and every melee tree sells its own copy. Buy it, and
weapons in that tree carrying the `Finesse` tag roll penetration against your **Agility** modifier
whenever Agility is the higher of the two.

| Tree | Weapons carrying the tag |
|---|---|
| **Short Blade** | daggers, knives, wristblades, spears |
| **Long Blade** | rapiers, katanas |
| **Axe** | vinereapers, glaives |
| **Cudgel** | maces, quarterstaves |

**It is not every weapon in a tree**, and the omissions are deliberate. The halberd, the war hammer
and the greathammer do not carry it. Those are the weapons whose Agility scaling was hardest to
justify by genre, and the case for finesse was always about the *tree* rather than about them.
Vanilla calls the vinereaper a crescent for scything watervine, which is a sickle, and a sickle is a
finesse weapon in the tabletop rules this mod reasons against. The mace family gives Cudgel the same.
Each tree turned out to have a legitimate finesse weapon. It just was not the one the mod first
picked.

**The price is the point.** Agility already buys melee accuracy and DV, so handing it penetration for
free would make every other melee stat pointless. A real skill-point cost and a real Agility
requirement, once per tree, is the trade.

Worth knowing before you spend chargen points rather than after: the Axe and Cudgel powers now accept
**Strength or Agility**, so a fast character can reach Cleave, Dismember, Bludgeon and Slam, and with
Finesse in those trees, actually hurt something with them. See
[Skills and powers](Skills-and-powers).

## One hand or two

Most families now offer both, which is the choice vanilla often did not give you.

The trade is consistent across the mod: **two-handed variants hit harder and penetrate better**,
one-handed variants keep vanilla's penetration and leave your other hand free. So it is the familiar
question, a shield or a second weapon or more force, asked in families where it could not previously
be asked at all.

Worth pairing with the armour side of the same decision. Greatshields give the highest armour values
in the game and want a hand to hold them, so a two-handed weapon and a greatshield are competing for
the same slot.

## Vibro weapons are a separate proposition

Eleven of them: battle axe, greataxe, vinereaper, halberd, glaive, greatsword, rapier, katana, spear,
quarterstaff and wristblade. They all sit at the same tier, cost the same, and run on an energy cell,
spending charge with every swing. Their penetration is not a fixed number. It is set to whatever the
target's armour happens to be.

**None of them appears in a single drop table.** I checked every population table in the mod and
there is not one entry. You will never find one, never buy one, and never take one off a corpse.

They are **tinker-only**, and all eleven are buildable. So a vibro weapon is a plan rather than a
find: if you want one, that is a Tinkering investment you make deliberately, and no amount of looting
will substitute.

## What this does to a run

Early on the effect is mostly that your weapon line continues. The thing you picked in Joppa has a
steel version, then a carbide one, rather than being replaced by whatever the tables happen to offer.

Later it is the opposite. The top of the price curve is deliberately flattened, so high-tier weapons
are attainable rather than theoretical, and the choice between them is about what you want the weapon
to *do* rather than what you can afford.
[FEATURES §9](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#9-economy--value-curve) has the curve.

Weapons wear out now, at a rate you can set or switch off. See
[Keeping your gear working](Keeping-your-gear-working).

## Where the numbers are

- [FEATURES §6.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-melee-weapons) for every family and every tier, with damage,
  penetration, weight and price
- [FEATURES §9](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#9-economy--value-curve) for the value curve and where it is bent
- [FEATURES Appendix A](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#appendix-a--every-merged-vanilla-melee-weapon) for every
  vanilla weapon this mod retunes
- [Armour](Armour) for the other half of the hand-slot decision
- [Effect ammunition](Effect-ammunition) if you would rather shoot things
