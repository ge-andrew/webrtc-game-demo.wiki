# Game
## Game
`game` - Object in charge of managing the game
Data:
* `gameState` (object)
* `map` (object)
* `hostPlayer` (object)
* `guestPlayer` (object)

## Player
`player` - Object in charge of player values
* `playerId` (string)
* `isHost` (boolean)
* `energy` (int)

## GameState
`gameState` - object in charge of game state
* `turn` (int)
* `hostPlayerId` (string)
* `guestPlayerId` (string)
* `gameIsCompleted` (boolean)

## Map
`map` - object in charge of managing the tile map
Data:
* `tiles` (tile[][])

## Tile
`tile` - in charge of holding data for individual tiles
Data:
* `isTraversable` (boolean) - can a unit move through here
* `contents` (object) - contains unit object or base object if occupied, else is contains null

## Base
`base` - object placed in tile to hold a player's base, units may be spawned from here
Data:
* `owner` (string) - the player id that the base belongs to
* `health` (int) - the hitpoints remaining

## Unit
`unit` - object placed in tile to hold a player's unit
Data:
* `owner` (string) - the player id that the unit belongs to
* `health` (integer) - the hitpoints remaining
