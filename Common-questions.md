# Common questions

A word on where these come from, since it changes how much to trust them. They are not a record of
questions people have sent me — they are the points this mod's own documents flag as easy to get
caught by, plus the things that turned out to need looking up from the source while these wiki pages
were being written. If you asked something that is not here, it belongs here: say so on the
[issue tracker](https://github.com/vixygrey/qud-expanded-community-edition/issues) and I will add it.

## Starting out

### Can I use my existing character?

**No — start a new one.** Some identifiers changed while the fork was being built and Qud writes
those into save files, so an existing character will not pick the mod up properly.

### What about a save from Mura's original mod?

Also no, for the same reason. The fork publishes as a separate Workshop item and nothing carries
across.

### Will future updates break my save?

**No, and that is deliberate.** Since this fork's first release, the names that get written into
saves are frozen — blueprint names, body part types, anatomy names. Updating is safe; only the
initial switch needs a new character.

### Can I run this alongside the original Caves of Qud Expanded?

**No. Pick one.** A fork defines the same things its parent does, so the two collide and which one
wins is undefined. The other two mods in the family — *The Grand Bazaar* and *Experience Curve
Beta* — are fine to run alongside. The reasoning and how it was checked are in the
[README](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/README.md#compatibility-with-the-other-expanded-mods).

### Do I have to play a Psionic Adept?

**Not at all**, and most of the mod does not care what you are. The weapons, the armour, the chips,
the retuned skill trees, the prices and the Joppa building all apply to a Mutated Human or a True
Kin. See [What this mod changes](What-this-mod-changes).

## Options

### I changed an option and nothing happened

Almost certainly because it is a **new-character option**. Several are read once, at character
creation, and then baked into the save — changing one later does nothing at all, with no warning and
no error, because there is nothing left to change.

One more needs a **restart** of the game rather than a new character. The rest are live.
[The options](The-options) has the checklist of which to set before you roll.

### I turned the Joppa building off and back on, and it has not come back

That one is a **one-way door**, and the only option here that behaves this way. Turning it off
removes the building and puts the ground back; turning it on again does not rebuild it, because the
building is map data and the save no longer has it. A new character gets it again.

### Can I keep the gear and skip the psionic stuff?

Yes, entirely. Turn off *psionic chips in loot* and no chip will appear anywhere — none can be
tinkered, so that closes the supply completely rather than leaving a back door. If you play a True
Kin and would rather not carry the slots at all, *True Kin Chip Interface slots* removes those too.

## Chips

### I am not a Psionic Adept. Can I still use chips?

**A True Kin can, with two slots. A Mutated Human cannot** — it has none.

That reads harsher than it is. Chips exist to give mutations to genotypes that *cannot mutate*, and a
Mutated Human can already pick these very mutations at character creation. It used to get one slot,
but only as a side-effect: the slot is merged into the base humanoid anatomy, which the mutant
happens to share with every humanoid in the game. Nobody chose it, and it made the mutant the
strongest chip user in the game — a chip's level stacks on top of a mutation's own, so one slot on a
genotype that already mutates beat four on the genotype the chips were built for.

So the slot is removed at character creation now. **A character already in a save keeps theirs**, and
anything in it.

| genotype | Chip Interface slots |
|---|---|
| Mutated Human | none |
| True Kin | 2 |
| Psionic Adept | 4 |

### Why can I not tinker a chip?

**Deliberately.** No chip anywhere carries a recipe. If tinkering were a route in, the *psionic
chips in loot* option would be a half-measure — you could switch the drops off and still build them.
Drop-only is what lets that switch mean what it says.

### Why does that villager have a Chip Interface?

Because the slot is merged into the base humanoid anatomy, which reaches every humanoid in the game
at once — and it is the same merge a Mutated Human used to inherit by accident.

**Nothing in this mod ever puts a chip in one.** No creature is generated carrying a chip: chips
reach the world only through the artifact tables that fill containers. If you would rather the slots
were not there at all, *Chip Interface slots on other humanoids* removes them.

### My chip's mutation feels weaker than a mutant's

It may genuinely be, and it depends which chip. Qud scales **mental** mutations with Ego and scales
**physical** ones with nothing at all. So a mental chip is worth more to a high-Ego character and
less to a low-Ego one, while a physical chip is identical in anybody. The mod compensates by
granting physical mutations at higher levels, precisely because nothing will amplify them later.
[How the chip system works](How-the-chip-system-works) goes through it.

### I keep finding the same chip from each family

Your **starting** kit is deliberately only the first chip of your affinity's family — an
introduction rather than a sample of the catalogue. In the world itself every chip of every family
drops. If you are on an old version of the original mod you may remember otherwise; that was a real
defect and it is long fixed.

## Gear

### Where do vibro weapons drop?

**Nowhere.** All eight appear in no population table at all — you cannot find, buy or loot one. They
are tinker-only, so a vibro weapon is a plan rather than a discovery. See [Weapons](Weapons).

### Which weapons work for an Agility character?

More than you would expect, and this is the mod's biggest build change outside the chips.
Vinereapers and halberds in the Axe tree, katanas and rapiers in Long Blades, war hammers and
greathammers in Cudgel all scale off **Agility** — three trees that are Strength trees in vanilla.

### Why can I not craft arrows?

Because Qud does not let anyone craft arrows. Tinkering is the **artifact** skill: it builds
recovered technology, which is why shotgun shells and slugs have recipes and why daggers, long
swords and bows do not. The mod follows the game's line rather than drawing its own.
[Effect ammunition](Effect-ammunition) has more.

## Something is wrong

### I think I have found a bug

Please [file an issue](https://github.com/vixygrey/qud-expanded-community-edition/issues). Say what
you were doing and what happened — a blueprint name or a screenshot is plenty, and you do not need
to diagnose it.

### Is there a list of known problems?

The [issue tracker](https://github.com/vixygrey/qud-expanded-community-edition/issues) is that list,
and the [project board](https://github.com/users/vixygrey/projects/1) shows what is being worked on.
I deliberately do not copy either of them onto this page — a list of known bugs written out here
would be wrong within a week and nothing would notice.

## Where else to look

- [What this mod changes](What-this-mod-changes) — the overview
- [The options](The-options) — every switch, and when each takes effect
- [FEATURES](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md) — every figure in the mod, and the authoritative source for all of them
- [CHANGELOG](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/CHANGELOG.md) — what changed in each release, and why
