Layers disponibles dans une tilemap par ordre d'affichage : 
- Layer de type tile : front, game, blocs, back, backUnderground
- Layer de type object : deathCollision, gameCollision, playerCollision, stairCollision

# Layer Game

## enemy

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| enemy    | oui | Definie le tile comme un enemy | false |
| sprite   | non | définie le sprite ou atlas à utiliser (frog, snail, bee, bat, spider, mouse, fly, snowman) | spider |
| atlas    | non | Utilisation d'un atlas (spritesheet avec json associé : pingun, zombiemale, zombiefemale) | false |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetX  | non | offset x en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| offsetY  | non | offset y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| miror    | non | definie si une symetrie vertical est nécessaire | false |


## bloc

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| bloc     | oui | Definie le tile comme un bloc | false |
| x        | non | vitesse horizontal en pixel par seconde | 0 |
| y        | non | vitesse vertical en pixel par seconde | O |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| alpha    | non | défini le niveau de transparence en pourcentage (ex: 1 pas transparent, 0.5 à moitier transparent) | 1 |
| fallingTime | non | Temps en milliseconde avant que le bloc tombe |  |
| pushable | non | Definie si l'utilisateur peux pousser le bloc qui est alors soumis à la gravité | false |
| destructable | non | Définie si le bloc disparait quand on lui tire dessus | false |
| lock     | non | couleur de la clé qui déverouille le bloc (red/green/blue/yellow) | |

## bonus
|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| points | non | Nombre de points que rapporte le bonus | 0 |
| life | non | Indique si il s'agit d'une vie | false |

## clé
|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| key| oui | couleur de la clé (en interne qui est associé à un bloc de type lock) |  |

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

## start
|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| start | oui | Definie l'emplacement où le joueur commance le niveau | false |

# Layer bloc

## pièges / cannons

|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| bulletSpeed | oui | Définie la vitesse du projectile en pixel par secondes | |
| fireRate | oui | Définie l'intervalle de temps entre deux tir en milliseconde | |
| fireAngle | non | angle de tir (right, left, up, down) | right |
| angularVelocity | non | applique une rotation sur le projectile en degree par seconde (ex: 720) | 0 |
| sprite   | non | définie le sprite ou atlas à utiliser (bullet-fire, bullet-water, bullet-laser, bullet-knife) | bullet-fire |
| gravity  | non | Rend les projectile sensible à la gravité en pixel/secondes (ex: 250) | O |
