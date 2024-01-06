# Game
## Game
`Game` - Object in charge of managing the game
Data:
* `GameState (object)`
* `Map (object)`
* `Players (object)`

## Players


## Map
`Map` - in charge of managing the tile map
Data:
* `tiles (tile[][])`

## Tile
`Tile` - in charge of holding data for individual tiles
Data:
* `isTraversable` - can a unit move through here
* `unit (unit)` - contains unit object if occupied