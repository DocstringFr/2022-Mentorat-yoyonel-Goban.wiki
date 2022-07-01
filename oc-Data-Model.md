# 📊Modèle de données

## Motivations

Construire un modèle de données pour représenter (simplement) le jeu de Go.
Il se compose d'un plateau nommé `Goban` et des pierres de jeux blanches et noires:
[[images/goban_board.png]]

## Implémentation

```python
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