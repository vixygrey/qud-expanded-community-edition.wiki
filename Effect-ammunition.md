# Effect ammunition

This mod ships ammunition that does something beyond damage: arrows for bows, shells for shotguns,
and one slug for firearms. This page is a field guide, covering what each round is for and when to
reach for it. The design reasoning behind every one of them, and every figure, is in
[FEATURES §6.7](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#67-ammo--arrows-shells-and-one-slug-live-bullets-cut),
which is unusually worth reading if you like knowing why things are the way they are.

Mura wrote most of this years ago and had to disable all of it when a Qud change broke the effects
and the ammunition quietly degraded to plain ammo. It is back, retuned, with the ones that could not
be made to work cut rather than shipped broken.

## The rule that makes all of it worth carrying

**Armour does not stop the effect.** A shot that fails to penetrate still counts as a hit, and none
of these payloads checks penetration before firing. So a target whose armour you cannot beat will
still burn, still freeze, still be knocked down, still have its gear rusted.

That is the single most useful thing to know here. Effect ammunition is what you load when ordinary
damage is not working.

## Arrows

Six of them, for any bow. None can be crafted, for the reason below, so you buy and find them.

**Hulk honey** mires whatever it hits: the target has to pull free before it can move or attack. It
is the one that works on *everything*. Being stuck needs no legs, so it holds oozes, insects and
worms that nothing else in the family touches, and it drags fliers out of the air as well. If you
carry one kind of arrow, carry this one.

**Cryo** chills, and enough hits freeze a target solid. Freezing in Qud has no damage tier, it is an
on-or-off immobilise, so treat this as a control tool rather than as cold damage. Like hulk honey it
does not care what shape the target is.

**Blaze** heats, and enough hits set the target alight. Worth knowing that fire spreads on its own in
Qud, so this one reaches beyond the thing you shot. Excellent in a corridor you are leaving, poor in
a room you intend to loot.

Then three that **burst into a cloud where they land**, and the cloud does not care who put it there:

- **Dream dew**, sleep gas
- **Stinger**, poison gas
- **Starshell**, a blinding flash that dazes

Those three are the reason to think about your own position before firing. At point-blank range you
are inside your own arrow. Use them at distance, into doorways, and across ground you are not about
to walk over.

## Shotgun shells

Four, for any shotgun. A shell becomes many pellets, so the payload rides each pellet and lands in
pieces, which makes these more reliable than an arrow rather than more powerful.

**Incendiary** and **cryo** do what their arrows do, spread across a shot. The cryo shell in
particular answers anything at all, whatever its anatomy.

**Flechette** is the anti-armour round: steel darts instead of shot, trading stopping power for
penetration. It tells against heavily armoured targets and **wastes itself on anything unarmoured**,
where plain shot is simply better. This is the one to swap in deliberately rather than leave loaded.

**Takedown** is the less-lethal option. It knocks targets off their feet and brings fliers down for a
good while. Two limits worth knowing before you rely on it. Being knocked down does **not** stop a
target attacking you if it is already adjacent, so it buys a window rather than safety. And anything
without usable legs, meaning insects, oozes, and rather more creatures than you would guess, simply
stays standing.

## The scour slug

One round, for firearms that take slugs, and it is different in kind from everything above: **it does
not attack the target, it attacks their equipment.** A hit has a small chance of rusting one random
thing the target is carrying.

That rate is the point rather than a disappointment. It costs a good many slugs to rust one item
whatever you fire them from, but a musket spends a great many turns doing it and a chaingun very few,
so the round rewards volume of fire in a way nothing else here does.

Rusted gear is slow and nearly worthless, and a rusted artifact **stops working entirely**, so this
is the answer to something whose weapon you would rather it did not have. It also **does not need to
penetrate**: the rust is rolled even on a shot that bounces off armour, which makes it a genuine
option against targets you cannot hurt at all.

Three things will waste it:

- A target carrying **nothing**. A great many creatures carry nothing whatsoever.
- A target carrying **nothing metal**. Rust only takes to metal, and most items are not.
- Anything **you intended to loot.** Rust guts an item's value, so rusting the gear you were about to
  take off the body is a way of robbing yourself. Rust is repairable, at a premium, but you are the
  one who will pay it.

It exists partly to fill a gap in the game itself. The rifle tree is the only one with
status-inflicting shots, and pistols and heavy weapons have none. Ammunition is the only way to give
those two anything.

## Where they come from

**The shells and the slug can be built.** They are cartridges, and Tinkering is Qud's artifact skill:
a cartridge serving a firearm is recovered technology in a way a fletched stick is not. Some of them
sit behind the second tier of Tinkering rather than the first.

**No arrow can be built**, and that is vanilla's own rule rather than an omission here. Qud gives no
arrow a recipe, and none to daggers, long swords, battle axes or bows either. Tinkering builds
artifacts. If this mod gave arrows a recipe it would be putting a stick into the artifact system,
which the game declines to do for every wooden and forged thing it ships.

**All of it drops**, from the ammunition tables at most tiers, and those tables also stock merchants,
so buying is a reliable route rather than waiting on floor drops. You will not be short of these if
you look for them.

## Two smaller things

**None of it ends up in a turret the game stocked.** Every round here is excluded from the automatic
ammunition a wild or AI-placed turret is generated with, so a turret will never open up on you with
your own gas arrows. A turret **you** deploy arrives empty in any case and takes whatever you load
into it.

**Effects that stack and effects that do not** are worth learning individually. Heat and cold
accumulate across hits, which is why repeated hits appear in their descriptions. Being knocked down
does not stack at all, so a second takedown shell into a downed target is wasted.

## One more thing worth knowing

Plain arrows you fire can now be picked back up, and how often depends on what they are made of. See
[The world around you](The-world-around-you). **Effect arrows never come back**, because the payload
is spent.

## Where the detail is

- [FEATURES §6.7](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#67-ammo--arrows-shells-and-one-slug-live-bullets-cut) for
  every round and every figure, why six arrows and shells were cut, and why the effects were dead in
  the first place
- [Weapons](Weapons) for what you are firing them from
- [What this mod changes](What-this-mod-changes) for the rest of what you installed
