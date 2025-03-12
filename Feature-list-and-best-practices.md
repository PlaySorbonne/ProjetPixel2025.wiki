# Tower defense gameplay
## Player Controls
### Mouse
- Mouse3dInteraction: must always be unique and present in level. Can return when a player clicks on a 3D object in the world.
- PlayerCamera: [...]

## Player gameplay objects:
### Spaceship elements:
- Spaceship: main spaceship object. Targeted by enemies. If destroyed, the player loses.
- Shield: element of spaceship. Acts as additional healthbar for the ship.
### Others:
- TowerBase: default tower class. Automatically shoots enemies when in range. Powers down when ship is destroyed.

## Waves & Enemies
- WaveManager: must always be unique and present in level. Trigger each wave of enemies, applies difficulty curve changes, is notified when all enemies of a wave are defeated.
- EnemySpawner: spawn point of enemies. Enemies spawn in a square (size can be defined).

## Transversal components
- DamageableObject: used as component, commonly stored in the "damageable" variable of an actor. Handles the health of an actor, and all damage calculations done when this actor is attacked.


# Strategic Layer
nothing here yet