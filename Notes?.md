```

Data:
  Ships:
    location:
	spaces: [
	  1: {hit: T|F, Coords: (x,y}
	  2: {hit: T|F, Coords: (x,y}
	  3: {hit: T|F, Coords: (x,y}
	  4: {hit: T|F, Coords: (x,y}
        ]

  player:


Functionality:

  Turns:
    player:
    action:



interface:
  NewGame:

  Take Turn:
    player:
    Action:

  Status:
    Player:

  JoinGame:

Func DoesCoordHitShip(x,y):
  for ship in ships:
    if ship.at(x,y)
      ship.hit(x,y)
      return true
  retrun false
```