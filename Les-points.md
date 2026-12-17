## Typologie de points
La barre de vie privée est composée d'un ensemble de points de vie. Chaque points de vie a un nom spécifique.

![La barre de vie](https://github.com/EPN-Argentan/OK-Data/blob/main/src/example_barre_de_vie.png)

Vous trouverez dans l'ordre :
1. point_interet
2. point_sante
3. point_conviction
4. point_localisation
5. point_sociaux
6. point_administrative

Ce nommage vous sera particuliérement utile si vous souhaitez ajoutez ou retirer des points.

## Ajouter ou enlever des points SANS une condition
Pour ajouter des points de vie sans condition, il suffit d'écrire :
```python
  # $ points['le_nom_des_points'][0] += 5 DEPRECIATE
  call addPoints(5,'point_administrative')
```
Pour retirer des points de vie sans condition, il suffit d'écrire :
```python
    # $ points['le_nom_des_points'][0] -= 5 DEPRECIATE
    call addPoints(-5,'point_administrative')
```

## Ajouter ou enlever des points AVEC une condition
Pour ajouter ou retirer des points de vie selon une condition, une fonction existe :
```python
call addPoints(value,key,condition, conditionValue, "losemessage", "winmessage",labelNext, "loseAudioMessage", "winAudioMessage")

# value = number to increment
# key = wich lifebar element has to be increment
# condition = condition to check
# conditionValue = waiting condition value to determine if it's a win or not
# losemessage = message to display if player lose points
# winmessage = message to display if player earn points
# labelNext = jump to the specify label if needed
# loseAudioMessage = audio filename (without extension) to play when player lose points
# winAudioMessage = audio filename (without extension) to play when player earn points
```
Exemple d'usage de la fonction :
```python
call addPoints(5,'point_sante',BluetoothState,True,"Vous n'avez pas désactivé le bluetooth", "Vous avez bien pensé à désactiver le bluetooth",tuto, "audioDesactivezLeBluetooth", "audioVousAvezPensezALeDesactiver")
# Si l'état du Bluetooth est activé alors ajoute 5 points, affiche "Vous avez bien pensé à désactiver le bluetooth" et lance le fichier audio "audioDesactivezLeBluetooth" et sinon, retire 5 points, affiche "Vous n'avez pas désactivé le bluetooth" puis jump au label tuto et lance le fichier audio "audioVousAvezPensezALeDesactiver"
```
## Splitter un message à afficher après un gain ou une perte de points
Si votre message, gagnant ou perdant, est trop long, il risque de ne pas être totalement lisible. Pour éviter cela, il suffit d'ajouter dans les textes, à chaque fin d'un message : *"µ"*