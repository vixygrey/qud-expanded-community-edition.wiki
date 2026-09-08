# Sleep and tiredness

**Off by default.** This is the one thing in the mod that adds a system Caves of Qud does not have,
so it is the one thing you have to go and switch on. Everything below happens only if you do.

Turn it on and your character gets tired. Not on a clock, but from what you actually did: a day spent
walking costs less than a day spent fighting, and crossing the world map costs more than either. When
the meter fills you stop being able to travel, and eventually you drop where you stand.

Every figure, every band and every rate is in
[FEATURES §51](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#51-fatigue-and-sleeping-somewhere-safe-vixy_fatigue-vixy_sleep).

## Why it is a third timer and not a new idea

Qud already has two survival timers. Thirst locks out natural healing, and hunger costs you Quickness
and refuses to let you cross the world map. What Freehold did was tune both so gently that most runs
never feel either one.

So this is not a foreign mechanic bolted on. It is a third timer alongside two, built to the shape of
the ones already there, and the design question was never *whether* Qud does survival attrition but
what a third one should cost when it fires.

The answer is deliberately not attribute penalties. Between them, Qud's own two timers spend exactly
one stat penalty. Everything else they do takes a capability away: you cannot heal, you cannot
travel. This follows that, because a mod that made you two points worse at everything would be
heavier than both vanilla timers put together while feeling like less.

## The five states

You climb through five bands, and each one is on the effects line beside `burdened`, so you can see
where you are without opening anything. The first band is much wider than the rest, which means the
step from the second to the third arrives sooner than the first one teaches you to expect. That is on
purpose. The meter is not a clock.

The two that change your run:

- **Exhausted** refuses world-map travel, exactly as `Famished` does. You can still fight, still walk
  the zone you are in, still do everything local. You just cannot leave.
- **Collapsing** gives you a rising chance of dropping where you stand, and the chance climbs the
  further in you get.

Between them sits the thing worth understanding properly.

### Tiredness makes you unreliable, not weaker

From **Weary** upward, something you could have used this turn guts out for a short while. A skill, a
mutation, a cybernetic, a manoeuvre: whatever it happens to be, taken at a moment you did not choose.

That is a sharper thing than losing two points of Agility, and it is the whole design in one
mechanic. Being tired in this mod does not make you a worse character. It makes you a character you
cannot rely on, which is a different kind of pressure and a much better reason to go and sleep.

It reaches everything you have. An earlier version filtered to mental mutations alone, which meant a
True Kin got nothing out of Exhausted at all, and neither did a mutant who had taken only physical
mutations. Now it reaches skills, cybernetics, items and manoeuvres too, so no build sits outside it.

## Sleeping

### Where you lie down is the decision

Four places, and they differ in two ways at once: how fast they rest you, and how likely something is
to find you while you are under.

Those two are the same lever. The roll happens every action you are asleep, so a place that rests you
slowly is a place that rolls against you more times. A doorway is worth finding because it rests you
faster, and being safer follows from that rather than being a second, separate reward.

**A settlement is the safe one.** Sleep inside one and nothing comes for you at all.

**An ambush needs an actual culprit.** If there is nothing hostile in the zone, there is no roll and
no interrupted night, whatever the ground is like. This matters more than it sounds: an earlier
version woke you and told you something was moving nearby without checking that anything was, which
on open ground in an empty zone made the message simply untrue. A randomised penalty with no danger
behind it is not a mechanic, it is a tax.

### What you are wearing counts

Sleeping in your armour rests you worse, graded by how loaded you are rather than by a single
threshold. If you want a full night out of a bad spot, taking the heavy things off is the lever you
have.

### How long is your choice

The sleep command asks, the way a bedroll already does. **Until rested** comes first because it is
what most nights want, then vanilla's three spans in vanilla's order so the muscle memory survives.
Escape backs out and costs nothing.

Each line tells you how many rounds it is, which vanilla's own prompt does not. A bedroll labels its
options with Qud time-of-day names like *Jeweled Dusk*, and that only tells you how long if you
already know what time it is, which at the moment you decide to lie down is exactly what you do not
know.

**A timed choice is a ceiling, not a promise.** Sleep ends the moment you are rested, so "until 9:00"
means "no later than 9:00". Waking early is the good outcome.

### Sleep you did not choose barely counts

Gas, narcolepsy, a conk on the head, your own collapse: all of it rests you, and all of it rests you
very badly compared with lying down on purpose for the same number of turns.

That gap is the point. If being gassed rested you properly, the correct play would be to carry sleep
gas and never sleep again, and the whole system would be dead on arrival. It does not, and it still
costs you the grenade and leaves you prone and easy to hit while it lasts. Carrying sleep gas is not
a way to skip a night.

It used to give nothing at all, which was too far the other way. It gives a little back now.

## Two things that let you stay up

**The sleep suppressor** is a two-point Body implant. You cannot be put to sleep against your will,
and you tire at half the rate. Nothing in vanilla grants a standing refusal of involuntary sleep, so
the first clause is genuinely new; the second is what makes it worth carrying even if you never turn
fatigue on. It is found rather than chosen, and deliberately not offered at character creation.

**Wakebriar** is a craftable tonic for one specific emergency: the meter near the top, a hard fight
behind you, and a long way between you and anywhere safe to lie down. For its duration you do not
collapse and cannot be put under.

The meter keeps climbing the whole time. It buys you the walk out, not a rest, and you pay for it the
moment it ends. That is the honest version of what a stimulant should be.

## Dreams

Reach zero fatigue in an undisturbed sleep and you may dream. A sleep that ends because the clock ran
out does not, which is the same distinction as everywhere else here: waking early is waking early.

## If you would rather not

Leave the option off, which is how it ships. Nothing on this page happens, and nothing else in the
mod depends on it.

## Where to go next

- [Injury and illness](Injury-and-illness) for the other two things that make a run harder
- [Food and foraging](Food-and-foraging) for what you eat while you are out there
- [The options](The-options) for the switch itself, and what else is off by default
- [Carrying it all](Carrying-it-all) for the load bands that decide how well you rest
