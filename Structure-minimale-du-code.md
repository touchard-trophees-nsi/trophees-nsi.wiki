## Découverte de la console
Cliquez sur le troisième bouton de la barre du haut pour ouvrir la **console**. C'est ici que l'on va écrire le code destiné à notre appareil. Mais avant toute chose, vérifiez d'avoir au moins un _circuit imprimé_ auquel est attaché un _CPU_. Sans CPU, le code ne risque pas de s'exécuter !
La fenêtre se présente comme une simple fenêtre de traitement de texte. Vous pouvez y écrire du code qui sera mis en surbrillance comme dans un vrai [IDE](https://fr.wikipedia.org/wiki/Environnement_de_d%C3%A9veloppement).
En haut à droite de la fenêtre, à gauche de la croix, il y a un bouton représenté par une flèche qui permet de **lancer l'appareil**. Appuyez une seconde fois pour **stopper l'appareil**.

## Structuration du code
On a parlé à plusieurs reprise d'un _pseudo-langage_ proche de Python. Il s'agit en fait d'une manière d'approcher la logique du CPU avec des mots clés intuitifs. Ainsi, tout code destiné au CPU doit **IMPÉRATIVEMENT** comporter trois mots clés définissant la structure du code:
* `>>start` est le premier mot clé à écrire et permet de renseigner le code python qui sera exécuté au moment où l'appareil sera lancé. Il est conseillé de déclarer les variables et les constantes qui seront utilisées plus tard ici.
* `>>update` est le deuxième mot clé à spécifier et permet de renseigner le code python qui sera exécuté à chaque _frame_ du CPU, en sachant qu'un CPU tourne à 60 _frames par seconde_.
* `>>end` est le dernier mot clé à inclure et permet de renseigner le code python qui sera exécuté juste avant que l'appareil soit éteint.

La structure minimale d'un code destiné au CPU est donc de la forme : 
```py
>>start
    print("Code exécuté au lancement de l'appareil")
>>update
    print("Code exécuté à chaque frame")
>>end
    print("Code exécuté avant que l'appareil soit éteint")
```

## Pour aller plus loin
Maintenant que vous savez structurer votre code, nous allons pouvoir découvrir plus en détail le pseudo-langage. La suite de la documentation se trouve ici :
[[Spécificités du pseudo-langage]](https://github.com/touchard-trophees-nsi/trophees-nsi/wiki/Sp%C3%A9cificit%C3%A9s-du-pseudo-langage).