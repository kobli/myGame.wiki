Brief description
=====================
This will be a multiplayer online first person 3D game focused on PVP using magic and spells. It will encourage cooperation between players, tactics and creation of custom spells.

Key aspects (by priority)
--------------------
- fun to play - independent on players experience
- group friendly
- success does not depend on grinding (= repetitive task)
- no pay-to-win
- non-time-consuming
- success slightly depends on understanding the game (or the opponents should have similar skill level)
- success depends on cooperation
- success depends on tactics and usage of environment
- bad players in team should not ruin the game for others too much
- possibility to choose the pace

Networking model
-------------------
- everyone can host their own server
- servers register themselves with the master server, clients then obtain server list from the master server

Game mechanics
=====================
Battles
---------------
- number of players in battle: 10 - 100?
- modes: DM, TDM, assault/defense, domination, "escorting a prisoner"

Character
--------------
- has following attributes:
    - health
    - max health
    - health regeneration rate
    - power
    - defense
    - movement speed
    - casting speed
- when he dies, he may respawn according to game mode
- has a class (see later)
- has (fixed?) number of bodies (which are recovered after the spell destructs)

Spell system
---------------
- spell consists of at least one body and any number of effects
### Spell body
- has these attributes:
    - power
    - radius
    - speed
- stronger/larger/faster spells can be created by adding more bodies into the spell

### Spell effect
- the power of the spell is divided between effects
- when the spell hits a character, the effects affect character attributes

Character classes
---------------
- a character has always one class
- each class has different spell effects available
- classes may also differ in number of spell bodies available to the character and in character attributes

Maps
--------------
- the maps are procedurally generated
- players can alter the terrain using their spells 

Influences
-------------
#### Lineage 2 (C4 / C6)
    - awesome atmosphere (music, locations), not overdesigned armor, too much grind (takes too much time, often kind of forces you to play), difficult to play with friends if they start later, simple interface compared to modern MMOS, coop
#### The Lord of the Rings (movie) 
    - great story, magic, realistic looking
#### The Lord of the Rings Online
    - free to play but later becomes pay to play / grind
#### League of Legends, Heroes of the Storm (MOBA)
    - too fast for some people
    - important to know the characters and their skills
    - play at any time, for as long as you want
#### World of Tanks
    - problematic matchmaking (why not based on skill?)
    - fun to play for beginners
    - coop

Target platform
----------------
- Linux
- Windows