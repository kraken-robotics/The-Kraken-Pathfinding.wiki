# Configuration parameters (as of v1.1.0)

## Heuristic

Configuration key | Default value | Commentary
--- | --- | ---
NAVMESH_OBSTACLE_DILATATION | 100 | dilatation of the obstacles for the heuristic
LARGEST_TRIANGLE_AREA_IN_NAVMESH | 20000 | in mm²
LONGEST_EDGE_IN_NAVMESH | 200 | in mm
NAVMESH_FILENAME | "navmesh.krk" | the filename of the navmesh

## Physics

Configuration key | Default value | Commentary
--- | --- | ---
MAX_CURVATURE_DERIVATIVE | 5 | maximal curvature derivative, in m⁻¹s⁻¹
MAX_LATERAL_ACCELERATION | 3 | maximal lateral acceleration, in m/s²
DEFAULT_MAX_SPEED | 1 | default maximal speed, in m/s (or mm/ms)
MAX_CURVATURE | 5 | maximal curvature, in m⁻¹
STOP_DURATION | 800 | time taken by the vehicle to stop and restart
ALLOW_BACKWARD_MOTION | true | allow the pathfinding to find a path with backward motion by default

## Run parameters

Configuration key | Default value | Commentary
--- | --- | ---
SEARCH_TIMEOUT | 10000 | in ms
NODE_MEMORY_POOL_SIZE | 20000 | initial size
OBSTACLES_MEMORY_POOL_SIZE | 50000 | initial size

## Graphic parameters

Configuration key | Default value | Commentary
--- | --- | ---
GRAPHIC_ENABLE | false | start the graphic display or not
GRAPHIC_HEURISTIC | false | display the heuristic
GRAPHIC_TENTACLES | false | print the expanded tentacles
GRAPHIC_ROBOT_COLLISION | false | print the robot shadow along the trajectory
GRAPHIC_NAVMESH | false | display the navmesh
DISPLAY_GRID | true | display the grid
BACKGROUND_PATH | "" | background path ; empty if none. The window frame fits the image size.
SIZE_X_WINDOW | 900 | default width (when no background image) of the window frame, in px
SIZE_Y_WINDOW | 600 | default height (when no background image) of the window frame, in px
