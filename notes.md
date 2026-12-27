# SpinToWin_JuniperJam
[The Very Serious Juniper Dev Game Jam](https://itch.io/jam/theveryseriousjuniperdevgamejam)
Theme: Spin to win

## Project Notes
Enemies spawn with the enemySpawnTimer (gets faster with time) (game.gd)
- currently we only have one enemy type (enemy_melee.gd)
- use _EnemyClass.gd for new enemies scripts (handles eg. health)

Player can use the Rotating obj to kill them.
- Player controls Rotating with fake inertia.
- The Godot DampedSpringJoint2D did not work for this, I programed a custom rope. (Rotating.gd)

There is a gameOver and pause screen.

## TODO
- enable/disable collisions in a level (for background loading)
- create levels
  - enemy types (ask ben about looks)
  - enemy cluster spawning
  - backgrounds
  - music
- smooth continuing between levels (get health back?)

### Level design
#### Level 1
introduction until boss
1. Intro wave (teach mechanics | story intro?)
2. Combo wave (different enemy types)
3.  wave ()
4. Chill wave (less intense)
5. Escalation wave (everything all together)
6. Boss
  - earn an ability from the boss?
#### Level 2
other faction
1. 
Escalation
Boss2
#### Level 3
faction1 vs faction2 ?

## Enemy Types
- slow+dumb meele (add optional obstacle pathfinding?)
- beefy+slow (bigger needs & more hits)
- shooting (big ball that is destroyable by rotating)
- interactive with rotating (shield/slow/block/bounce back)
- boss (with abilities, maybe bossbar?)
  - straigt laser
  - bullets
  - spawn smaller enemies
- mini boss? (boss without bossbar)
### deprecated
- quick (has pathfinding around enemies/obstacles)
- jumping (over obstacles/enemies (space frog))


## Ideas
sth circles the player/mouse
- and does damage
  - reward speed/circling/combos (rotation direction switches)
- click for speed
- clear enemies

## Levels
data:
- name (+ safeName ?)
- picture/icon?
load:
- Background
- Collisions
- World Borders
- Enemies types
- Music
handle:
- spawning (where/when)
- sounds
functions:
- start/pause/reset
signal:
- enemyDeath

### TODO.Ideas
smooth going into next level:
	load new levels behind current one
how to propagate settings? (eg. animation)
store level state somewhere (completed/high score)

Game > Levels > currentLevel
	- Background
	- Collisions
	- WorldBorder
	- Enemies
		= EnemyContainer (enemy instances)


## Infos
### user://
On Windows: %APPDATA%\Godot\app_userdata\Project Name
On GNU/Linux: $$XDG_DATA_HOME/godot/app_userdata/Project Name
