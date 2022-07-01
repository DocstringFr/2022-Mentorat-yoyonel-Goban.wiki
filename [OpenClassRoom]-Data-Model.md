# 📊Modèle de données

## Motivations

Construire un modèle de données pour représenter (simplement) le [jeu de Go](https://fr.wikipedia.org/wiki/Go_(jeu)).

Il se compose d'un plateau nommé [Goban](https://fr.wikipedia.org/wiki/Goban) et des [pierres de jeu](https://fr.wikipedia.org/wiki/Pierre_(go)) blanches et noires:
[[images/goban_board.png]]

Le projet s'intéresse à implémenter un vérificateur de la règle de [capture](https://fr.wikipedia.org/wiki/Go_(jeu)#Capture) du jeu:
[[images/Go_capturing.png]]

## Implémentation

### Représentation en mémoire du Goban

Le data model utilisé par OpenClassRoom est articulé autour des données de tests, par exemple:
```python
from ... import Goban


def test_white_is_taken_when_surrounded_by_black():
    goban = Goban(
        [
            ".#.",
            "#o#",
            ".#.",
        ]
    )
    [...]
```

L'élément important est la définition du `Goban` par une liste de chaines de caractères `list[str]` qui décrit l'ensemble des lignes formant le `Goban`.

Par exemple:
```python
goban_board = [
    ".#.",
    "#o#",
    ".#.",
]
```
décrit un `goban` de 3 lignes car `len(goban_board) == 3` et chacune des lignes comporte 3 colonnes car `len(goban_board[0]) == 3` (par exemple).

Avec ce type de réprésentation de données, l'adressage (comment accéder à un élément) se fait en indiquant d'abord l'indice de la ligne (en partant de 0, comme tout indice en Python) et ensuite l'indice de la colonne:
[[images/[OpenClassRoom]-Data-Model-00.jpg]]

En représentation Python des lignes/colonnes vers des indices (mémoires) de lignes de chaines de caractères:
```python
# Representation en indice mémoire (liste de "liste") d'un plateau goban
repr_in_memory_goban_board = [
    [(y=0, x=0, value="."), (y=0, x=1, value="#"), (y=0, x=2, value=".")],
    [(y=1, x=0, value="#"), (y=1, x=1, value="o"), (y=1, x=2, value="#")],
    [(y=2, x=0, value="."), (y=2, x=1, value="#"), (y=2, x=2, value=".")],
    
]
```

Par exemple pour récupérer la pierre blanche `o`, on doit adresser dans l'espace mémoire du `Goban` comme suit:
[[images/[OpenClassRoom]-Data-Model-01.jpg]]
```python
indice_ligne = 1
indice_colonne = 1
assert goban_board[indice_ligne][indice_colonne] == 'o'
```

Et par exemple pour récupérer la pierre noire de la première ligne:
[[images/[OpenClassRoom]-Data-Model-02.jpg]]
```python
indice_ligne = 0
indice_colonne = 1
assert goban_board[indice_ligne][indice_colonne] == '#'
```


J'insiste un peu car ça peut être vu comme contre-intuitif de devoir spécifier la ligne avant la colonne. 

Généralement (en mathématique/géométrie) on parle de coordonnées (x, y), donc avec la spécification de l'abscisse (colonne) avant l'ordonnée (ligne).

### Représentation des emplacements sur le `Goban`

OpenClassRoom utilise des [🐍énumérations📚](https://docs.python.org/fr/3/library/enum.html) pour associer des **états** à des constantes (ici des entiers/`int`):
```python
# goban.py
import enum


class Status(enum.Enum):
    """
    Enum representing the Status of a position on a goban
    """

    WHITE = 1
    BLACK = 2
    EMPTY = 3
    OUT = 4
```

Cette représentation à l'avantage de permettre de définir la correspondance entre la **logique métier** (le jeu de Go) et l'implémentation => le code.

Cette représentation des états des "cases" est le modèle de donnée utilisée par l'API exposée dans [🐍classe📚](https://docs.python.org/fr/3.10/tutorial/classes.html#classes) [`goban.py::Goban`](https://github.com/DocstringFr/2022-Mentorat-yoyonel-Goban/blob/main/goban.py).

La [🐍méthode de classe📚](https://docs.python.org/fr/3.10/tutorial/classes.html#method-objects) [`Goban.get_status(x: int, y: int) -> Status`](https://github.com/DocstringFr/2022-Mentorat-yoyonel-Goban/blob/a0260cd5d2e1f4c8bd2443b9b23afbd0260a0dde/goban.py#L22-L46) implémente cette API:
```python
# goban.py
class Goban(object):
    [...]
    def get_status(self, x, y):
        """
        Get the status of a given position
        Args:
            x: the x coordinate
            y: the y coordinate
        Returns:
            a Status
        """
        if (
            not self.goban
            or x < 0
            or y < 0
            or y >= len(self.goban)
            or x >= len(self.goban[0])
        ):
            return Status.OUT
        elif self.goban[y][x] == ".":
            return Status.EMPTY
        elif self.goban[y][x] == "o":
            return Status.WHITE
        elif self.goban[y][x] == "#":
            return Status.BLACK
```

⚠️ Les lecteurs les plus attentifs auront remarquer que ce code suppose que le goban (représentation en ligne de strings) ne contient que des caractères "conformes": `'.'`, `'o'` ou `'#'`, mais ne gère pas le cas ou n'importe quel autre caractère est présent. 

Dans ce cas (caractère invalide) `Goban.get_status(...)` renverra un `None`, car toute méthode/fonction Python renvoie quelque chose et `None` si aucune spécification/valeur de retour:
```python
>>> from goban import Goban
>>> print(Goban(["nimportekwa"]).get_status(0,0))
None
```

Utiliser `None` par la suite peut engendrer des résultats innatendus, voir des ❌ bugs 🐛 . 

Généralement, il faut faire ⚠️attention⚠️ à ces retours de valeurs et les cas limites (comme ici).