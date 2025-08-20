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

# Variables, fonctions, signaux
## Général
- spawn_burning_aura(position : Vector3) -> BurningAura >> crée une aura à la position donnée.
- spawn_shock_aura(position : Vector3) -> EnergyShockAura >> crée une aura à la position donnée.

## RunData
- RunData.probability_multiplier : float >> augmente tous les calculs de probabilités (1.0 par défaut, si 2.0, alors une probabilité de 0.02 devient 0.04, si 0.5 alors une probabilité de 0.02 devient 0.01, si 0.0 alors les probas renvoient toujours faux)
- RunData.better_luck : bool >> si true, tous les calculs de probabilité renvoient la valeur maximum. Si false, les calculs se font normalement.
- RunData.roll_probability(probability : float) >> bool = fonction de calcul de probabilité. Donner en paramètre la probabilité (entre 0.0 et 1.0) d'un événement, et la fonction renvoie true si l'événement est déclenché, false sinon. Renvoie toujours true si better_luck est true.

- RunData.current_combo : int = 0 >> combo actuel du joueur
- RunData.combo_increment : int = 1 >> le nombre dont va être augmenté current_combo à chaque kill
- RunData.combo_max_time : float = 2.0 >> le temps max après un kill avant que le compteur ne retombe à 0
- RunData.max_combo : int = 0 >> combo le plus élevé au cours de la run actuelle

- RunData.current_experience : int >> l'expérience actuelle du joueur. Repart à 0 à chaque fois que le joueur gagne un niveau
- RunData.level_experience_threshold : int >> expérience nécessaire pour passer au niveau suivant
- RunData.current_level : int >> niveau actuel du joueur
////- killed_enemies : Dictionary[String, int] >> 


```gdscript
```

```gdscript
# hello world
```

## Tower
### Variables
```gdscript
- tower.fire_rate : float >> vitesse de tir d'une tour. Une tour tire 1.0/fire_rate projectiles par seconde
- tower.number_of_projectiles : int >> nombre de projectiles lancés à chaque fois que la tour tire
- tower.projectile_template : Projectile >> détails du projectile tirés (cf Projectile)
```

### Signaux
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

### Fonctions
```gdscript
- tower.shoot_bonus() -> void >> tire à nouveau (n'impacte pas le temps avant le prochain tir), scale avec number_of_projectiles
```

## Projectile
- projectile.type
- projectile.damage : int >> quantité de dégâts infligés
- projectile.speed : float >> vitesse du projectile (1.0 par défaut)
- projectile.size : float >> taille du projectile (1.0 par défaut)
- projectile.pierce : bool >> si le projectile s'arrête au premier obstacle/ennemi (pierce = false) ou ne s'arrête jamais (pierce = true)
- projectile.critical_hit_chance : float >> probabilité que le projectile cause un coup critique (entre 0.0 et 1.0)
- projectile.critical_hit_intensity : float >> multiplicateur de coup critique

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

# Signals
### Tower
Signaux liés à la tour à laquelle on ajoute la carte
- tower_fired >> appelé quand la tour tir un projectile
- tower_switched_mode >> appelé quand la tour change de mode

### Projectile
Signaux liés aux projectiles tirés par la tour
- projectile_hit >> appelé quand le projectile touche un ennemi ou un obstacle
- projectile_destroyed >> appelé au moment où le projectile disparaît (ayant touché un ennemi, un obstacle, ou arrivant à la fin de sa distance/temps limite)

### Enemy
Signaux liés aux ennemis touchés par un projectile de la tour
- enemy_hit
- enemy_killed
- enemy_attacked
