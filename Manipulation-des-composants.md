## Ajout de nouveaux composants
Une fois dans l'atelier, cliquez sur le deuxième bouton de la barre du haut en partant de la gauche afin d'ouvrir la fenêtre d'**ajout des composants**. Vous avez ensuite le choix d'ajouter différents composants plus ou moins optionnels à l'atelier.

Cliquez par exemple sur le premier composant "PCB" (qui signifie _Printed Circuit Board_, ou _circuit imprimé_ en français). Il apparaît en haut à gauche de l'atelier, et vous pouvez le déplacer en le glissant avec la souris. Placez-le au centre de l'atelier. Maintenant, supposons qu'il est trop petit et que vous voulez l'agrandir. Il suffit de faire un clique droit ; là, plusieurs options assez explicites apparaissent (**Supprimer** et **Tourner** parlent d'elles-mêmes). Celle qui nous intéresse est la troisième option, le bouton **Propriétés**. Ignons pour le moment les champs **ID interne** et **couleur d'affichage**. Nous pouvons renseigner une nouvelle dimension pour notre circuit imprimé, et cliquer sur **Sauvegarder**.

## Composants indispensables
Certains composants sont nécessaire à tous les appareils. Il y a en premier le **circuit imprimé** sur lequel on va attacher les autres composants par un simple glisser-déposer. Et il y a ensuite le **CPU**, qui une fois attaché au circuit imprimé nous permet d'exécuter le code renseigné dans la **console** et de le stocker. Ils sont à mettre en priorité avant de commencer toute autre manipulation.

## Propriétés des composants
En fonction du type de composant, la fenêtre de propriétés de ce dernier (ouverte avec _clique droit > propiétés_) peut varier. En tout, pourrez rencontrer quatre champs différents :
* **ID interne :** Il permet de renseigner le "nom" que l'on va donner au composant pour pouvoir y faire référence dans le code.
* **Dimensions :** Il permet de renseigner les dimensions que va prendre le composant (exclusif au **circuit imprimé** et à l'**écran**)
* **Couleur d'affichage :** Il permet de renseigner la couleur que va prendre l'appareil une fois lancé (exclusif au **circuit imprimé**)
* **ID puce vidéo :** Il permet de renseigner l'_ID interne_ de la puce vidéo à laquelle l'écran est lié. En effet, vous ne pourrez pas faire fonctionner un écran si ce dernier n'est pas lié à une puce vidéo (exclusif à l'**écran**).

## Pour aller plus loin
Maintenant que vous savez manipuler les composants, nous allons pouvoir nous intéresser au code. La suite de la documentation se trouve ici :
[[Structure minimale du code]](https://github.com/touchard-trophees-nsi/trophees-nsi/wiki/Structure-minimale-du-code).