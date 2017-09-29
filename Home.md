# Code architecture

## Packages

### pfg.kraken

For the moment, a catch-all package. The most important file here is `Kraken.java`, of course.

`Kraken.java` has two goals : initialize the library and offer a wrapper for TentacularAStar.

### pfg.kraken.astar

- `AStarNode.java` : a structure manipulated by A*
- `TentacularAStar.java` : the A* itself. It is a classical A*, the tentacle part is done in `TentacleManager.java`
- `CheminPathfindingInterface.java` and `DefaultCheminPathfinding.java` are for the moment unused.

### pfg.kraken.astar.tentacles

How to compute the tentacles

Important file : `TentacleManager.java`, that gives the tentacles to the A*, checks the collision, …

### pfg.kraken.astar.tentacles.types

Some tentacles types.
UNUSED : `StraightningTentacle.java`, `TurnoverTentacle.java`

### pfg.kraken.dstarlite

The heuristic of the A*.

### pfg.kraken.exceptions

Self-explanatory

### pfg.kraken.memory

The memory pools of the A*

### pfg.kraken.obstacles

Some obstacles with colliding check code.

### pfg.kraken.robot

Two structures :
- `Cinematique.java` contains the cinematic data.
- `CinematiqueObs.java` contains the cinematic data + the obstacle of the robot at this point (used for collision check)

### pfg.kraken.utils

- `XY.java` : a position, read only
- `XY_RW.java` : a position, read and write
- `XYO.java` : rarely used, contains a position and a orientation
