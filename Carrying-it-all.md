# Carrying it all

Three changes to weight and containers. One is off by default and is an opinion; the other two are
conveniences.

## Graded burden

**Off by default**, because it is a genuinely new opinion rather than a repair, and this fork ships
those switched off.

Vanilla has **one** weight threshold and nothing underneath it. Exceed your capacity and you cannot
move at all. Stay below it and nothing whatsoever happens.

So the optimal play is to sit just under capacity forever and never think about weight again. A
threshold with nothing beneath it produces no decision.

Four bands fill that empty space, costing dodge and eventually speed as you fill up. The exact
bands are in
[FEATURES §14](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#14-graded-burden-vixy_burden).

**Vanilla's cliff is deliberately left exactly where it is.** Raising your actual capacity would mean
intercepting the figure the game reports, and that number is read by several UI surfaces and by the
**Pack Rat** mutation, which forces a character to stay near the top of whatever capacity says.
Inflating it would pin a Pack Rat permanently in the worst band. Leaving the cliff alone costs one
band and has no blast radius at all.

If you have [sleep and tiredness](Sleep-and-tiredness) on, your load band is also what decides how
well you rest in your armour.

## Two more ways to carry things

Qud's entire carry-capacity category was **three items**, and two of the three are back-slot, which
is why it reads as a backpack mechanic and nothing else.

It was never a back-slot mechanic. The carry bonus is an attribute on ordinary armour and works in
any slot, and the humanoid body already has two arms with a well-populated armour slot on each.

So there are two arm satchels. No new slot was needed and none was added.

**This helps weak characters most**, which is the part worth noticing. The bonus is a percentage
rather than a flat amount, and several worn together compound. A character with low Strength gets
proportionally the same lift as a strong one, which is exactly backwards from how carrying capacity
usually rewards you.

[FEATURES §38](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#38-two-more-ways-to-carry-things-objectblueprintsotherequipmentxml).

## Liquids gather into one container

A container holding a liquid offers to **gather** every dram of that same liquid out of the rest of
your pack into it. Two skins each holding a few drams of honey become one full skin and one empty
one.

It only ever pours into a container already holding the same liquid, so it cannot turn your fresh
water salty.

**It does not make you richer.** Qud already counts every dram of water you carry when you pay,
whichever skin it is in. What it buys you is the empty skin: a container with three drams rattling
around in it cannot pick up anything else at all.

Costs one turn, however many containers it drains.

[FEATURES §31](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#31-gather-a-liquid-into-one-container-vixy_liquidgather).

## Where to go next

- [Keeping your gear working](Keeping-your-gear-working) for wear, repair and upgrades
- [Armour](Armour) for what is worth the weight
- [Sleep and tiredness](Sleep-and-tiredness) for what your load does to a night's rest
- [The options](The-options) for the graded burden switch
