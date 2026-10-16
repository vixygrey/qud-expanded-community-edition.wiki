# The options

Thirty-eight options live in Qud's own options menu, under **Mods**. Each one explains itself at
length in the menu, and that help text is the authoritative description of what a single option
does. Every default and scope is tabulated in
[FEATURES §13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does).

So this page does not go through them one at a time. It covers what you cannot see from inside the
menu: which to decide **before** you roll, which one you cannot take back, which two belong together,
which two can get you killed, and what some whole-run setups look like.

## If you change nothing, you get the mod

Every option that is **on** ships set to what this mod has always done. That is deliberate rather
than incidental: the fork holds itself to making an option's default reproduce established
behaviour, so installing it and touching nothing gives you the mod as it was, and each switch is a
way to take something out.

**The ones that are off are a different category entirely.** They are not features held back. They
are things Caves of Qud does not do, and this fork will not turn a game into a different game without
being asked. Roughly a third of the list is like this now, and it is where most of the mod's recent
work has gone.

## The two exceptions among the on-by-default options

*Starting reputation bonus* hands a Mutated Human standing with Joppa and attaches nothing to it: no
content, no cost, no decision. A change like that should be asked for rather than opted out of.

*Graded burden* is off for a different reason. It is a genuinely new opinion rather than something
this mod has always done. See [Carrying it all](Carrying-it-all).

## What is off, and where to read about it

| Off by default | Page |
|---|---|
| you have to sleep | [Sleep and tiredness](Sleep-and-tiredness) |
| heavy blows leave wounds that rest will not close | [Injury and illness](Injury-and-illness) |
| graded burden | [Carrying it all](Carrying-it-all) |
| kill enough of one people and they send someone | [Reputation and its consequences](Reputation-and-its-consequences) |
| carrying a fortune attracts attention | [Reputation and its consequences](Reputation-and-its-consequences) |
| peoples send bands to places that fall empty | [Reputation and its consequences](Reputation-and-its-consequences) |
| people you shared water with remember you | [The water ritual](The-water-ritual) |
| the water ritual is a relationship | [The water ritual](The-water-ritual) |
| killing a water-sibling costs everything | [The water ritual](The-water-ritual) |
| the Six Day Stilt is more of a market | [Trade and merchants](Trade-and-merchants) |
| experience follows the gap in tiers | below |
| starting reputation bonus | above |

*Weapon wear* is the odd one out: it is a **slider**, not a switch, and it ships at normal rather
than off. Set it to zero to have vanilla's behaviour back. See
[Keeping your gear working](Keeping-your-gear-working).

*Experience follows the gap in tiers* pays by how far above or below you a kill was. Every tier it
changes pays **more** than vanilla does, so it makes levelling faster, which is why it is off.

## Two of them can get you killed

*Kill enough of one people and they send someone* and *carrying a fortune attracts attention* both
send people who are near your level and intend to kill you. You are warned when they pick up your
trail, and leaving the area loses them.

**On Classic, where death is permanent, decide about those two deliberately.** Everything else on
this page costs you a bad night or a worse price. These two cost runs.

## Decide these before you roll

Some options are read **once**, at character creation or when a piece of the world is first built,
and are then baked into the save. Changing one later does nothing at all to a character who already
exists. No warning, no error, it simply has no effect. Set these first:

- Mutated Human mutation points
- extra starting skills
- starting reputation bonus
- True Kin Chip Interface slots
- Chip Interface slots on other humanoids
- home base building in Joppa
- choose your gender at character creation
- choose your pronouns at character creation

**Two must be set before starting a world:** *sultans carry the consequences of history* and
*sultans leave relics where history happened*. Both run during world generation. An existing world
keeps the history and relic placement it was created with.

**Three are read once per session** rather than once per character, so they need a **restart** and
not a new character: *eased skill requirements*, *plainer relic names* and *the Six Day Stilt is more
of a market*. Qud builds each of those things when it first needs them and keeps what it built.

Everything else is **live**.

