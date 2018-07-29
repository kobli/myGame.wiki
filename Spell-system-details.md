Features
-----------------
- possibility to create macros (= custom spells) + predefined ones for beginners
    - macros can contain other macros
- if a character is hit by a spell with no effects, the spell he is holding absorbs the other one / he picks it up
- spell launching modes
	- direct
	- indirect (spell falls from the sky)
	- handing to another player

Casting process
------------------
- players create/manipulate spells by issuing commands (see the list further down)
- commands are added into queue and executed on FIFO basis
- casting interruptions
	- movement
		- reset progress of the command currently being executed
		- continue processing the queue when the character has stopped
	- damage taken
		- reset progress in current spell component
		- cancel spell
-	player can move (slower?) while holding a spell

Spell commands
-----------------
- spell_body_create(< power > < radius > < speed > die{map,player}) - < power >,< radius >,< speed > specify a ratio, in which the "magic force" should be distributed; "die" clause specifies when should the spell die (here on collision with map and player - whichever comes first); if holding a spell, the new one will be appended
- spell_launch_direct_now - resets casting and launches the spell in look direction
- spell_abort_now - aborts casting and empties the entire queue
- spell_cancel_now - cancels the currently held spell and resets casting
- spell_effect_create < effect > - < effect > is one of the following: fire, heal


Classes and their magic effects
-----------------
### Damage dealer
- (fire)ball
- we might split this class into several elemental DDs, each with his own element - these elements would empower/inhibit each other

### Healer
- heal

### Buffer
- character attribute modifier

#### more spell ideas (ordered by importance and feasibility)
- portals
- cancel spell (for enemy structure destruction and, my own permanent spells, single use spell block (shield))
- hold spell (blocks an enemy spell - could be that a player can have only several spells active containing the same effect)
- baricade
- tornado (lifts player up into the sky)
- spawn a boulder (rolls downhill and deals damage if it hits a player according to its speed)
- spell attribute altering field (the specified attribute of spells flying through this area will change)
- mobile base that serves as a spawn point and can be relocated and captured(?) by the enemy -- (structure -> only builder can manipulate those?)
- reporter? when something triggers the trigger, report ... (maybe show something on a map? or send msg to owner)
- camera (palantir)
- gravity altering field
- manipulate terrain
- change weather (fog/rain/snow/cloud), day/night ... how does this affect the gameplay?
