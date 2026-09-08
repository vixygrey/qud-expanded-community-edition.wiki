# Reputation and its consequences

Four things that make the world notice you. **All of them are off by default**, and all four follow
the same rule: they scale with how powerful you have become rather than with how deep you have gone
or how long you have played, and each one has to sometimes pay rather than only cost.

That last constraint is why every entry here has a good outcome as well as a bad one.

> **Two of these can kill you, and are meant to.** The champion and the raiders are near your own
> level and they arrive intending it. You are told when they pick up your trail, and leaving the area
> loses them. If you are playing **Classic**, where death is permanent, decide about those two
> deliberately rather than switching everything on at once.

## Kill enough of one people and they send someone

Kill a great many of one faction and, rarely, somebody arrives about it: a named champion of theirs,
near your level, who says on arrival what they have come for.

Far more rarely it goes the other way. An envoy turns up from that faction's enemies, pleased with
you, and interested.

**The threshold is deliberately large.** Fifty snapjaws in one cave expedition is an ordinary
afternoon, and that is a small fraction of it. The intent is a handful of these across an entire run.
A hunter who arrives twice is a story; one who arrives twenty times is a tax.

Both rolls happen the first time you walk into a given zone, not at the moment of the kill. A
threshold crossed mid-fight should not put somebody into that fight, and arriving somewhere new is
the natural moment for the world to have already heard about you.

**Walking back through is completely inert.** A zone is spent the first time you enter it whether
anything came of it or not, so re-walking a cleared dungeon cannot turn into a stream of hunters.
Loading a save rolls nothing either, because resuming is not arriving.

Numbers in
[FEATURES §54](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#54-kill-enough-of-one-people-and-they-send-someone-vixy_notoriety).

## Carrying a fortune attracts attention

Carry enough of value and, rarely, somebody takes an interest the first time you walk somewhere new.
A raiding party who wants it off you, or about as often a trader who came looking for you because of
what you are carrying, and arrives with stock.

**What the fortune is made of decides who comes.** Ancient technology draws the Templar, the
Mechanimists and gunsmiths. Treasure draws raiders, and jewelers. So the shape of your hoard picks
your visitor as well as summoning one.

**The decision this asks is carry or cache, and caching genuinely works.** A zone you leave things in
is written to disk rather than discarded, so a homestead stash persists. This asks a real question
rather than setting a trap for anyone who trusted it.

The measure is the total value of everything you are carrying and wearing, containers included, not a
count of artifacts.

Details in
[FEATURES §55](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#55-carrying-a-fortune-attracts-attention-vixy_hoard).

## A place remembers who held it

**You will not see this one at all**, and that is deliberate. It records a fact and changes no
behaviour.

Nothing in Caves of Qud knows who lives anywhere. Across every zone the game declares there is no
owner and no site type: a lair is a lair because a builder happened to roll creatures into it, and
nothing writes that down afterwards. Even the builder that places a whole faction war party records
nothing about having done so.

So the question *who holds this place, and did that change?* could not be asked. Now it can, which is
what the next entry is built on.

[FEATURES §64](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#64-a-place-remembers-who-held-it-vixy_territory).

## Peoples send bands to places that fall empty

Clear a lair to the last of its holders and, sometimes, another people sets out to take it. The band
crosses the world map as a real thing you can see and follow, and becomes a camp where it arrives.

Caves of Qud's fiction says these factions send out warbands. The implementation places them when a
zone is generated and never moves them, so a raiding party is a tableau: no origin, no destination,
nothing it is doing. This gives one a reason to be somewhere else.

Three things worth knowing:

**It cannot fight and cannot be fought.** What travels is a single token rather than the party,
because followers refuse to step onto the world map at all. The party is built at the destination by
the same builder that places every faction camp in the game.

**It only moves while you are travelling overland**, because nothing outside your own zone runs.
Which also means nothing happens unseen: the only time a band moves is the only time you could have
watched it.

**Who comes is your neighbours.** A people recorded holding somewhere else, never the ones who just
lost the place. Story settlements are deliberately out of scope.

[FEATURES §65](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#65-peoples-send-bands-to-places-that-fall-empty-vixy_band-vixy_banddispatch).

## Where to go next

- [The options](The-options) for these four switches and the rest
- [What people make of you](What-people-make-of-you) for regard at the scale of one person
- [The water ritual](The-water-ritual) for the other faction-standing system
- [Injury and illness](Injury-and-illness) for the other options that make a run harder
