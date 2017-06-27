# The Player's View

## Status Effects
By default, players do not see the state of their characters' bladders or bowels directly. Rather, their need
for the bathroom takes the form of _status effects_ related to their bodily functions.

- **Need to Pee/Poop**  
    The character is aware of a mild need to go to the bathroom. By default, there are no further status effects
    associated with this status; it merely represents the natural sensations of fullness.
- **Desperate to Pee/Poop**  
    The need for the bathroom is more urgent now. By default, characters in this state experience a moderate
    penalty to most stats.
- **Bursting to Pee/Poop**  
    The need for the bathroom is severe enough that their body is now about to take matters into its own hands.
    By default, characters experience a more severe penalty to stats; in addition, in this stage it is now
    possible to start _leaking_.
- **Peeing/Pooping**  
    The character has begun to go to the bathroom, either deliberately or because they can't hold it any
    longer. Characters in this state don't suffer any additional status effects as such, but their
    [[underwear|Underwear]], if they haven't taken it off by now, will start taking potty damage. Every tick
    the characters are in this state, the harder it gets to stop (mechanically, this takes the form of a
    temporary increased chance to leak on the next tick).

## Actions
When not in combat, the character can go to the "Bathroom" submenu to observe a clearer picture of their bladder and bowel status. Furthermore, if they have a "need" or worse, they can "Wet/Soil Self" or "Pee/Poop in Public" to deliberately go to the bathroom, either with or without their underwear on. Either of these commands may be locked or limited based on where they are at the moment, and other factors that the game author may decide.

In combat, characters who need to go will get an additional "Bathroom" action selection. This time the commands available are:
- *Hold It*  
    The character does nothing but try to maintain toilet training. They do _not_ get the benefits of Guard,
    but they get a bonus to not leaking.
- *Underwear Down*  
    The character pulls down their underwear in preparation to relieve themselves without dirtying their
    underwear, or pulls it up if they dropped them in a previous round. They take more significant defensive
    penalties (it's hard to do fancy footwork with your panties around your ankles), but they can go on the next
    round.
- *Underwear Up*  
    The character puts their underwear back on, if they'd pulled them down previously. If they haven't finished
    going (i.e. they still have the _Peeing_ or _Pooping_ status effect), their underwear may take potty damage.
- *Pee* or *Poop*  
    The character lets go. If they didn't use _Underwear Down_ first, of course, their underwear takes
    potty damage. They get the appropriate status effect.
- *Keep Going*  
    If the character is already peeing or pooping, they continue to do so.

Various items can act as food or drink, which will cause the character's bladder or bowels to fill faster. There is a delay from the time the character consumes the meal, after which it increases the character's need at a steady rate. Diuretics and laxatives can increase the rate of _all_ meals previously consumed.

# The Game Author's View

## Attributes and State
Each character has the following attributes for both bladder and bowels:

- *Capacity*  
    An _estimate_ of the bladder or bowel's capacity, measured in mL.  
    The internal name of the stat is `capacity`; the default is 480mL.
- *Weakness*  
    How quickly the bladder or bowel gets tired when full.  
    The internal name of the stat is `weakness`; the default is 4.0. Decrease this for
    "iron bladders" (recommended minimum of 1), or increase for characters who start needing to go when
    their bladder or bowels aren't as full.
- *Threshold*
    How much fatigue can accumulate before the character first enters the "Need" status. The character enters
    the "Desperate" status at halfway between the threshold and 100, and always enters
    the "Bursting" status at 100.  
    The internal name of the stat is `threshold`; the default is 0 (the minimum). Increase this for characters
    who don't realize they need to go until it's too late. If this is greater than 100, the character will
    _never_ experience any need/desperate/bursting status effects; they will just start going without warning.
- *Stopping*  
    How difficult it is for the character to stop going if they've started going, expressed as the percent
    chance that the character will continue to leak if they leaked in one previous round.  
    The internal name of the stat is `stopping`; the default is 20.
- *Fill Rate*  
    The rate at which the character's bladder or bowels fill even if they are dehydrated or starving. Eating
    or drinking can modify this.
    The internal name of the state is `fill_rate`; the default is 0.1mL/tick for the bladder and 0.02mL/tick
    for the bowels. This generally should not be modified as part of the character's base stats.
- *Diuresis*
    A scaling factor that applies to _all_ fill rates from meals, as well as the base fill rate.  
    The internal name of the state is `diuresis`; the default is 1.0. This usually should not be modified as
    part of the base stats; it is present mostly to provide a focus for diuretic and laxative items or spells.
- *Night Diuresis*
    A scaling factor that affects how much more slowly the bladder or bowels fill at night.  
    The internal name of the state is `night_diuresis`; the default is 0.25. Increase for characters who need
    to go frequently in the night.
- *Night Threshold*
    The fatigue threshold at which characters have a chance of waking up with the need to go.  
    The internal name of the state is `night_threshold`; the default is 50. Increase for characters who tend
    to wet or soil the bed without waking up. Note that if you set this at 100, the character may wake up at
    the point of leaking; increase beyond 100 to _guarantee_ that the character will have a nighttime accident
    if they need to go in the night.

Each character also has the following transient state values:

- *Volume*  
    How much is in there, naturally. The name of the stat is `volume`.
- *Fatigue*  
    How tired the bladder or bowel is, from 0-100. This can go over 100, but then leaking begins to happen.
    The name of the stat is `fatigue`.

The game also keeps track of how many consecutive rounds the character has been in the "Peeing/Pooping" state so that it can apply the appropriate increased leak chance.

## Status Effects, Items, Spells
At minimum, the game author must have at least eight status effects defined in the database: "Need to Pee", "Desperate to Pee", "Bursting to Pee", "Peeing", and the four equivalents for pooping. (If the author does not involve pooping in their game, they do not need the corresponding status effects.)

The OmoSystem code detects which status effects to use by text in the Note field. This note must be in the format:

    <OmoSystem:urge:(bladder|bowel):(need:desperate:bursting:leaking)>

The default OmoSystem game has these status effects already defined.

Status effects, items, weapons, armor, and spells can have notes applied that will modify the character's current statistics. These notes take the format:

    <OmoSystem:status:(bladder|bowel):(variable-name):(amount or %)[:(duration)]>

The `variable-name` can be any of the named stats above (including volume and fatigue!).  
If the `amount` is a fixed number, it will increase the value by that exact amount; if it is followed by `%`, it will be a percent adjustment to the amount. Positive values increase by that percent, negative values decrease; thus, `100%` will double the value and `-50%` will halve it.  
The `duration` is a number of ticks that the effect will persist. If this is `-`, the effect is _permanent_; if the duration is not present, the effect will apply as long as the associated game element.

### Recommendations
Effects that are directly on items should generally have a duration (unless they apply to `volume` or `fatigue`). Spells usually should _not_ have an effect directly applied unless they are a permanent adjustment; for time-limited effects, it usually makes more sense for the spell to apply a status effect. Most status effects, weapons, or armor don't need a duration; they apply as long as they are present and disappear when removed.

## Characters

Actors may have their initial bladder or bowel control modified by text in the Note field, in the following format:

    <OmoSystem:character:(bladder|bowel):(modifier)>

Notes can also be applied to character classes; if there are notes on both the class and the actor, they are cumulative.

The `modifier` is either a sequence of `(variable-name):(amount or %)` as with effects, or a preset that automatically applies a collection of stats at once.