### Rank placeholders
* ``%<number>.name%`` -> Returns the name of that top number in the ranking board
* ``%<number>.dmg%`` -> Returns the damage of that top number in the ranking board

### Player placeholders
* ``%player%`` -> Returns the name of the player
* ``%player.dmg%`` -> Returns the damage of the player
* ``%player.pdmg%`` -> Returns the damage of the player as a 0 to 1 value, if the player did all the damage this will be 1, useful for doing math for more complex chances
* ``%player.pdmg100%`` -> Returns the damage of the player as a 0 to 100 value, if the player did all the damage this will be 100, useful to show the value to the player
* ``%player.rank%`` -> Returns the rank of the player
#### LastHit placeholders
The same as player placeholders, but with ``lasthit`` instead of ``player``

### Mob placeholders
* ``%mob.name%`` -> Returns the name of the mob
* ``%mob.hp%`` -> Returns the HP of the mob

### General placeholders
* ``%boost%`` -> Returns the boost, it will use whichever is highest; the player boost or the global boost
* ``%math%`` -> Indicates that a math operation should be run in this string
