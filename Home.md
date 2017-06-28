# OmoSystem

The *OmoSystem Project* is a game created in [RPGMaker VXAce](https://www.rpgmakerweb.com/products/programs/rpg-maker-vx-ace) that's intended to be a baseline for people to create their own omorashi-themed RPGMaker games. It will include all the scripts to semi-realistically simulate bodily functions, underwear, and, well, the effects of performing bodily functions while wearing underwear.

In addition to the demo game itself, the scripts will also be available separately for people to copy and paste into their existing game projects.

_This is not an omorashi game!_ It is a toolkit for _making_ omorashi games. There is no storyline planned for this game - rather, there will be rudimentary gameplay elements intended for developers to observe the scripts in action, examine the game source, and understand how to use those elements as part of an actual story.

## Design Goals
The design goals of OmoSystem are:
- **Usable by non-developers**  
    I don't want to make someone have to be a scripting supergenius to use this thing. Unless you want to change
    some fundamentals of how the system works, you will be able to do almost everything you want just from the
    Database tab, and should have to write very little script of your own beyond a few very limited and simple
    method calls. And if you have an existing game you want to add my system to, you could either copy the
    scripts from my game into yours or download the script text files from this project, add or modify some
    database entries, and be ready to go.
- **Fetish flexibility**  
    I want to cater to as many varieties of omo fetish as I can manage. The system will support peeing
    and pooping; toilets, pulling down underwear in public, or going in the underwear; everything from full
    incontinence to iron bladders; status effects from needing to go or wearing dirty underwear; and as a stretch
    goal, a humiliation system.
- **Customizability**  
    Game authors should be able to change and tweak the most obvious things about it. It will be easy to turn
    off pooping, adjust the characters' level of incontinence, create spells, items, and status effects that
    affect a character's bodily functions, create new types of underwear, and so on.

## Features
The following features are planned for OmoSystem:
- **[[Bladder and Bowel Simulation]]**  
    This is the core - without this, there is nothing else. Characters' bladder and bowels will fill,
    things will happen when they start needing to go, and if they go long without a toilet, they will start
    leaking and eventually have an accident. Characters can be made incontinent in varying degrees and in
    semi-realistic ways - and their starting level of bladder and bowel control can be modified in-game by
    character advancement, spells, items, and status effects. Characters will be able to
    [[eat and drink|Digestion-Simulation]], and this will have a reasonable effect on their bathroom needs.
- **Underwear**  
    Underwear will be simulated in considerable detail, with stats that can be used to customize how
    underwear reacts when the character goes to the bathroom in them. You'll be able to make everything from
    lacy thongs to industrial-strength diapers. There will even be a place for adding art assets for underwear.
- **Player Actions**  
    The system will come with non-combat actions for changing underwear, using toilets, going to the bathroom
    in public (with or without underwear on) and whatever else I can think of. For combat, there will be further
    actions to represent a character being desperate while fighting, with the possibility of letting go in
    combat.
- **Events**  
    It will be straightforward for game authors to invoke the bladder/bowel simulation in the manner of their
    choice. They will be able to simulate things like a long class period (with or without bathroom breaks),
    a night at the inn (with the possibility of bedwetting), or time passing faster per-step on the world map
    than in town, dungeon, or building.
- **Humiliation/Discomfort (stretch goal)**  
    In addition to bladder and bowel stats, I'd like to be able to represent a character's humiliation as well.
    There would be a "humiliation" state (think of it as emotional HP) to represent how embarrassed a character
    is by accidents, and character statistics that modify how much effect that has. Those stats could even
    be used to restrict actions - a character with a high sense of shame might struggle with the conundrum of
    going behind a bush when there's no one around but their own party (in the form of a "go behind a bush"
    command repeatedly failing as they grow ever more desperate), whereas a shameless character will have no
    trouble wetting themselves outright, on stage, in a crowded auditorium.
    Similarly, I'd like a "discomfort system", allowing a more complex reaction to wet or soiled underwear than
    just having some combat-penalty status effect for dirty undies.