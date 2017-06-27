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
- *Stop Peeing* or *Stop Pooping*  
    If the character is already peeing or pooping, attempts to stop doing so. This can fail, and is more 
    likely to fail the longer the character was going.
- *Keep Going*  
    If the character is already peeing or pooping, they continue to do so.

## Food and Drink

Various items can act as food or drink, which will cause the character's bladder or bowels to fill faster. There is a delay from the time the character consumes the meal, after which it increases the character's need at a steady rate. Diuretics and laxatives can increase the rate of _all_ meals previously consumed.

# The Game Author's View

The bladder/bowel system runs as a simulation that, by default, executes one tick each map step or combat round. In homage to D&D3e, the simulation is balanced around the idea that each tick is 6 seconds.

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
    The fatigue threshold above which characters have a chance of waking up with the need to go.  
    The internal name of the state is `night_threshold`; the default is 40. Increase for characters who tend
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

Status effects, weapons, armor, items, and spells can have notes applied that will modify the character's current statistics. These notes take the format:

    <OmoSystem:status:(bladder|bowel):(variable-name):(amount)>

The `variable-name` can be any of the named stats above (including volume and fatigue!).  
If the `amount` is a number followed by a % sign, it is a percentage adjustment, in the form of a _difference_ from 100%. Thus, an amount of `100%` will double the stat, and an amount of `-50%` will halve it. If the `amount` is just a number, it is a fixed offset from the stat's base value

For status effects, weapons, and armor, the effect persists until the status effect expires or the weapon or armor is unequipped. For items and spells, the effect is _permanent_; if you want items or spells that have a temporary effect, have them apply a status effect instead.

If multiple temporary effects apply to the same stat at once, all percentages are added together and applied to the base stat, then all fixed offset are added to the result. Thus, if the character has a base bladder `capacity` of 480mL and has two effects with three modifiers of `bladder:capacity:-50%`, `bladder:capacity:10%`, and `bladder:capacity:120`, then their current `capacity` is

    (480 * (100% - 50% + 10%)) + 120
    (480 * 60%) + 120
    288 + 120
    408

## Food and Drink

Items that act as food or drink (or spells that cause the same effects) modify the bladder or bowel volume incrementally rather than instantly. This is modeled by having foodstuffs start in the "stomach" state, remain there for a period of time; move to the "digestion" state for a period of time; and finally, move to the "absorption" state. The bladder and bowels are only updated during the absorption phase. (The reason for separate "stomach" and "digestion" states is to allow the possibility for the stomach being full.)

Items with a food value can have the following note applied:

    <OmoSystem:meal:(bladder|bowel):(volume):(stomach_time):(digestion_time):(absorption_time)>

Liquids will modify the `bladder`, while solids will modify the `bowel`. All times are in ticks.

If the current character's diuresis rate is other than 1, the times given are scaled accordingly. For example, if the diuresis rate is 3, three ticks will be deducted from the food state times instead of 1.

Some examples based on real-world numbers:

*Glass of water:* `<OmoSystem:meal:bladder:240:50:250:1200>`  
Represents a typical (240mL) glass of water.  
*Hamburger:* `<OmoSystem:meal:bowel:240:1200:21600:1200>`  
Represents a typical hamburger.

_Editor's note: I am considering implementing capacity systems for both the stomach and digestion phases. Exceeding stomach capacity would trigger a "Bloated" status effect, and exceeding the much larger digestion capacity would immediately move some excess volume into the absorption phase. This latter effect would better simulate a recent solid meal pushing older meals through the colon, i.e. needing to poop soon after eating even though the meal you actually ate isn't due out until tomorrow._

## Characters

Actors, classes, and enemies may have their initial bladder or bowel control modified by text in the Note field, in the following format:

    <OmoSystem:character:(bladder|bowel):(modifier)>

If an actor and the actor's class both have notes, the effects are cumulative.

The `modifier` is either a sequence of `(variable-name):(amount or %)` as with effects, or a preset that automatically applies a collection of stats at once. If multiple modifiers are present, they are resolved in the same manner as multiple temporary effects before modifying the default value. Thus, an actor with a note of

    <OmoSystem:character:bladder:small>
    <OmoSystem:character:bladder:capacity:-10%>

will have a capacity of 336 mL (70% of normal).

The following presets exist and can be applied to either bladder or bowels.

