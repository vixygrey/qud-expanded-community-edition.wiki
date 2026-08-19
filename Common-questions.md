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
tinkered, so that closes the supply completely rather than leaving a back door. Turn off *your own
Chip Interface slots* too if you would rather not carry the slot at all.

## Chips

### I am not a Psionic Adept. Can I still use chips?

**Yes.** Every humanoid has at least one Chip Interface slot, so a Mutated Human can wear one and a
True Kin two. The Adept simply has the most. The system is open to everybody; only the number of
slots differs.

### Why can I not tinker a chip?

**Deliberately.** No chip anywhere carries a recipe. If tinkering were a route in, the *psionic
chips in loot* option would be a half-measure — you could switch the drops off and still build them.
Drop-only is what lets that switch mean what it says.

### Why does that villager have a Chip Interface?

Because the slot is merged into the base humanoid anatomy, which reaches every humanoid in the game
at once. **Nothing in this mod ever puts a chip in one**, so today it is a door with nothing behind
it. If you would rather it were not there — so that a later version or another mod could not start
filling them — there is a separate option for exactly that.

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
