## Structure d'un scénario
| Nom de l'élément  | Description |
| ------------- | ------------- |
| label  | Élément principal d'un scénario. C'est une sorte d'encapsuleur dans lequel vous pourrez mettre des images, des éléments d'interfaces, des dialogues. Chaque Scénario s'ouver avec un label : "label forest :"  |
| screen  | Élément flottant à afficher et positionner où l'on souhaite dans l'image. La barre de vie privée est, par exemple, un screen appelé à chaque fois que celle-ci doit être affichée. Les screens sont rangés dans le fichier "my_screens.rpy"  |

## En attente d'un clic dans le scénario
Dans certains moment du jeu, on souhaite que le joueur clique sur un élément pour avancer. Le problème dans renpy, est que la narration est linéaire et que en l'absence d'éléments, le jeu va s'arrêter tout seul. Pour éviter cela, il suffit d'ajouter, au moment de l'attente, cet élément :
```python
    while True:
        empty ""
```

## Les mots clés
Les mots clés sont des infos qui peuvent être révélées en cliquant sur un mot spécifique.
Pour ajouter un mot cliquable il suffit de baliser avec la balise {a=information:Texte} comme ici :
```python
  Mon texte avec un mot clé à valoriser.
  ↓↓↓
  Mon texte avec un {a=information:Ici le texte à afficher en cliquant sur le mot clé}mot clé{/a} à valoriser.
```

## Liens externes (URL)
Pour ajouter un lien vers une  ressource extérieure (URL) il faut appeler le screen sourcesDisplay:
```python
  #title = le titre de votre article
  #url = le lien vers le site
  #categorie = quel type de données privées vont être affectées
  screen sourcesDisplay(title,url,categorie)
  #Exemple ↓
    show screen sourcesDisplay("ce texte","https://google.fr","point_sociaux")
```
Pensez à cacher le screen une fois que le lien ne doit plus être visible. Si le joueur a cliqué sur le lien, l'encadré disparaitra automatiquement

```python
  hide screen sourcesDisplay()
```