- `large`: `capacity:20%`
- `small`: `capacity:-20%`
- `strong`: `weakness:-1`
- `weak`: `weakness:1`
- `urgent`: `threshold:50`
- `very-urgent`: `threshold:70`
- `no-warning`: `threshold:120`
- `can-stop`: `stopping:-10`
- `leaky`: `stopping:10`
- `fast-metabolism`: `diuresis:50%`
- `bedwetter`: `night_diuresis:50%`
- `non-waking`: `night_threshold:40`

# Scripting

The following script commands exist for game authors to exercise more control over the bladder/bowel system or to do things that are beyond the scope of database notes.

`OmoSystem::simulate(actor_id, ticks, options)`
Immediately run the simulation for the specified `actor_id`, for the number of ticks specified in `ticks`, with the specified `options`. This is suitable for cutscenes, such as attending class in school or sleeping in the inn. If `actor_id` is `nil`, the simulation will be run for the whole party. If `ticks` is `nil`, it will look in a variable to determine how many ticks to run; if it cannot find the variable, it will run one tick.

`OmoSystem::simulate_on_move(ticks, options)`
On each party movement, run the above `simulate` command for the whole party each time the player moves. This should generally be run in a self-deleting autorun event, so as to start the simulation when the map loads.

For the above commands, the `options` parameter is a hash which defines the following keys:
- `break_switch`
    End the simulation prematurely if something "interesting" occurs (by default, if a character's desperation
    state changes or they start leaking) and set the specified switch (by numeric ID or string name) to true.
- `break_self_switch`  
    End the simulation prematurely if something "interesting" occurs (by default, if a character's desperation
    state changes or they start leaking) and set the specified self switch to true. Both `break_switch` and
    `break_self_switch` can be specified, and both switches will be set on break.
- `ticks_variable`  
    The name (if a string) or ID (if a number) of a variable that will contain the number of ticks to run. If
    the number of ticks was specified in the call to `simulate`, the variable will be set to this value before
    starting the simulation; if the number of ticks was `nil`, the existing value of the variable will be used.
    When the method ends, the variable is set to the number of ticks remaining.
- `night`  
    If set to `true`, the simulation runs in night mode. The characters' bladder and bowel fill rates
    are modified by their `night_diuresis` stat, and instead of breaking when the desperation state changes, it
    has a chance to break when their fatigue goes above the right `night_threshold`. It will _not_ break on
    leaking.
- `text_on_change`  
    If set to `true`, an individual line of text will be sent to the player each time a character's desperation
    state changes or they leak. If not set, this will default to `false` if the number of ticks to run is
    greater than 1 and neither of the `break` options is set, or `true` otherwise.
- `text_on_summary`  
    If set to `true`, text will be sent to the player summarizing all the things that occurred during the
    simulation. If not set, this will default to `true` if the number of ticks to run is
    greater than 1 and neither of the `break` options is set, or `false` otherwise.

An empty hash `{}` can be passed to use the defaults.

## Sample scenarios:

**Scenario:** Simulate a one-hour class session for one character where no bathroom breaks are allowed, and summarize whether they had an accident during class.
- **Code:** `OmoSystem::simulate(3, 600, {})`
- **Explanation:** This call will run the simulation for 600 ticks (one hour at 6 seconds per tick) for actor 3. It will use the default options; since there was more than one tick and no `break` option was set, it will send text summarizing what happened to the character (what desperation state they were in at the end of the period and how much, if any, they may have leaked).

**Scenario:** Sleep at the inn, pausing the simulation if anyone wakes up needing to go to the bathroom.
-- **Code:** `OmoSystem::simulate(nil, 4800, {"night" => true, "break_switch" => "Wake at night", "ticks_variable" => "Nighttime remaining"})`
-- **Explanation:** This call will run for eight hours in night mode. If a character wakes up needing the bathroom during that time, the simulation will stop and set the "Wake at night" variable to true, with the number of ticks remaining in "ticks_variable".

**Scenario:** In the previous scenario, a character woke up to go to the bathroom. Finish running the rest of the  night.
-- **Code:** `OmoSystem::simulate(nil, nil, {"night" => true, "break_switch" => "Wake at night", "ticks_variable" => "Nighttime remaining"})`
-- **Explanation:** This time, the number of ticks was not specified, so the number of ticks left over from the previous call is used. If no one wakes up this time, the "Wake at night" switch will be false and the "Nighttime remaining" variable will be 0.