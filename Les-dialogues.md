## Paroles
Pour afficher une parole il suffit de créer un personnage émetteur (si celui-ci n'existe pas déjà) dans le fichier *script.rpy* :
```python
define raccourcisDuNom = Character('nomDuPersonnage', color="#codeColorTextBackground")
```
Puis pour le faire parler, il suffira d'écrire à l'endroit souhaité :
```python
raccourcisDuNom "Le texte à faire dire à votre personnage"
```

## Le téléphone
### Afficher un message dans le téléphone
Pour afficher un message depuis l'interface texto du téléphone, il suffit de créer un personnage émetteur (si celui-ci n'existe pas déjà) dans le fichier *script.rpy* :
```python
define nomDuPersonnage_nvl = Character("nomDuPersonnage", kind=nvl, callback=Phone_ReceiveSound)
```
Puis pour le faire parler, il suffira d'écrire à l'endroit souhaité :
```python
nomDuPersonnage_nvl "Le texte à faire dire à votre personnage"
```

### Bloquer les autres boutons
Si vous souhaité désactiver les autres boutons tant que un personnage parle au téléphone pour éviter de cliquer sur ces derniers à travers le téléphone il faudra ajouter aux boutons ce code :
```python
imagebutton:
...
sensitive not mediateurDisplayMessage
```

### Retirer les messages précédents
Pour éviter que les anciens messages du téléphone soient visibles au moment de la réception d'un nouveau message, il faut ajouter en amont :
```python
nvl clear
```