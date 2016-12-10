Layers (calques) disponibles dans une tilemap par ordre d'affichage : 
- Layer de type tile : front, game, blocs, back, backUnderground
- Layer de type object : deathCollision, gameCollision, playerCollision, stairCollision

# Layer Game

## Ennemies

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| enemy    | oui | Définie le tile comme un ennemie | false |
| sprite   | non | Définie le sprite ou atlas à utiliser (frog, snail, bee, bat, spider, mouse, fly, snowman) | spider |
| atlas    | non | Utilisation d'un atlas (spritesheet avec json associé : pingun, zombiemale, zombiefemale) | false |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetX  | non | offset x en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetY  | non | offset y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| miror    | non | Définie si une symétrie vertical est nécessaire | false |
| invincible    | non | Ennemie ne pouvant pas être tué | false |
| gravity | non | Indique si la gravité est appliquée sur l'ennemie | false |


## Bloc

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| bloc     | oui | Définie le tile comme un bloc | false |
| x        | non | vitesse horizontal en pixel par seconde | 0 |
| y        | non | vitesse vertical en pixel par seconde | O |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| alpha    | non | défini le niveau de transparence en pourcentage (ex: 1 pas transparent, 0.5 à moitier transparent) | 1 |
| fallingTime | non | Temps en milliseconde avant que le bloc tombe |  |
| pushable | non | Definie si l'utilisateur peux pousser le bloc qui est alors soumis à la gravité | false |
| destructable | non | Définie si le bloc disparaît quand on lui tire dessus | false |
| lock     | non | couleur de la clé qui déverrouille le bloc (red/green/blue/yellow) | |
| switchname | non | identifiant du levier ayant une action sur ce bloc | |

## Bonus

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| points | oui | Nombre de points que rapporte le bonus | 0 |

## Vie

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| life | oui | Indique si il s'agit d'une vie | false |

## Clé

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| key| oui | couleur de la clé (en interne) qui est associé à un bloc de type lock (ex: red, green, blue, yellow) |  |

## PNJ

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| pnj      | oui | Définie le tile comme un PNJ| false |
| sprite   | non | Définie le sprite ou atlas à utiliser | ninjagirl |
| atlas    | non | Utilisation d'un atlas (spritesheet avec json associé) | false |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| offset   | non | Offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetX  | non | Offset x en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetY  | non | Offset y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| miror    | non | Définie si une symétrie vertical est nécessaire | false |
| text     | non | Définie si une symétrie vertical est nécessaire | false |
| textOffsetX | non | Offset x en pixel ou positionner le texte par rapport à l'emplacement du sprite| 32 |
| textOffsetY | non | Offset y en pixel ou positionner le texte par rapport à l'emplacement du sprite | -64 |
| textTime | non | Temps en millisecondes pendant lequel le texte apparaît | 4000 |

## Position de départ

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| start | oui | Définie l'emplacement où le joueur commence le niveau | false |

# Layer bloc

## Pièges / cannons

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| bulletSpeed | oui | Définie la vitesse du projectile en pixel par secondes | |
| fireRate | oui | Définie l'intervalle de temps entre deux tir en milliseconde | |
| fireAngle | non | angle de tir (right, left, up, down) | right |
| holdfire | non | indique si l'arme ne doit pas tirer par défaut | false |
| angularVelocity | non | applique une rotation sur le projectile en degree par seconde (ex: 720) | 0 |
| sprite   | non | définie le sprite ou atlas à utiliser (bullet-fire, bullet-water, bullet-laser, bullet-knife) | bullet-fire |
| gravity  | non | Rend les projectile sensible à la gravité en pixel/secondes (ex: 250) | O |
| switchname | non | identifiant du levier ayant une action sur ce bloc | |

# Layer back

## Fin de niveau

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| end | oui | Quand le joueur est sur ce tile, l'appuie sur la touche action (flèche du haut) déclenche la fin le niveau (victory) | false |

## Téléporteur

Quand le joueur est sur ce tile, l'appuie sur la touche action (flèche du haut) déclenche la téléportation du joueur à un autre endroit de la map.

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| teleportX | oui | Coordonnée X de destination en nombre de tile (0 tout à gauche) | 0 |
| teleportY | oui | Coordonnée Y de destination en nombre de tile (0 tout en haut) | 0 |

## Leviers

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| switchname | oui | Identifiant du levier qui devra être utilisé sur les blocs qui interagissent avec celui-ci | |
| switchaction | oui| action a réaliser sur ce bloc lors de l'activation du levier (destroy, fire) | |
| tileOn | oui | Identifiant du tile représentant le levier activé |  |
| tileOff | oui | Identifiant du tile représentant le levier désactivé | |
| switchtimer | non | Temps en millisecondes avant que le levier ne se désactive tout seul | |
| switchonlyonce | non | Indique que le levier est à usage unique | false |
