# Bravo 👏, vous maitrisez les notions élémentaires du module !

## Maintenant, passons au plus compliqué.

Pyfrench peut aussi faire des maths et de la logique

### Exemple
```python
from pyfrench import *

pi = round(maths.pi, 10)

while Vrai:

    pi_demandé = demander('Entrez les 10 premières décimales de pi')

    if logique.différentDe(float(pi_demandé), pi):
        retour.attention('Dommage !\nPi est égale à {}'.format(pi))

    else:
        retour.succes('GG, vous connaissez les 10 premières décimales de pi !')
        break
```

Ceci était un exemple pour savoir les décimales de pi.
Voici un exemple de *porte logique*

```python
from pyfrench import *

true = 1
false = 0

def porte_logique():
    logique.AND(true, false) #  False / https://www.wikiwand.com/fr/Fonction_ET
    logique.OR(true, false) #   True / https://www.wikiwand.com/fr/Fonction_OU
    logique.XOR(true, false) #  True / https://www.wikiwand.com/fr/Fonction_OU_exclusif
    logique.NOT(true) #         0 (=False) / https://www.wikiwand.com/fr/Fonction_NON
    logique.NAND(true, false) # 1 (=True) / https://www.wikiwand.com/fr/Fonction_NON-ET
    logique.NOR(true, false) #  0 (=False)/ https://www.wikiwand.com/fr/Fonction_NON-OU 
    logique.XNOR(true, false) # 0 (=False) / https://www.wikiwand.com/fr/Table_de_v%C3%A9rit%C3%A9

def syntaxe():
    logique.différentDe(1, 0) # True
    logique.plusGrand(1, 0) # True
    logique.plusPetit(1, 0) # False
    logique.égale(1, 0) # False
    logique.égalePlusGrand(1, 0) # False
    logique.égalePlusPetit(1, 0) # False
```
***

### Quésaco les portes logique ?

*Il existe deux grands types de fonctions logiques :*

les fonctions logiques dites « _combinatoires_ », bases du calcul booléen, elles résultent de l'analyse combinatoire des variations des grandeurs d'entrées uniquement.

les fonctions logiques dites « _séquentielles_ » ou bascules, qui résultent de l'association de plusieurs fonctions logiques « combinatoires » dont les résultats ne dépendent pas seulement des données en train d'être traitées, mais aussi des données traitées précédemment.

Les fonctions logiques combinatoires directement issues des mathématiques (algèbre de Boole) sont les outils de base de l'électronique numérique. Elles sont mises en œuvre en électronique sous forme de portes logiques. Ainsi les circuits électroniques calculent des fonctions logiques de l'algèbre de Boole. Ces portes électroniques sont construites à partir de plusieurs transistors connectés de manière adéquate.

Dans d'autres applications, on peut trouver des portes logiques à base de relais, de fluides ou d'éléments optiques ou mécaniques. Selon la modélisation utilisée, on prendra en compte les temps de retard ou pas dans les calculs.

Source : [Wikipedia Fonction logique](https://fr.wikipedia.org/wiki/Fonction_logique#:~:text=Il%20existe%20deux%20grands%20types,pas%20dans%20les%20calculs.)

### Que peut-on faire ?

Avec des portes logiques, vous pouvez littéralement simuler un ordinateur dans un programme (peut-être le mien ?) ou même créer une IA (intelligence artificielle) ou alors, carrément faire un ordinateur.
***

## C'était court, mais j'ai voulu simplifier au max.

Portez-vous bien 👍