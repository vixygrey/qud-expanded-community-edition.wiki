# What people make of you

Reputation in Caves of Qud belongs to peoples, not to persons. There is a second, quieter system
underneath it that tracks what one specific creature thinks of you, and vanilla barely uses it for
anything good.

This page is about that second system, and about the companions who end up on the good end of it.

## The problem, stated plainly

Qud keeps a per-creature ledger of what you did to somebody. It is real, it is saved, and it travels
with them. There are twenty-two kinds of entry in it and **seventeen are grievances.**

Of the handful that are positive, every one is earned by overriding somebody's will: summoning them,
converting them, beguiling them, calming them down. So the only reliable way to be thought well of by
an individual in Caves of Qud is to take away their choice about it.

The game clearly knows generosity should count, because its central social act is literally giving
someone a drink. But the water ritual grants faction standing, not personal regard. Generosity is
recognised at the scale of a people and nowhere at the scale of a person.

Two changes fix that from opposite directions.

## A gift somebody remembers

Introduce yourself to someone you know by name and a `[give]` choice appears. Hand them something and
they remember it.

Repeat that on separate days and a person moves from indifference all the way to **Allied**. The
count and the spacing are in
[FEATURES §62](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#62-a-gift-somebody-remembers-vixy_gift-vixy_opiniongift).

**Separate days is the load-bearing part.** Handing somebody ten things in one afternoon is not ten
gifts, and the ledger will not treat it as such. What earns regard is coming back.

Giving was already possible before this and already went unremembered. You could hand a companion
your entire inventory and their opinion of you would not move at all, because no event in the game
fires when items actually change hands.

## Somebody you fought for remembers it

Kill something that was hunting somebody else and they think better of you. Fewer occasions than
gifts, spread the same way, gets a person to Allied.

This is the mirror of a thing vanilla already built. Attacking someone's ally, killing someone's
ally, stealing from them, trespassing on them: all recorded, all priced, some very heavily. The game
already believes that what you do to somebody a person cares about is personal.

Kill the thing that was *hunting* them and vanilla records nothing whatsoever. Now it does.

Details in
[FEATURES §63](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#63-somebody-you-fought-for-remembers-it-vixy_defends-vixy_opiniondefended).

## The people who follow you

### You can actually look at them

The companion menu gains **Look Over**, which shows a follower's level, hit points, defences,
attributes, mutations and skills.

The reason this needed adding is that you were deciding whether to recruit somebody, and later
whether to keep them, with almost none of the information the game was already holding about them.
The line it draws is Qud's own: someone who follows you is someone you know, and a stranger is not.

It costs no time and does not close the menu, like the one other read-only companion action.

Equipment is deliberately left out, because examining any creature already tells you what it has
equipped.

### They use what you give them

**Nothing in Qud re-equips a creature after it picks something up.** The machinery to do it properly
exists and is well written, and none of the four things that trigger it sits anywhere near the moment
an item is acquired. So a companion who picks up a carbine keeps swinging its axe.

Give a follower a better weapon now and they will use it.

More in
[FEATURES §42](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#42-knowing-the-people-who-follow-me-vixy_companionsheet-vixy_recruitlevel)
and
[§50](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#50-companions-use-what-you-give-them-vixy_reequip).

## Where to go next

- [Introducing yourself](Introducing-yourself), which is what makes the give choice appear
- [The water ritual](The-water-ritual) for the faction-scale version of the same idea
- [Reputation and its consequences](Reputation-and-its-consequences) for what standing costs you
