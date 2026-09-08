# The world around you

Most of this mod is things you carry. This page is the rest: what changed in the world you walk
through, what there is to read in it, and the small frictions taken out of a run.

None of it changes a build. It is here because you will notice it and wonder whether it was always
like that.

## The world

### Animals are not all the same colour

Nineteen common creatures now come in coat and name variants. A brindle dog, a black goat, a hoary
bat, a sorrel equimax.

**Cosmetic only.** A variant differs in name, colour and description and in nothing else, so a pied
dog fights exactly as a feral dog does. Each one **splits its parent's share** of the spawn table
rather than adding a second roll, so a salt marsh holds the same number of animals it always did.
Some of them are just a different colour now.

Applies to zones generated from here on. Places you have already been keep what they were built with.

[FEATURES §17](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#17-creature-variants-objectblueprintscreaturesxml).

### Things growing in the ruins

**Slabmoss** on the floor and **pallvine** against the walls, and caves got **bruisemoss**, which is
magenta because a cave already grows things in every other colour.

They do nothing at all. **That is the point.** They are the first blueprints in this fork that give a
player nothing: no yield, no ingredient, no stat. A ruin should look like something has been growing
in it for a thousand years, and nothing a player can act on should move.

Harvestable plants, which do give you something, are on
[Food and foraging](Food-and-foraging).

[FEATURES §19](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#19-ruins-overgrowth-objectblueprintsplantsxml).

### Everyday things stopped being identical

Seventeen mundane objects, things like clay pots, baskets, benches, bedrolls and robes, each get a
colour of their own drawn from a palette chosen out of the object's own description.

**The colour never carries information.** Nothing you can tell apart by looking is coloured this way,
so a coloured pot is a pot and never a hint. It is the same machinery Qud already uses on vases.

### Gates swing shut behind you

Qud closes nothing behind you. Walk through a village gate and it stays open for the rest of the run.
Gates now close at the end of the turn once you are clear of them.

Only gates, **not doors**. A gate can be seen through, shot through and flown over, so closing one
costs you no tactical option, where an interior door closing behind you would.

### Caravans can defend themselves

A flying character could strip a dromad caravan at no risk. Caravans are guarded, and the guards are
not weak, but **nothing in one could reach the sky.**

Caravan guards now carry a bow. **Flight is untouched.** It is a real mutation with real costs and it
should stay strong. What changed is that a caravan crossing the salt dunes for a living now has an
answer to something in the air, which the world would not have permitted otherwise.

This reaches caravans generated from here on.

### More trinkets, and half of them cannot be taken apart

Qud's category of ordinary objects from before the world ended was six items. It is four times that
now: hourglasses, hand mirrors, snow globes, kaleidoscopes, spinning tops, hand bells and more.

The split in the second batch is the interesting half. **Six can be taken apart and six cannot**, and
which is which is decided by what the thing is made of rather than by a flag set per item. The world
can reclaim metal and glass. It cannot reclaim what has already crumbled once.

[FEATURES §36](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#36-six-more-trinkets-objectblueprintstrinketsxml-vixy_trinket)
and
[§37](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#37-twelve-more-trinkets-split-by-what-the-world-can-reclaim-704).

## Things to read

### Only Joppa's bookshelf was about Joppa

Every named bookshelf in the game stood in a place with a history, and only one of them had anything
to say about it. There are four local histories now, one for each bookshelf that had none.

[FEATURES §47](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#47-only-joppas-bookshelf-was-about-joppa-corebooksxml).

### Thirteen books

Two continuations of things you may already have started, and eleven volumes stocked by booksellers.

[FEATURES §49](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#49-thirteen-books-corebooksxml).

### Plainer relic names

**On by default**, and it needs a restart because the name pool is built when the game loads.

Qud's vocabulary for legendary relics is large, so the trouble was never too few words. It is that
nearly all of them are strange, and **strangeness stops meaning anything with nothing ordinary beside
it.** So *the cold hatchet* now stands a chance alongside *the sagittal quincunx*.

Vanilla's forms are never removed. A plain name becomes likelier rather than a strange one
impossible. Relics that already have names keep them.

[FEATURES §48](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#48-plainer-relic-names-optionalhistorynameshistoryspicejson).

## Small comforts

### You know where you are

If you have Mind's Compass, arriving in a zone now tells you **which of the parasang's nine** you
have walked into. The number was always there in the zone ID; this reads it out.

No new power. You have already paid for the skill that does this, which is why it is on by default.

[FEATURES §20](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#20-parasang-bearings-vixy_bearing).

### You can ask someone their name

A nameless creature can be asked what it is called, and answers from its own culture and region: a
snapjaw gives a snapjaw name, an Issachari raider an Issachari one.

**Asking forecloses renaming.** Once a creature has told you who it is, that is its name. So if you
name your companions yourself, either do not ask, or switch the option off.

Named people have the opposite exchange, on [Introducing yourself](Introducing-yourself).

### Artifacts you marked stay yours

An artifact you marked important is no longer offered in Argyve's picker. The mark was always yours
and always meant this.

### Trash gets picked over

With Trash Divining, a zone's rubbish now runs out of things to say as you work through it. The
headline rate is untouched and the first piles in any zone pay it in full. What changed is that the
twentieth pile in the same catacomb is not as good as the first.

### Fired arrows can be picked back up

An arrow you shoot sometimes survives and lands where it hit. How often depends on what it is made
of, so **the arrows worth keeping are the ones you keep.**

Arrows carrying something, explosive or cryo or gas, never come back. The payload is spent.

Autoexplore already knew how to collect loose arrows and reload them. There was simply never anything
on the floor for it to find.

### You can name an item after a pride flag

When you name an item, after a kill, a level, a quest or a water ritual, the colour picker offers 24
LGBTQIA+ flags alongside Qud's own patterns.

Some black stripes do not show. Qud draws on a very dark background and its darkest ink is barely
lighter than that, so a black band has almost nothing to show against. The alternative was swapping
in a visible brown or grey, which makes a *wrong* flag rather than an incomplete one.

## Where to go next

- [Food and foraging](Food-and-foraging) for the plants you can actually use
- [Trade and merchants](Trade-and-merchants) for the people selling in it
- [Introducing yourself](Introducing-yourself) for the people worth talking to
- [The options](The-options) for switching most of the above off
