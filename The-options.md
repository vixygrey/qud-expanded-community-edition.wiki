# The options

Twenty-four options live in Qud's own options menu, under **Mods**. Each one explains itself at length in
the menu — that help text is the authoritative description of what a single option does, and every
default and scope is tabulated in
[FEATURES §13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does).

So this page does not go through them one at a time. It covers the things you cannot see from
inside the menu: which ones to decide **before** you roll, which one you cannot take back, which two
should be changed together, and what a few whole-run setups look like.

## If you change nothing, you get the mod

Every option ships set to what this mod has always done. That is deliberate rather than incidental
— the fork holds itself to making every option's default reproduce established behaviour, so
installing it and touching nothing gives you the mod as it was, and each switch is a way to take
something *out*.

**Two options break that rule on purpose, and both default off.**

*Starting reputation bonus* hands a Mutated Human standing with Joppa and attaches nothing to it — no
content, no cost, no decision. A change like that should be something you ask for rather than
something you have to notice and opt out of.

*Graded burden* is off for a different reason: it is a genuinely new opinion rather than something
this mod has always done. Vanilla has one carrying-weight threshold — under it nothing happens, over
it you cannot move — so the best play is to sit just below the line forever and never think about it.
Graded burden puts three bands underneath that cliff, costing DV and then Quickness as you fill up,
so weight is a gradient you feel coming. Switch it on if you want encumbrance to be a decision.

## Decide these before you roll

This is the part that catches people, and it is worth two minutes before a new run rather than an
hour of confusion during one.

Some options are read **once**, at character creation or when a piece of the world is first built,
and are then baked into the save. Changing one later does nothing at all to a character who already
exists — no warning, no error, it simply has no effect. Set these first:

- Mutated Human mutation points
- extra starting skills
- starting reputation bonus
- True Kin Chip Interface slots
- Chip Interface slots on other humanoids
- home base building in Joppa
- choose your gender at character creation
- choose your pronouns at character creation

One is read **once per session** rather than once per character: *eased skill requirements*. Qud
builds each power's requirement list when it first needs it and keeps it for as long as the game is
running, so this one takes a **restart** — not a new character, just a relaunch.

Everything else is **live**. Chip drops and skill point prices change what happens from that moment
on, and the two level-up options apply from your next level, because those are rolled fresh each
time rather than fixed at creation.

**Two of the character-creation options are the strictest kind of read-once.** *Choose your gender*
and *choose your pronouns* decide whether those rows appear at all, so they are read while character
creation is being drawn — switching either on halfway through a run does nothing until you start a
new character.

*How your own random name sounds* is not one of them, despite living next to them. It applies every
time the game rolls a name for you: re-rolling in character creation, and renaming yourself later.
Change it mid-run and your next rename uses the new choice. It does nothing at all if you type a
name in.

The two naming options — *wider name pools* and *gendered name endings* — are live in a way worth
spelling out: they change how the **next** person is named, and nobody you have already met is
renamed. A name is written onto a character when they are first generated and stays there, so a
village you have already walked into keeps the names it had. Switch them off and the villages you
find afterwards are named exactly as vanilla names them.

Which is which, and the mechanism behind each, is in
[FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect--three-scopes).

## One of them is a one-way door

**The Joppa building is the only option you cannot reverse.** Turning it off removes the building
the next time you enter Joppa and puts the ground back. Turning it on again afterwards does *not*
rebuild it — the building is map data, and once a save has removed it, it is gone from that save
permanently.

Nothing else here behaves that way. If you are unsure, leave it on: an unwanted building costs you
nothing but a few cells of Joppa, and the choice stays open.

## Two options that belong together

The menu tells you this from one side only, so it is easy to meet it going the other way.

**Extra starting skills** gives every genotype Cooking and Gathering plus Meal Preparation free.
**Retuned skill point costs** makes Butchery and Spicer more expensive than vanilla — and that
increase exists specifically to pay for the free skills above. It is an offset, not an independent
balance change.

So if you turn the starting skills **off**, turn the retuned costs off as well. Otherwise you are
paying the price of a thing you no longer receive. The reverse is fine: keeping both on is the
intended pairing, and it is the default.

## Setups worth knowing

| What you want | What to change |
|---|---|
| The mod as it has always been | Nothing |
| The weapons, armour and genotypes, without the chip economy | Turn off *psionic chips in loot*. Chips cannot be tinkered, so this closes the supply completely. On a True Kin, *True Kin Chip Interface slots* removes the slots as well |
| Vanilla's character power, with the mod's content | Turn off *extra skill points*, *extra starting skills*, *retuned skill point costs* and *eased skill requirements*, and set the mutation point and hit point options to vanilla's values. Note that *eased skill requirements* covers the Axe, Cudgel, Long Blade and Multiweapon powers only — Tinkering's requirements are vanilla's either way |
| Joppa untouched | Turn off *home base building in Joppa* — before you start, and knowing you cannot undo it |
| The mod exactly as version 2.2 shipped | Set the Mutated Human hit points option to the middle choice, which is what 2.2 actually shipped rather than what it documented |
| No chip slots on anyone but you | Turn off *Chip Interface slots on other humanoids*. No creature is ever generated carrying a chip, so this is about what a future version or another mod could do rather than about anything happening now |
| Vanilla's character creation | Turn off *choose your gender* and *choose your pronouns*. The rows disappear and the game rolls a gender for you from four, as it always has |
| Vanilla's names back | Turn off *wider name pools* and *gendered name endings*. Either one alone is meaningful: the first restores vanilla's syllable pools while leaving names gendered, the second makes naming gender-blind while keeping the wider pools |

## Why the Psionic Adept is in none of this

Every option above governs a Mutated Human or a True Kin, and none of them touches the Psionic
Adept. That is not an oversight.

The others are vanilla genotypes with mod changes layered on top, so every switch has a vanilla
value to fall back to. The Adept **is** the mod. Its skills, its reputation, its chip slots and its
skill points are not additions to something that existed before — they are the whole genotype, and
there is nothing underneath them to restore. Switching them off would not give you a vanilla
character, it would give you an empty one.

The consequence worth knowing: if you turn the chip economy off and then roll an Adept, they still
start with their affinity's chips, because a subtype with no chips is a subtype with nothing to
use.

## Where the detail is

- [FEATURES §13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does) — every option, its type, its
  default and what it governs
- [FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect--three-scopes) — the three
  scopes and why each option falls where it does
- [What this mod changes](What-this-mod-changes) — what the options are switching on and off
- The in-game help text for each option, which is longer than any summary here and is written to be
  read at the moment you are deciding
