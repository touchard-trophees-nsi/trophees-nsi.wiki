## Débuggage
Lorsqu'il s'agit de corriger des bugs, on a tous l'habitude d'abuser de la fonction ``print`` pour comprendre le déroulement d'un programme. Cependant, elle n'a pas la même utilité dans Micro Gadgets ; elle sert surtout d'affichage destiné à l'utilisateur car elle permet de faire apparaître qu'une seule ligne de texte en bas à gauche de l'écran qui disparait rapidement. C'est pratique pour afficher des petits messages d'instruction ou autre.

## Fonctions spécifiques à Micro Gadgets
Il existe certaines fonctions intégrées qui n'existent dans Python mais qui sont nécessaires pour la création d'appareils :
* ``dprint(text: str) -> None`` _non implémentée_
* ``dclear() -> None`` _non implémentée_
* ``get_component_from_ID(ID: str) -> (référence à un composant)`` Elle permet de référencer un composant dans le code (voir la section **Exemple**).

## Méthodes spécifiques à certains composants
* ``PressButton.is_pressed() -> bool`` Elle permet de déterminer si le composant de type **PressButton** est appuyé ou pas.
* ``DirectionalButton.get_pressed() -> str`` Elle permet de déterminer la direction qui est appuyée pour le composant de type **DirectionalButton** (peut renvoyer 'None','Right','Down','Left','Up')

## Attributs spécifiques à certains composants
Pour le moment, le seul composant possédant un attribut spécifique est le composant **Screen** (écran). ``Screen.draw_surface`` désigne la surface sur laquelle on peut dessiner (de type ``pygame.Surface``).

## Exemple
Sans modifier les propriétés des composants, créez un nouvel appareil comme celui-ci : <br>
![Maquette](https://github.com/touchard-trophees-nsi/trophees-nsi/blob/main/doc/images/wik_exemple1.png?raw=true)

Ensuite, dans la console, copiez-collez le code suivant avec Ctrl+V (attention, il se peut que le logiciel gèle pendant quelques instants, il nous faut encore optimiser cette fonctionnalité) :
```py
>>start
    screen = get_component_from_ID('Screen') # on passe en paramètre l'ID interne (voir dans les propriétés du composants)
    pressButton = get_component_from_ID('PressButton') # on passe en paramètre l'ID interne (voir dans les propriétés du composants)
    directionalButton = get_component_from_ID('DirectionalButton') # on passe en paramètre l'ID interne (voir dans les propriétés du composants)

>>update
    if pressButton.is_pressed(): # si on appuie sur le bouton, l'écran devient bleu
        screen.draw_surface.fill((0,0,255))
    else:                        # sinon il est rouge
        screen.draw_surface.fill((255,0,0))
    
    direction = directionalButton.get_pressed()
    if direction == 'Up':
        print('Bouton du haut appuyé!')

>>end
    print('Fin du programme')
```

## Pour finir
Vous possédez désormais les compétences suffisantes pour créer tout et n'importe quoi avec Micro Gadgets. Vous pouvez aussi prendre exemple sur l'appareil intégré au logiciel (_Charger un appareil > Snake_). Il ne vous reste plus qu'à apprendre à partager vos appareils avec d'autres personnes : [[Import/Export d'appareils]](https://github.com/touchard-trophees-nsi/trophees-nsi/wiki/Import-et-Export-d'appareils).