**Two of the character-creation options are the strictest kind of read-once.** *Choose your gender*
and *choose your pronouns* decide whether those rows appear at all, so they are read while character
creation is being drawn. Switching either on halfway through a run does nothing until you start a
new character.

*How your own random name sounds* is not one of them, despite sitting next to them. It applies every
time the game rolls a name for you, including renaming yourself later. See
[Who your character is](Who-your-character-is).

The naming changes are live in a way worth spelling out: they affect how the **next** person is
named, and nobody you have already met is renamed. A village you have already walked into keeps the
names it had.

Which is which, and the mechanism behind each, is in
[FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect-four-scopes).

## One of them is a one-way door

**The Joppa building is the only option you cannot reverse.** Turning it off removes the building the
next time you enter Joppa and puts the ground back. Turning it on again does *not* rebuild it,
because the building is map data and once a save has removed it, it is gone from that save
permanently.

Nothing else here behaves that way. If you are unsure, leave it on. An unwanted building costs you a
few cells of Joppa and keeps the choice open.

## Two options that belong together

The menu tells you this from one side only, so it is easy to meet going the other way.

**Extra starting skills** gives every genotype Cooking and Gathering plus Meal Preparation free.
**Retuned skill point costs** makes Butchery and Spicer more expensive than vanilla, and that
increase exists specifically to pay for the free skills above. It is an offset, not an independent
balance change.

So if you turn the starting skills **off**, turn the retuned costs off as well. Otherwise you are
paying the price of a thing you no longer receive. Keeping both on is the intended pairing and the
default.

## Setups worth knowing

| What you want | What to change |
|---|---|
| The mod as it has always been | Nothing |
| A harder run | Turn on wounds, fatigue and graded burden. Those three are the difficulty layer, and none of them adds an enemy |
| A world that reacts to you | Turn on the three water-ritual options and the four on [Reputation and its consequences](Reputation-and-its-consequences). Mind the Classic warning above |
| The weapons, armour and genotypes, without new random chip supply | Turn off *psionic chips in loot*. Artifact loot changes immediately; future eligible ruins stop receiving caskets. Existing loot and direct Adept starting gear stay. On a True Kin, *True Kin Chip Interface slots* removes the slots as well |
| Vanilla's character power, with the mod's content | Turn off *extra skill points*, *extra starting skills*, *retuned skill point costs* and *eased skill requirements*, and set the mutation point and hit point options to vanilla's values. Note that *eased skill requirements* covers the Axe, Cudgel, Long Blade and Multiweapon powers only; Tinkering's requirements are vanilla's either way |
| Joppa untouched | Turn off *home base building in Joppa*, before you start, knowing you cannot undo it |
| No chip slots on anyone but you | Turn off *Chip Interface slots on other humanoids*. No creature is ever generated carrying a chip, so this is about what another mod or a later version could do |
| Vanilla's character creation | Turn off *choose your gender* and *choose your pronouns*. The rows disappear and the game rolls a gender for you from four, as it always has |

## Why the Psionic Adept is in none of this

Every option above governs a Mutated Human or a True Kin, and none of them touches the Psionic
Adept. That is not an oversight.

The others are vanilla genotypes with mod changes layered on top, so every switch has a vanilla value
to fall back to. The Adept **is** the mod. Its skills, its reputation, its chip slots and its skill
points are not additions to something that existed before, they are the whole genotype, and there is
nothing underneath them to restore. Switching them off would not give you a vanilla character, it
would give you an empty one.

The consequence worth knowing: if you turn the chip economy off and then roll an Adept, they still
start with their affinity's chips, because a subtype with no chips is a subtype with nothing to use.

## Where the detail is

- [FEATURES §13.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#131-what-each-option-does) for every option, its type, its default and what it governs
- [FEATURES §13.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#132-when-an-option-takes-effect-four-scopes) for the four scopes and why each option falls where it does
- [Before your first run](Before-your-first-run) for the short version
- The in-game help text, which is longer than any summary here and written to be read at the moment
  you are deciding
