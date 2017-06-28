# The Player's View

Characters can eat food and drink liquids. Certain items (particularly potions) will have the effect of being a liquid drink on top of its normal magical effects.

It takes some time for food and drink to be digested and show up in the [[bladder or rectum|Bladder-and-Bowel-Simulation]]. Eating and drinking more can speed up this process; becoming dehydrated or starving may slow it down.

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

Note that any values and times below come from cursory web searches and layman's analysis, and should not be considered accurate scientific information about human digestion.

References used in the below analysis:
1. [Food's journey through the digestive system](https://www.sciencelearn.org.nz/resources/1849-food-s-journey-through-the-digestive-system)
2. [An Explanation of Water and Your Body](https://thecoffeelicious.com/an-explanation-of-water-and-your-body-e8edf9071b0f)
3. [Volume to Weight: pickle relish, hamburger](http://www.aqua-calc.com/calculate/food-volume-to-weight/substance/pickle-blank-relish-coma-and-blank-hamburger)

## Object Model

### Food
_Food_ in the digestive system will consist of four components - `liquid`, `calories` (representing the part of solid food that can be digested), `nutrition` (digestible solid food that has been digested or needs no digestion), and `roughage` (the part of solid food that is not digested). Drinks will, of course, be all or mostly liquid; most solid food will potentially have all components (only very dry crackers and jerky will lack liquid). (If we were to simulate flatulence, we would add a `gas` component, that would be present in carbonated beverages and introduced in the large intestine by fermentation of unabsorbed nutrition or calories. Simulating gas may be skipped for the early releases.)

Based on reference (3), 240mL of hamburger with pickle relish consists of 149.13mL of water and 7.8g of dietary fiber (assuming that's all cellulose at a density of 1.5g/cm<sup>3</sup>, that's 5.2mL of fiber). That leaves 85.67mL of digestible material; lacking any better understanding, we'll assume about half of that needs stomach digestion and half can be absorbed by the small intestine. That gives our hamburger liquid:calories:nutrition:roughage values of 149:43:43:5. This will be our baseline food for analyzing the rest of the system. As a full meal, we will add 240mL of liquid, so the total meal will be 389:43:43:5.

The digestive system itself consists of the _stomach_, _small intestine_, _large intestine_, _body_, _bladder_, and _rectum_. Food will be transferred between these elements as the digestion process proceeds.

### Stomach
This is where food enters the system; its purpose is to break down digestible components into a form that can be absorbed further down the system. The stomach doesn't absorb anything into the bloodstream, so the small intestine is the only transfer destination from here.

The maximum volume of the adult human stomach is about 1000mL, though it should probably feel full (i.e impose a "Full" status effect) well before that. It takes 2-6 hours for the stomach to empty on average<sup>(1)</sup>, but water on an empty stomach can be absorbed in as little as 5 minutes<sup>(2)</sup>. Thus, the rate of transfer to the small intestine should vary on the proportions of food in the stomach, with mostly-liquid stomach contents transferring very quickly and mixtures transferring more slowly.

Furthermore, reference (2) suggests that the reason food transfers more slowly is because it must be digested first. So in addition to being a holding tank, the stomach will also be changing `calories` to `nutrition`, and the only values that will pass to the small intestine will be `liquid`, `nutrition`, and `roughage`.

We will assume our model meal takes a total of two hours to completely clear the stomach, and that a model drink of one pint (480mL) by itself will clear in 5 minutes.

The _digestion_ process will be modeled by a fixed rate at which `calories` are converted to `nutrition`. We will set the total digestion time to be 2 hours; thus 43mL of `calories` are digested in 2 hours, for a rate of 0.36mL/hour, or 0.0006mL/tick. (We'll round that up to 0.001.)

The _emptying_ process will be modeled by a variable rate at which `liquid`, `nutrition`, and `roughage` are transferred. For pure liquid content, the transfer rate will be 480mL in 5 minutes, or 9.6mL/tick. For our model meal with about 80% liquid, the transfer rate is 480mL in 2 hours, or 0.4 mL/tick. Given the substantial scaling ratio, we'll use an exponential model, where the transfer rate at 0% solid is 9.6mL/tick and at 20% solid is 0.4mL/tick; this gives us f(x)=9.6e<sup>-15.89027x</sup>, which we can round to f(x)=9.6e<sup>-16x</sup>.

The stomach will be modeled as follows:
- `volume`: 1000mL
- `fullness`: 500mL
- `digestion_rate`: 0.001mL/tick
- `liquid_rate`: 9.6mL/tick
- `solid_exponent`: -16
- Transient properties: `liquid`, `calories`, `nutrition`, `roughage`

The algorithm will be:

    # Digest food
    _digested = (@calories > @digestion_rate) ? @digestion_rate : @calories
    @calories = @calories - _digested
    @nutrition = @nutrition + _digested
    # Determine how much food to move
    _solid_volume = @nutrition + @roughage
    _movable_volume = _solid_volume + @liquid
    return if _movable_volume < 0.1 # Be safe
    _transfer_volume = @liquid_rate * Math.exp(_solid_volume * @solid_exponent / _movable_volume)
    _transfer_volume = (_transfer_volume > _movable_volume) ? _movable_volume : _transfer_volume
    # Move food
    _liquid_transfer = _transfer_volume * @liquid / _movable_volume
    _nutrition_transfer = _transfer_volume * @nutrition / _movable_volume
    _roughage_transfer = _transfer_volume * @roughage / _movable_volume
    @liquid = @liquid - _liquid_transfer
    @nutrition = @nutrition - _nutrition_transfer
    @roughage = @roughage - _roughage_transfer
    send_to_small_intestine(_liquid_transfer, _nutrition_transfer, _roughage_transfer)