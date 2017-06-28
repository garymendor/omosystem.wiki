# The Player's View

Characters can eat food and drink liquids. Certain items (particularly potions) will have the effect of being a liquid drink on top of its normal magical effects.

It takes some time for food and drink to be digested and show up in the [[bladder or rectum|Bladder-bowel-simulation]]. Eating and drinking more can speed up this process; becoming dehydrated or starving may slow it down.

To avoid the tedium of having to explicitly eat or drink, the game author may configure your characters to automatically eat or drink on set occasions.

# The Game Author's View

## Configuring Items
Items can have the following note applied which will cause them to be treated as food or drink when used:

    <OmoSystem:meal:(bladder|bowel):(volume):(stomach_time):(digestion_time):(absorption_time)>

Liquids will modify the `bladder`, while solids will modify the `bowel`. All times are in ticks. An item can have multiple notes of either kind.

You can also cause characters to eat and drink directly in script without setting up an explicit database item:

`OmoSystem::consume_meal(actor_id, meal_note, delay)`  
Causes the specified `actor_id` to consume a food or drink item with the statistics specified in `meal_note`. If `delay` is not `nil`, then the meal item will not be consumed until that many ticks have passed.

I am still trying to devise a system for setting up a regular meal schedule; the challenge is making sure it's easy to revise the schedule later. For now, the `delay` option on `consume_meal` may be enough if you want to simulate a non-adventurer's food and drink schedule.

# The Developer's View

I am still devising the exact model I intend to use for digestion; after reading up on how the actual human digestion and kidneys work, I'd like to actually have some degree of realism, but not to the point that I get bogged down in writing the simulation or end up with something _too_ realistic to make for interesting gameplay. The following will contain my thoughts so far.