# The Player's View

Characters can eat food and drink liquids. Certain items (particularly potions) will have the effect of being a liquid drink on top of its normal magical effects.

It takes some time for food and drink to be digested and show up in the [[bladder or rectum|Bladder-and-Bowel-Simulation]]. Eating and drinking more can speed up this process; becoming dehydrated or starving may slow it down.

To avoid the tedium of having to explicitly eat or drink, the game author may configure your characters to automatically eat or drink on set occasions.

# The Game Author's View

## Configuring Items
Items can have the following note applied which will cause them to be treated as food or drink when used:

    <OmoSystem:meal:(liquid):(calories):(roughage)>

A meal has a `liquid` volume, a volume of digestible `calories`, and a volume of `roughage` (drinks will be primarily liquid). Poop will be roughly 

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
4. [Physics, Poop, and Questionable Medicine](http://scienceblogs.com/builtonfacts/2009/04/30/physics-poop-and-questionable/)

## Object Model

### Food
_Food_ in the digestive system will consist of four components - `liquid`, `calories` (representing the part of solid food that can be digested), `nutrition` (digestible solid food that has been digested or needs no digestion), and `roughage` (the part of solid food that is not digested). Drinks will, of course, be all or mostly liquid; most solid food will potentially have all components (only very dry crackers and jerky will lack liquid). (If we were to simulate flatulence, we would add a `gas` component, that would be present in carbonated beverages and introduced in the large intestine by fermentation of unabsorbed nutrition or calories. Simulating gas may be skipped for the early releases.)

Based on reference (3), 240mL of hamburger with pickle relish consists of 149.13mL of water and 7.8g of dietary fiber (assuming that's all cellulose at a density of 1.5g/cm<sup>3</sup>, that's 5.2mL of fiber). That leaves 85.67mL of digestible material; lacking any better understanding, we'll assume about half of that needs stomach digestion and half can be absorbed by the small intestine. That gives our hamburger liquid:calories:nutrition:roughage values of 149:43:43:5. This will be our baseline food for analyzing the rest of the system. As a full meal, we will add 240mL of liquid, so the total meal will be 389:43:43:5.

The digestive system itself consists of the _stomach_, _small intestine_, _large intestine_, _bloodstream_, _bladder_, and _rectum_. Food will be transferred between these elements as the digestion process proceeds.

### Containers
All containers (stomach, small intestine, etc.) will have a standard interface (set of methods or accessors) that they expose to other containers; as with Ruby in general, this is a duck-type in the sense that containers are supposed to expose the appropriate methods, or at least as many as their type of container is expected to support. In Ruby terms, all containers should expose at least the following interface:

    class IContainer
      # The current volume of liquid, in mL.
      attr_reader :liquid
      # The current volume of undigested calories, in mL.
      attr_reader :calories
      # The current volume of digested calories, in mL.
      attr_reader :nutrition
      # The current volume of roughage, in mL.
      attr_reader :roughage
    
      # The primary output target, i.e. which container will receive output.
      attr_reader :output_target
    
      # Sets up the container; generally, +simulate+ will fail unless this method is called.
      def setup(output_target, modifiers)

      # Receive new content.
      def receive(liquid, calories, nutrition, roughage)
      end
    
      # Run a single step of the simulation.
      def simulate
      end
    end

Note that some containers need not expose all of the current-volume properties (for example, nothing downstream of the stomach exposes a `calories` property, as the stomach is supposed to convert all `calories` to `nutrition`, and nothing downstream of the small intestine exposes `nutrition`, as the small intestine absorbs all `nutrition`.) Additionally, some containers have more than one output target (the _small intestine_ outputs to both the _bloodstream_ and the _large intestine_); if so, the `setup` method will contain an additional required parameter for the secondary output target.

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

    def simulate_stomach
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
      @small_intestine.receive(_liquid_transfer, _nutrition_transfer, _roughage_transfer)
    end

### Small intestine
The small intestine takes digested food from the stomach, absorbs nutrition (and optionally water), and passes the remainder to the large intestine. The two destinations for volume out of the small intestine are the _bloodstream_ (liquid and nutrition) and the _large intestine_ (liquid and roughage).

Being a _very_ long and narrow tube, the small intestine cannot be modeled as a single compartment like the stomach was. Rather, we will model it as a series of chambers, each of which moves its contents (_chyme_) from one to the next, and from the last to the large intestine.

There are two processes at play in the small intestine - absorption of nutrition and absorption of water. We will model nutrition absorption simply as a steady rate of removal of nutrition volume from the chyme such that it will be all gone by the end; this is an oversimplification, but it'll do. (For now, we'll ignore hunger, but we could later try to model that by having the bloodstream receive the nutrition and then use the bloodstream's nutrition level to determine hunger.)

Absorption of water primarily proceeds by osmosis, which means that the rate of transfer of fluid between the small intestine and the bloodstream will be proportional to the difference in concentration ratios, modified by their relative pressure. Since our model meal and the percentage of water in feces by volume are both around 80%, we're going to assume that the normal bloodstream's concentration and pressure are such that the target concentration in the intestines is 80%.

If it takes 5 minutes for 480mL of water to be absorbed<sup>(2)</sup>, that means the diffusion rate is such that at a concentration difference of 20%, the diffusion rate is 480mL/5min, or 9.6mL/tick; thus, the diffusion rate is 48mL/tick multiplied by the difference in concentration ratios.

Food spends 3 to 5 hours in the small intestine<sup>(1)</sup>, and the maximum volume of the small intestine can be estimated as about 3 liters<sup>(4)</sup>. If we assume the small intestine can process its full volume in three hours, that means that the _maximum_ flow rate is 1000mL/hour or (rounding) 1.2mL/tick. Let's say that the flow rate is proportional to the existing volume, so if a chamber is half full, it'll only move to the next chamber at 0.6mL/tick; thus, a given meal always takes 3 hours to process.

We will model bulk laxatives by applying an offset to the concentration rates (treat the intestines' water concentration as lower than it is, so that the intestinal contents balance out at a higher proportion of fluids) and stimulant laxatives by increasing the base flow rate directly.

We will model the small intestine as a series of four chambers with a maximum volume of 750mL each.

The small intestine as a whole has the following properties:
- `volume`: 750mL
- `diffusion`: 48mL/tick
- `flow`: 1.2mL/tick

Each chamber of the small intestine has:
- Transient properties: `liquid`, `nutrition`, `roughage`

The algorithm will be:

    def simulate_chamber(index)
      _chamber = @chambers[index]

      # Absorb nutrition
      _chamber.nutrition = _chamber.nutrition * (@chambers.count - index - 1) / @chambers.count

      # Transfer water
      _concentration_diff = @body.concentration_for_intestine - _chamber.liquid / \
        (_chamber.liquid + _chamber.nutrition + _chamber.roughage)
      _liquid_amount = _concentration_diff * @diffusion
      _chamber.liquid = _chamber.liquid + _liquid_amount
      @body.receive(-_liquid_amount)

      # Move through small intestine
      _total_volume = _chamber.liquid + _chamber.nutrition + _chamber.roughage
      _transfer_amount = @flow * _total_volume / @volume
    
      _liquid_transfer = _transfer_volume * _chamber.liquid / _movable_volume
      _nutrition_transfer = _transfer_volume * _chamber.nutrition / _movable_volume
      _roughage_transfer = _transfer_volume * _chamber.roughage / _movable_volume
      _chamber.liquid = _chamber.liquid - _liquid_transfer
      _chamber.nutrition = _chamber.nutrition - _nutrition_transfer
      _chamber.roughage = _chamber.roughage - _roughage_transfer
    
      if (index + 1 < @chambers.count) then
        _next_chamber = @chambers[index+1]
        _next_chamber.liquid = _next_chamber.liquid + _liquid_transfer
        _next_chamber.nutrition = _next_chamber.nutrition + _nutrition_transfer
        _next_chamber.roughage = _next_chamber.roughage + _roughage_transfer
      else
        @large_intestine.receive(_liquid_transfer, _roughage_transfer)
      end
   end

### Large intestine
The large intestine, in the real world, reclaims water from the small intestine's contents and performs fermentation on undigested food. In our simplified model, the large intestine contains only liquid and roughage, and exists mostly to provide a time delay between small intestine and rectum. The large intestine's input is the _small intestine_, and its outputs are the _bloodstream_ (liquid) and the _rectum_ (liquid and roughage).

The large intestine's volume is 5 liters<sup>(4)</sup>, and food spends 36 hours in the large intestine<sup>(1)</sup>. We'll model the large intestine with the same formula as the small intestine, minus the nutrition, but this time the `volume` is 1250mL per chamber and the base flow rate is 5000mL/36 hours, rounded to 0.24mL/tick.

Bulk laxatives, again, will modify the large intestine's effective concentration, and stimulant laxatives the base flow rate.

If we wanted to model diarrhea and constipation, we could have the rectum continue to keep track of the liquid/roughage ratio. For now, the liquid and roughage volumes will simply be summed together as feces volume before being transferred to the rectum.

One last oversimplification: In the real world, feces is transferred from the sigmoid colon to the rectum in a mass movement<sup>(1)</sup>. For now, we're going to ignore that and have it trickle in small increments per tick, the way it does for the bladder. We may change that later if it turns out that modeling a mass movement will make for a better representation of defecation urgency.

### Bloodstream
The bloodstream is the (literal) mass transit system of the body. For our purposes, the aspect of the bloodstream we're interested in modeling is hydration - the amount of water in the body.

The human body has 5 liters of blood, and blood plasma is 92% water (plus blood cells, but those don't affect osmosis with the intestines and kidneys). We're going to model the bloodstream as just a container of liquid with a fixed volume of solids.

The transfer rate between the bloodstream and intestines is modified by multiplying the current liquid/volume ratio by a fixed factor before reporting it to the intestines.

Finally, the rate of transfer to the bladder is also based on the current ratio (more later)

The properties of the bloodstream are:
- `intestine_ratio`: 0.87
- `solids`: 400mL
- Transient property: `liquid`

    def concentration_for_intestine
      (@liquid * @intestine_ratio) / (@liquid + @solids)
    end
