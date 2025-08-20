# Intro
Explication de la syntaxe du code et de la doc:

### Variable
objet_ayant_la_variable.nom_de_la_variable : type_de_la_variable >> explication
Ex: 
- projectile.damage >> on regarde la variable damage (int) de l'objet projectile.
- RunData.current_experience = 0 >> on met la valeur de la variable current_experience (int) de l'objet RunData à 0 (ie on reset l'exp du joueur (on ne reset pas le niveau)).

### Fonction
objet_appelant_la_fonction.nom_fonction(arg1 : type_arg1, arg2 : type_arg2, ...) -> type_renvoyé_par_la_fonction >> explication

Ex: 
- tower.shoot_bonus() >> on appelle la fonction shoot_bonus() de l'objet tower, qui n'a pas d'argument (et ne renvoie rien).
- var aura = spawn_burning_aura(enemy.position) >> on appelle la fonction spawn_burning_aura (fonction générale qui n'a pas besoin d'être apelée depuis un objet), qui prend une position en argument (qu'on donne comme étant la position de enemy). La fonction renvoie un objet BurningAura, que l'on stocke dans une variable appelée aura. 

# Variables et fonctions directes
## Misc
```gdscript
func get_component(object : Node, component : Resource) -> Node # check if node "object" has a child of class "component" 
```

## Spawning objects
```gdscript
# references to spawnable objects
const AURA_BURNING := preload("res://scenes/spaceship/towers/spawnable_objects/aura_burning.tscn")
const EXPLOSION_DAMAGE := preload("res://scenes/spaceship/towers/spawnable_objects/explosion_damage.tscn")
const EXPLOSION_ROOT := preload("res://scenes/spaceship/towers/spawnable_objects/explosion_root.tscn")
const TOTEM_SHOOT := preload("res://scenes/spaceship/towers/spawnable_objects/totem_shoot.tscn")

# how to spawn these objects
func spawn_object(object : Node3D, location : Vector3) -> Node3D # spawns an object at the desired location and returns the created object
func spawn_object_on_object(object : Node3D, parent_object : Node3D, offset := Vector3.ZERO) -> Node3D # spawns an object, attaches it to the desired parent and returns the created object
```

## References to dynamic objects
```gdscript
var tower : TowerBase # tower the card was added to
var projectile : ProjectileBase # projectile that trigger the card (can be null if card was not triggered by a projectile)
var enemy : BaseEnemy # enemy that triggered the card (can be null if card was not triggered by an enemy)
```

# Signals
Définissent le moment où se déclenche l'effet de la carte.
```gdscript
signal tower_card_added(card: CardData) # called when a card is added to the tower
signal tower_fired(projectile : ProjectileBase, enemy : BaseEnemy) # called when the tower shoots projectile at enemy
signal tower_switched_mode # called when tower switches mode (to mining or to firing)
signal tower_collected_xp(projectile : ProjectileBase, enemy : BaseEnemy) # called when the tower collects an exp orb
signal tower_upgraded(projectile : ProjectileBase, enemy : BaseEnemy) # called when the tower gains a level (new card slot)
signal enemy_hit(projectile : ProjectileBase, enemy : BaseEnemy) # called when a projectile shot by this tower hits an enemy
signal enemy_killed(projectile : ProjectileBase, enemy : BaseEnemy) # called when this tower kills an enemy
signal projectile_critical_hit(projectile : ProjectileBase, enemy : BaseEnemy) # called when a projectile shot by this tower triggers a critical hit on an enemy
signal tower_can_switch_mode # called when the tower can switch mode again (after stuck delay)
```


# Variables et fonctions d'autres objets
## RunData
```gdscript
# Randomness
RunData.probability_multiplier : float = 1.0 # augmente tous les calculs de probabilités (1.0 par défaut, si 2.0, alors une probabilité de 0.02 devient 0.04, si 0.5 alors une probabilité de 0.02 devient 0.01, si 0.0 alors les probas renvoient toujours faux)
RunData.better_luck : bool = false # si true, tous les calculs de probabilité renvoient la valeur maximum. Si false, les calculs se font normalement.
RunData.roll_probability(probability : float) -> bool = fonction de calcul de probabilité. Donner en paramètre la probabilité (entre 0.0 et 1.0) d'un événement, et la fonction renvoie true si l'événement est déclenché, false sinon. Renvoie toujours true si better_luck est true.

# Combo
RunData.current_combo : int = 0 # combo actuel du joueur
RunData.combo_increment : int = 1 # le nombre dont va être augmenté current_combo à chaque kill
RunData.combo_max_time : float = 2.0 # le temps max après un kill avant que le compteur ne retombe à 0
RunData.max_combo : int = 0 # combo le plus élevé au cours de la run actuelle

# Experience
RunData.current_experience : int # l'expérience actuelle du joueur. Repart à 0 à chaque fois que le joueur gagne un niveau
RunData.level_experience_threshold : int # expérience nécessaire pour passer au niveau suivant
RunData.current_level : int # niveau actuel du joueur
```

## Tower
### Variables
```gdscript
var position : Vector3 # position of the projectile (relative to its parent, or the world if no parent)
var rotation : Vector3 # rotation of the projectile (relative to its parent, or the world if no parent)
var scale : Vector3 # size multiplier of the projectile (relative to its parent, or the world if no parent)

var global_position : Vector3  # world position of the projectile 
var global_rotation : Vector3  # world rotation of the projectile
var global_scale : Vector3  # world size multiplier of the projectile

var projectile_res : PackedScene = PROJECTILE_RES # type of projectile (bullet, laser, bomb, etc)
var projectile_template : Projectile = Projectile.new() # stats of the projectile
var number_of_projectiles := 1 # number of projectile shot when tower fires
var fire_rate := 1.0 # number of shots per second
var max_number_of_cards := 5 # max number of cards (increased at each level up)
var switch_mode_duration := 1.5 # duration of the animation when switching mode
var switch_mode_delay := 5.0 # delay after animation before tower can switch modes again
var damage_to_xp := 90 # damage done to exp orbs per shot when mining
var orbs_fire_rate := 1.0 # shots per second when mining orbs
var fire_range := 10.0: # range of the tower
```

### Fonctions
```gdscript
func switch_mode() -> void # if able, toggle the tower mode (to mining if firing, to firing if mining)
func switch_to_mining() -> void # force switch to mining (if in firing mode)
func switch_to_firing() -> void # force switch to firing (if in mining mode)
func get_focused_enemies() -> Array[BaseEnemy] # returns all shootable enemies
func get_spaceship_closest_enemy() -> BaseEnemy # get closest enemy from the spaceship
func shoot(enemy : BaseEnemy, is_bonus := false) -> void # shoot specified enemy. Doesn't trigger if tower is reloading or in mining mode.
func try_shoot_enemy() -> void # calls shoot() on the first valid enemy.
func shoot_bonus(enemy : BaseEnemy = null) -> void # shoot specified enemy or choose and shoot if no enemy is specified. Always triggers.
func shoot_bonus_with_delay(delay : float) -> void # calls shoot_bonus() after the specified delay.
```

## Projectile
# Projectile object
```gdscript
var position : Vector3 # position of the projectile (relative to its parent, or the world if no parent)
var rotation : Vector3 # rotation of the projectile (relative to its parent, or the world if no parent)
var scale : Vector3 # size multiplier of the projectile (relative to its parent, or the world if no parent)

var global_position : Vector3  # world position of the projectile 
var global_rotation : Vector3  # world rotation of the projectile
var global_scale : Vector3  # world size multiplier of the projectile
```

### Projectile subdata
```gdscript
var damage_expression : Callable = default_damage_expression # expression used to compute the damage done by the projectile. By default, only returns "damage".
var speed : float = 1.0 # speed multiplier of the projectile
var damage : int = 50 # base damage of the projectile
var size := 1.0 # size multiplier of the projectile
var pierce := 0 # number of times the projectile can pierce an enemy
var bounce := 0 # number of times the projectile can bounce on an enemy
var damage_type := DamageableObject.DamagingTypes.Neutral # type of the projectile
var critical_hit_chance := 0.01 # chance of a critical hit
var critical_hit_intensity := 10.0 # critical hit damage multiplier
```

## Enemy
```gdscript
var position : Vector3 # position of the projectile (relative to its parent, or the world if no parent)
var rotation : Vector3 # rotation of the projectile (relative to its parent, or the world if no parent)
var scale : Vector3 # size multiplier of the projectile (relative to its parent, or the world if no parent)

var global_position : Vector3  # world position of the projectile 
var global_rotation : Vector3  # world rotation of the projectile
var global_scale : Vector3  # world size multiplier of the projectile
```


## Status effects
Certaines fonctions sont communes à tous les effets. Des effets particuliers ont ensuite des variables et fonctions uniques.
Pour les effets qui ont une variable total_time, une fois infligés, ces effets ont un timer (temps actuel du timer = current_time). Quand ce timer arrive à 0, l'effet disparaît.

- Status.new() -> Status >> crée et renvoie un object Status. Peut être assigné à une variable (ex: var burning = StatusBurning.new())
- inflict_status(enemy : BaseEnemy) >> inflige l'état à un ennemi (ex: StatusRooted.new().inflict_status(enemy)). Si on inflige un statut à un ennmi qui a déjà ce statut, on "réactive" le statut en prenant le meilleur de chaque variable.
Ex: si un ennemi a le statut "Burning" avec tick_time = 0.25, tick_damage = 10 et current_time = 3.4 sec, et qu'on lui inflige un staut Burning(tick_time = 0.15, tick_damage = 0.5, total_time = 6.0), alors l'ennemi aura le statut Burning(tick_time = 0.15, tick_damage = 0.5, current_time = 6.0).

### StatusBurning
Inflige à l'ennemi tick_damage dégâts de Fire tous les tick_time pendant total_time.
var burning = StatusBurning.new()
- tick_time : float >> ex: burning.tick_time = 0.25
- tick_damage : int >>  ex: burning.tick_damage = 5
- total_time : float >>  ex: burning.total_time = 5.0

### StatusRooted
Empêche l'ennemi de bouger pendant total_time.
- total_time : float

### StatusLinked
Se propage à tous les ennemis à une distance inférieure à radius de l'ennemi affecté. Quand un des ennemis affectés meurent, ils meurent tous.
- radius : float

## Aura
Certaines fonctions sont communes à toutes les auras. Des auras particulières ont ensuite des variables et fonctions uniques.
- position : Vector3
- radius : float
- total_time : float

### BurningAura
- status : StatusBurning >> status infligé (peut être remplacé par un status custom)
Inflige le status Burning aux ennemis qui rentrent dans cette aura.

### EnergyShockAura
Inflige des dégâts réguliers de type Energy aux ennemis à l'intérieur.
- tick_time : float
- tick_damage : int
