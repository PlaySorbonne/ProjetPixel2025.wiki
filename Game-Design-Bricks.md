# Variables and Methods

## RunData
### Probabilités
- RunData.probability_multiplier : float = augmente tous les calculs de probabilités (1.0 par défaut, si 2.0, alors une probabilité de 0.02 devient 0.04, si 0.5 alors une probabilité de 0.02 devient 0.01, si 0.0 alors les probas renvoient toujours faux)
- RunData.better_luck : bool = si true, tous les calculs de probabilité renvoient la valeur maximum.
- RunData.roll_probability(probability : float) -> bool = fonction de calcul de probabilité. Donner en paamètre la probabilité (entre 0.0 et 1.0) d'un événement, et la fonction renvoie true si l'événement est déclenché, false sinon.

### Combo
- RunData.current_combo : int = combo actuel du joueur
- RunData.max_combo : int = combo le plus élevé au cours de la run actuelle

### Expérience
- RunData.current_experience : int = l'expérience actuelle du joueur. Repart à 0 à chaque fois que le joueur gagne un niveau.
- RunData.level_experience_threshold : int = expérience nécessaire pour passer au niveau suivant.
- RunData.current_level : int = niveau actuel du joueur.
////- killed_enemies : Dictionary[String, int] -> 

### Methods

## Tower
### Variables

### Methods

## Projectile
### Variables

### Methods
- set_element(element)
- split(nb_split, shape, destroy_projectile := true)
- spawn(

## Enemy
### Variables

### Methods