# Bienvenue sur la page de documentation !

Vous trouverez ici les réponses à toutes vos questions !
Sinon, rejoignez le [Discord](https://discord.gg/GM2wSefRUT) (_C'est le réseau où je suis le plus actif_).

## Installation

Pour l'installer, vous devez exécuter cette commande dans un terminal :

*  `pip install pyfrench`

ou

* `py -3 -m pip install -U pyfrench`

## Bases et Fondation

Pyfrench est un module qui traduit Python mais le rend aussi plus facile !

### Exemple simple
```python
from pyfrench import *

afficher('Salut, comment ça va ?')
```

Ici, le code ne fera qu'écrire au terminal "_Salut, comment ça va ?_"

Nous pouvons **demander**, ce sera beaucoup mieux.

```python
from pyfrench import *

demander('Salut, comment ça va ?')
```
**Terminal** :
```
Salut comment ça va ?
Vous: 
```
***

Mettre de la **couleur** ? Facile !

```python
from pyfrench import *

demander(couleur.VERT + 'Salut, comment ça va ?' + couleur.FIN)
```

Changer le "Vous: " ? Tranquille...

```python
from pyfrench import *

demander(couleur.VERT + 'Salut, comment ça va ?' + couleur.FIN, 'Répondez ici -> ')
```

**Terminal** : 
```
Salut, comment ça va ?
Répondez ici -> :
```
***

Rejetons notre exemple.
Pyfrench peut également créer et reconstruire des liens.

```python
from pyfrench import Vrai, afficher, demander, google

while Vrai:
    recherche = demander('Entrez un terme de recherche', 'Google')
    afficher(google(recherche))
```

Et aussi refaire les liens YouTube :
```python
from pyfrench import Vrai, afficher, demander, youtube

while Vrai:
    recherche = demander('Entrez un terme de recherche', 'YouTube')
    afficher(google(recherche))
```

***

Pouvez-vous suivre le rythme ?
En cas d'erreur, rejoignez le [Discord](https://discord.gg/GM2wSefRUT) ou faites un [rapport d'erreur](https://github.com/ArticOff/pyfrench/issues).

❤️ 

❤️ 