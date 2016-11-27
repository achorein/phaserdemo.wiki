# Layer Game

## enemy
|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| enemy    | oui | Definie le tile comme un enemy | false |
| sprite   | non | définie le sprite ou atlas à utiliser | spider |
| atlas    | non | Utilisation d'un atlas (spritesheet avec json associé) | false |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| miror    | non | definie si une symetrie vertical est nécessaire | false |
| fallingTime | non | Temps en milliseconde avant que le bloc tombe |  |
| pushable | non | Definie si l'utilisateur peux pousser le bloc qui est alors soumis à la gravité | false |
| destructable | non | Définie si le bloc disparait quand on lui tire dessus | false |
| lock     | non | couleur de la clé qui déverouille le bloc (red/green/blue/yellow) | |

## bloc
|  propriété | obligatoire | description  | default  |
|----------|-----|--------------------------------|-------|
| bloc     | oui | Definie le tile comme un bloc | false |
| x        | non | vitesse horizontal en pixel par seconde | 0 |
| y        | non | vitesse vertical en pixel par seconde | O |
| scale    | non | Pourcentage de la taille d'origine | 1 (100%) |
| velocity | non | Vitesse de l'ennemi | -75 |
| offset   | non | offset x et y en pixel ou positionner le sprite par rapport à l'emplacement du tile | 16 |
| miror    | non | definie si une symetrie vertical est nécessaire | false |