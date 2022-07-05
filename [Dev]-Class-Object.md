# 🐍Class Object

Le but n'est pas de refaire le cours de [🌐Docstring](https://www.docstring.fr/formations/loriente-objet-les-bases/introduction-a-la-programmation-orientee-objet-227/) sur les classes (programmation orientée objet), mais de s'intéresser aux mécanismes (de bases) des [📚classes 🐍Python🐍](https://docs.python.org/fr/3/tutorial/classes.html) utilisés dans ce projet.

La structure de classe principale est [📁`goban.py::Goban`](https://github.com/DocstringFr/2022-Mentorat-yoyonel-Goban/blob/48317301779d4e369af36994c0dec0faa5a1f75a/goban.py):
```python
"""
Ressource fournie par OpenClassRoom pour le sujet/projet
"""
class Goban(object):
    def __init__(self, goban):
        self.goban = goban

    def get_status(self, x, y):
        [...]

    def is_taken(self, x, y):
        pass
```
avec un [📚constructeur `__init__`](https://docs.python.org/fr/3/tutorial/classes.html#class-objects) prenant en paramètre une liste de chaines de caractères `goban` (même si non spécifier dans le type hints et/ou documentation) qu'on affecte à un [📚membre de classe/attribut](https://docs.python.org/fr/3/tutorial/classes.html#class-and-instance-variables) `Goban.goban` (pour sauvegarder/"copier").

La classe possède 2 méthodes de classe `Goban.get_status(int, int) -> State` et `Goban.is_taken(int, int) -> bool`. Ces deux méthodes de classes représentent l'API de notre classe, c'est à dire le protocole de communication ou le mode d'emploi pour utiliser cette classe.

La première méthode de classe `Goban.get_status(int, int) -> State` (son implémentation) est fournie par OpenClassRoom, elle permet à partir de coordonnées `(x, y)` (position sur le goban) de déterminer l'état de la case (en utilisant le modèle de données `Enum` pour l'état de la case). Comme elle est implémentée, c'est un 🔨outil fournit qu'on doit utiliser.

La seconde méthode de classe `Goban.is_taken(int, int) -> bool` n'est pas implémentée, d'ou la présence de [📚`pass`](https://docs.python.org/fr/3/reference/simple_stmts.html#the-pass-statement) qui dénote que rien ne passe.

💡 Tout le but de ce projet/excercice est d'implémentée cette fonction.

Une bonne pratique (Python et en programmation en général) est de bien séparer/isoler les développements (📄[Séparation des préoccupations](https://fr.wikipedia.org/wiki/S%C3%A9paration_des_pr%C3%A9occupations)). OpenClassRoom nous fournit un fichier source `goban.py` avec une classe `Goban` qui contient une partie de code fournit. Il est bien d'essayer autant que possible de ne pas toucher ce fichier (source, d'entrée) et d'essayer de faire son développement, expérimentation, travail sur un autre fichier, une autre classe pour implémenter la solution, donc implémenter `is_taken(...)`.

💡 L'idée va être d'utiliser un mécanisme en programmation objet appelé surcharge (ou 🏴󠁧󠁢󠁥󠁮󠁧󠁿overload🇺🇲).

Pour ce faire, on va créer un fichier d'implémentation de solution `soluce_mentorat.py` (par exemple) et utiliser une classe de solution nommée `SolutionMentoratGoban` qui va [📚hériter](https://docs.python.org/fr/3/tutorial/classes.html#inheritance) de `goban.py::Goban`: [📁solution_mentorat.py](https://github.com/DocstringFr/2022-Mentorat-yoyonel-Goban/blob/8cc7f8baf4a7d5920cd954a4c962c1972d71fb33/soluce_mentorat.py)
```python
from typing import List

from goban import Goban, Status


class SolutionMentoratGoban(Goban):
    def __init__(self, goban: List[str]):
        super().__init__(goban)

    def is_taken(self, x: int, y: int) -> bool:
        """
        si la pierre à une position x, y sur un goban est prise ou pas
        """
        [...]
        return True
```

`SolutionMentoratGoban` récupère par héritage la méthode d'instance `__init__` de `goban.py::Goban`, de même pour la méthode de classe `Goban.get_status(int, int) -> Status`.

Pour la méthode d'instance `__init__`, on utilise une formulation python avec l'opérateur [`super()`](https://docs.python.org/fr/3/library/functions.html#super) qui permet de remonter au parent de l'objet de classe courant utilisé (dans ce cas une instance d'objet de la classe `SolutionMentoratGoban` ayant comme parent `Goban`).

Enfin, on peut par surcharge/redéfinition implémenter `is_taken(int, int) -> bool` dans `SolutionMentoratGoban`, et dans cette implémentation on peut utiliser tout ce qui est défini au préalable dans la classe parent `Goban` et/ou dans la nouvelle classe en cours d'implémentation `SolutionMentoratGoban`.

Bien sûre par la suite, en particulier dans les tests unitaires, on doit importer cette nouvelle classe/implémentation de solution pour la tester/l'utiliser: [📁tests/test_goban.py](https://github.com/DocstringFr/2022-Mentorat-yoyonel-Goban/blob/8cc7f8baf4a7d5920cd954a4c962c1972d71fb33/tests/test_goban.py)
```python
# from goban import Goban
import pytest

from soluce_mentorat import SolutionMentoratGoban as Goban


def test_white_is_taken_when_surrounded_by_black():
    goban = Goban(
        [
            ".#.",
            "#o#",
            ".#.",
        ]
    )

    assert goban.is_taken(1, 1) is True
[...]
```
Pour minimiser les modifications dans `test_goban.py`, on utilise une syntaxe Python [📚`as`](https://docs.python.org/fr/3/reference/simple_stmts.html#the-import-statement) qui permet de redéfinir (le nom d') un import, et dans ce cas on transforme `SolutionMentoratGoban` vers `Goban` pour que ce soit transparent par la suite dans l'implémentation de `test_goban.py`.
