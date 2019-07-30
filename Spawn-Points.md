# Spawn Points
Hide and Seek allows changing the map spawn points for each team.
It works by teleporting players after they spawn.

Spawn points are saved on **SM_PATH/configs/hideandseek/spawnpoints.cfg**


***

## How to add spawn points

```
"map name"
{
	"red"
	{
		"max" "4" // X         Y            Z
		"origin1" "593.032227 -745.236145 -251.9"
		"origin2" "1035.091553 -289.402496 -251.9"
		"origin3" "1368.994873 -729.206787 -251.9"
		"origin4" "1014.384460 -1221.124146 -251.9"
	}
	"blue"
	{
		"max" "2"
		"origin1" "2638.1 648.6 -251.9"
		"origin2" "-568.0 626.3 -251.9"
	}
}
```
The first key is the exact map name. The second key is the team. 
**max** is the number of spawn points.
**originN** are the coordinates vector for the spawn point.

Adding spawn points:

1. Go to where you want a spawn point to be.
2. Type **getpos**.
3. Copy the coordinate values from setpos.

Example:

`setpos -329.278961 -1539.730347 324.031311;setang 12.210025 168.986603 0.000000`

The coordinates are `-329.278961 -1539.730347 324.031311`

Use setpos to test the spawn points. It is important to test because players might get stuck in the ceiling.

4. Save the coordinates to the config file.

### What to do if you get stuck on the ceiling
Subtract between 50-70 from the Z coordinate.

Example:

`-329.278961 -1539.730347 324.031311` should be `-329.278961 -1539.730347 270.0`

`1027.968750 -1615.564819 -153.968689` should be `1027.968750 -1615.564819 -210.0`

### Notes
* Max must always be the same number of origins listed
* Origin must be sequential