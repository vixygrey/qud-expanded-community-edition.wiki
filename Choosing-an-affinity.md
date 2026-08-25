# Choosing an affinity

Every Psionic Adept picks one of eighteen affinities at character creation, and it is the biggest
decision in chargen. The affinity sets your stat spread, hands you a weapon tree and a fistful of
skills before you have spent a point, decides your opening kit, and — in a way that is easy to miss
— decides how much your psionic chips will actually be worth.

This page is about what each one *plays* like. Every figure is in the repository's feature
reference, and I would rather you read the numbers there than trust a copy of them here:

- [FEATURES §2 — Psionic Adept subtypes](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#2-psionic-adept-subtypes-subtypesxml)

## Two things the affinity does *not* do

Worth clearing up first, because both are natural assumptions and both are wrong.

**It does not change your chip slots.** Every Psionic Adept gets the same number, whichever affinity
you take ([FEATURES §1.4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#14-psionic-adept-new)).

**It does not restrict which chips you can use.** Your affinity's element decides the chip you start
with and the flavour of your starting psionic gun. It does not gate anything afterwards. A Fire
Adept can wear temporal chips, a Blood Adept can wear ice chips, and nothing anywhere checks.

## First, pick the category

The eighteen split into two groups of nine, and the group matters more than the element.

**The Lore Seekers of the Grand Library** are the casters. They trade physical stats away to buy
mental ones. They are fragile in melee and start with a psionic gun rather than a real weapon.

They used to come with an extra cybernetics licence point as well. That is gone: vanilla's genotype
is the only source of licence points in the whole game, and a caste handing out a second one made the
Adept better at cybernetics than the genotype cybernetics belong to.

**The Immovable Wall of the Yttria** are the martial Guardians. They spend mental stats to buy
physical ones, open in a full set of iron armour, and get a properly built weapon tree rather than a
single loose power. They are durable, straightforward, and much more forgiving of a mistake.

Then pick the element, which sets your resistances, your starting chip and your starting gun.

**Both halves take the same helping**: `+20` to your element and `−10` to its opposite, or `+10/+10`
against `−5/−5` for Light, which splits its resistance across two. The Lore Seekers used to take a
larger share and pay a larger weakness for it; that scale is gone, because stacked with cybernetic
insulations it could reach total immunity to an element rather than merely strong resistance. `+20`
is what the Guardian half always used, and now it is what both use.

## The three stats that decide the rest

Qud's own manual defines what each attribute does, and three of them land differently on a character
built around chips than they would on anyone else. This is the part I would most want to know before
choosing, and it is the reason the categories are not simply "squishy" and "tough".

**Ego is the chip stat — for half your chips.** Qud marks its Mental mutation category as scaling
with Ego and gives its Physical category no scaling stat at all. That is the mechanism underneath
the split described in
[FEATURES §3.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#32-how-chips-work):
a mental mutation granted by a chip still scales with your Ego, and a physical one scales with
nothing whatsoever. So a Lore Seeker's Ego bonus makes their mental chips genuinely stronger, and a
Guardian's Ego penalty makes theirs weaker — while neither category changes what a physical chip
does by one point. The mod compensates by granting more levels on physical chips than mental ones,
which is why a Guardian is not locked out of the chip system so much as pointed at a different half
of it. If you know which half of the catalogue you want to live in, that alone can pick your
category.

**Willpower sets your cooldowns.** The manual is explicit: your Willpower score modifies the
cooldowns of your activated abilities. Chip-granted mutations *are* activated abilities. So
Willpower is not a defensive afterthought here — it is how often you get to do the thing you built
the character around. Every Lore Seeker takes a Willpower bonus; every Guardian but one takes a
penalty.

**Intelligence is skill points every level, and artifact identification.** Both from the manual, and
both bite harder than usual on this genotype. The Psionic Adept already earns more skill points per
level than either vanilla genotype
([FEATURES §1.4](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#14-psionic-adept-new)),
so an Intelligence penalty compounds against a large number rather than a small one, every level,
forever. And identification matters unusually much in this mod, because psionic chips arrive
unidentified — they use the unknown-armour examiner, like any other artifact.

## The nine Lore Seekers

[FEATURES §2.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#21-full-psionic--the-lore-seekers-of-the-grand-library)
has the stat spreads, resistances and skill lists in full.

**Force, Watchers of the World** — the pure scholar. It leans hardest of all into Intelligence and
pays for it across every physical stat, with no elemental resistance at all. Tinkering arrives with
Disassemble, Reverse Engineer and Tinker I already bought. If you want to identify and build
artifacts, start here.

**Fire, Defenders of the Core** — the caster that steps toward melee. It is the only Lore Seeker
with a positive Strength and the only one handed Axe and Heavy Weapons instead of a gun tree. Strong
heat resistance, matching cold weakness. It plays like a Guardian that can still cast.

**Ice, Bulwark of the Throne** — the durable caster, and the only one with Toughness on the right
side of zero. Endurance and Swimming come with it. Slower and steadier than the rest of the
category, and the one I would pick to survive early mistakes.

**Lightning, Hunters of the Defilers** — short blades done properly. Where most casters get a single
loose Expertise power, this one gets the tree itself plus Bloodletter, Jab and Hobble, and pistols
alongside. A real knife-fighter that happens to cast.

**Light, Seekers of the Path** — the pistol caster, and the only Lore Seeker built to dual-wield
sidearms: Akimbo, Weak Spotter and Sling and Run. It also guarantees a solar cell in the opening
kit, which matters more than it sounds, because psionic guns and most of this mod's interesting
equipment run on charge.

**Corrosive, Builders of the Wall** — the face, and the most quietly powerful pick in the category.
It puts its largest bonus into Ego rather than Intelligence and pairs it with the whole Persuasion
tree — Intimidate, Berate, Snake Oiler. Ego is simultaneously the mental-chip stat, the haggling
stat and the domination stat, so this one affinity compounds in three directions at once.

**Blood, Lurkers of the Unknown** — dual-wielding, with Multiweapon Fighting bought up to Expertise
before you start. It takes a strong resistance to bleeding in place of an elemental one, and opens
with two pistols and two daggers rather than one of each.

**Mental, Guides of the Lost** — the traveller. It ties Force for the highest Intelligence and adds
every terrain survival skill in the game at once, plus Customs and Trash Divining. Almost nothing
about it is combat and almost everything about it is crossing Qud and living off what is there.

**Temporal, Keepers of the Records** — the cooldown build. Its largest bonus goes to Willpower, and
the entire Discipline tree comes with it: Fasting Way, Iron Mind, Lionheart, Conatus, Mind over
Body. Read the Willpower note above before dismissing this one — on a chip-heavy character it is
doing more than it looks like it is doing.

## The nine Guardians

[FEATURES §2.2](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#22-half-psionic--the-immovable-wall-of-the-yttria)
has the full detail, and
[§7.1](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#71-starting-gear-18-new-tables)
has every opening kit.

**Force, Main Battalion** — sword and board, and the most evenly built of the nine: Strength and
Agility raised together rather than one of them spiked. Long Blades with Dueling Stance, Shield with
Deft and Swift Blocking, and a greatshield to put them on. It also keeps its Intelligence intact,
which most Guardians do not.

**Fire, Berserker Battalion** — the axe. Strength-spiked, with Cleave, Dismember, Hook and Drag and
Charging Strike all bought. Heat resistance against a cold weakness. Nothing subtle about it and
nothing wrong with it.

**Ice, Assault Battalion** — the cudgel counterpart to Fire, with the same Strength emphasis and
Bludgeon, Charging Strike, Conk and Backswing. It opens with a two-handed war hammer. Cold
resistance, heat weakness.

**Lightning, Skirmish Battalion** — the only affinity in the mod that gives you no weapon tree
whatsoever. Instead it is Tactics and Acrobatics entire — Throwing, Juke, Dodge, Tumble — on the
highest Agility in the category. You choose the weapon yourself and spend nothing getting there,
which makes it the most open-ended Guardian and the one that rewards knowing what you want.

**Light, Ranged Battalion** — rifles, with Suppressive Fire, Wounding Fire, Sure Fire and Kickback,
opening with a compound bow, a hundred arrows and a psionic rifle. It guarantees a solar cell like
its caster counterpart. This mod's effect arrows and shells are worth reading up on before you take
it.

**Corrosive, Flank Battalion** — the tank, and the only Guardian to spike Toughness. The whole
Endurance tree comes with it: Swimming, Poison Tolerance, Weathered, Juicer. Acid resistance, and a
two-handed long sword to open with.

**Blood, Assassin Battalion** — Agility-spiked and aggressive, with Axe and Dismember, Short Blades
and Bloodletter, and Multiweapon Proficiency. It is one of the two Guardians that skips the iron
armour set entirely, opening in vine-weave and elastyne instead — speed bought with protection,
deliberately.

**Mental, Technical Battalion** — the Guardian that can still think, and the only one whose
Intelligence *and* Ego are both left alone. Tinkering arrives with Disassemble, Deploy Turret and
Lay Mine, alongside Persuasion and Inspiring Presence. If you want a martial character who can also
build things and talk to people, this is the only Guardian that really works.

**Temporal, Support Battalion** — the joke build that turns out to be a build. It accepts by far the
largest stat penalty anywhere in the mod, all of it in Intelligence, in exchange for base access to
nineteen skill trees at once. The trade is front-loaded against compounding: you begin able to do
almost anything, and then pay for it in skill points at every level for the rest of the run. It is
also, per the Intelligence note above, the affinity that will have the hardest time identifying the
chips this mod is built around. Take it because it sounds fun, which it is — not because it looks
efficient, which it is not.

## If you just want a recommendation

These are reasoned from what each affinity is built out of rather than from a hundred hours of play,
so treat them as starting points rather than settled advice.

| If you want | Take |
|---|---|
| A forgiving first run | **Fire, Berserker Battalion** or **Force, Main Battalion** — durable, simple, and they let you meet the chip system gradually |
| The chip system at full strength | **Corrosive, Builders of the Wall** — the highest Ego in the mod, so mental chips hit hardest |
| To use your chips constantly | **Temporal, Keepers of the Records** — Willpower is cooldowns |
| To build and identify everything | **Force, Watchers of the World** among the casters, **Mental, Technical Battalion** among the Guardians |
| To pick your own weapon | **Lightning, Skirmish Battalion** — no weapon tree, so nothing is wasted |
| To be surprised | **Temporal, Support Battalion**, and accept that it is a different game |

## Where the numbers live

Everything quantitative about the affinities is in the feature reference, which is the authoritative
source for every figure in this mod:

- [FEATURES §2.1 — the Lore Seekers](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#21-full-psionic--the-lore-seekers-of-the-grand-library)
- [FEATURES §2.2 — the Guardians](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#22-half-psionic--the-immovable-wall-of-the-yttria)
- [FEATURES §1.4 — the Psionic Adept genotype](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#14-psionic-adept-new)
- [FEATURES §3.2 — how chips work](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#32-how-chips-work)
- [FEATURES §7.1 — every starting kit](https://github.com/vixygrey/qud-expanded-community-edition/blob/main/docs/FEATURES.md#71-starting-gear-18-new-tables)
