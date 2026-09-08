# Who your character is

Three things character creation now asks that it did not before, and one change to how everybody else
in the world is named.

All four are options, all four are on by default, and switching any of them off restores vanilla
exactly.

## You can say who your character is

Caves of Qud has a complete gender and pronoun system. Thirteen genders with full grammar tables, a
separate pronoun-set system on top of them with neopronoun sets written out, procedural gender
generation, and a selection interface built down to its screen coordinates and click regions.

**All of it ships switched off**, and has for as long as the game has shipped it. Both files carry a
flag that suppresses the rows, so character creation offers Name, Pet and World Seed, and the code
that would run the choosers can never be reached. Absent a choice, the game quietly rolls you one of
four and moves on.

Character creation now asks. Two rows, between **Name** and **Pet**.

### Gender

Thirteen. Vanilla's four, plus nine this mod makes reachable:

| | |
| --- | --- |
| ey / em / eir | already written into the game, hidden behind one attribute |
| xe / xem / xyr | shipped as pronouns, never offered as a gender |
| ze / zir / zir | the same |
| sie / hir / hir | the same |
| fae / faer / faer | new |
| e / em / eir | new, Spivak. One letter from ey/em and a distinct set |
| ve / ver / vis | new |
| per / per / pers | new |
| ne / nem / nir | new |

Every gender added here uses the game's own words for a person: *person*, *child*, *friend*,
*sibling*, *parent*. Qud had already written them for ey/em and there was no reason to invent
different ones.

### Pronoun Set

Fourteen, defaulting to *from gender*, which is what you want unless you want something else. Qud
tracks the two separately, so you can take one gender's grammar and another set of pronouns.

### The hindren third gender is deliberately not on the list

It is called *hartind*, its word for a child is *faun*, and it belongs to them rather than to
everyone. Its pronouns are they/them, which the list already offers.

Turning either row off hides it and the game picks for you again, as vanilla does. A character who
already has a gender keeps it either way.

[FEATURES §16](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#16-gender-and-pronouns-gendersxml).

## How your own name sounds

Your name is generated **before** your character exists, so there is nothing for the game to look at
when it picks one. That is why this is a separate choice rather than following your gender the way
everyone else's does.

**Masc** gives the hard-stopped endings vanilla has always used, **Femme** the open, vowel-final
ones, and **Random** splits between those and a mixed pool. Random is what you get if you never touch
it.

**Re-rolling in character creation follows it**, so you can keep pressing until you like what you
see, and whichever name you were shown is the one you keep. Leave the Name row on `<random>` and it
applies when you enter the world.

**It follows you afterwards too.** Renaming yourself in game draws from the same pool rather than
from whatever your gender would suggest, which was the point of making it a separate choice.
Changing the option mid-run takes effect on your next rename.

It does nothing at all if you type a name in, which remains the surest way to get the one you want.

## The people you meet stopped sounding alike

Qud names most of the humans it generates from a pool of syllables, and the pool is small. It is
almost never the *name* you notice repeating. It is the syllable: there is roughly a coin-flip chance
of meeting a second person whose name opens the same way within a handful of introductions.

The openings and endings are wider now, and the middle syllables are left nearly alone, because the
middle is not where you notice it.

### The half I did not expect to find

**Qud already rolls a gender for almost everyone it generates**, and then ignores it completely when
naming them. Almost every human blueprint in the game is a coin flip between male and female. Then
vanilla's endings are hard stops almost without exception, so every villager ends up sounding the
same way regardless of who they are.

Names now follow the gender the game had already given someone. Women draw mostly from open,
vowel-final endings; the genders that are neither draw from an even mix.

**It is a lean rather than a rule.** About one name in five still takes an ending from the other
pool, so a name never states someone's gender outright.

### What this does not touch, which is most of the game

Anyone written by hand keeps their name, so Mehmet, Argyve and Barathrum are exactly as they were.
Snapjaws, robots, animals, plants, Templars and Mechanimists all have their own syllable pools and
never touched this one. Village and site names come from a separate pool again.

[FEATURES §15](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#15-name-pools-namingxml).

## Where to go next

- [Genotypes](Genotypes) for the other decisions at character creation
- [Before your first run](Before-your-first-run) for the two things to know first
- [The options](The-options) for these four switches, two of which are read once and cannot be changed later
