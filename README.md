# Python Birds

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

An educational 2D game project created to teach object-oriented programming in Python. This repository contains the simpler version of the game, without replay or reset functionality.

A more advanced version is available in the original `diversao` branch: [Python Birds — diversao](https://github.com/pythonprobr/pythonbirds/tree/diversao).

## Technologies

- Python 3 (the original development environment used Python 3.4)
- Tkinter for the graphical interface
- Python standard library only; Pygame is not required

## Run the game

```bash
python placa_grafica_tkinter.py
```

Use the up/down arrow keys to adjust the launch angle, then press Enter or Space to launch.

## Run tests

```bash
python executor_de_testes.py
```

The project also includes console-based game logic in `placa_grafica.py` and test modules under `testes/`.

## Main modules

- `atores.py`: game actors such as birds, pigs, and obstacles
- `fase.py`: level state, actor management, collisions, and point calculation
- `placa_grafica.py`: console rendering
- `placa_grafica_tkinter.py`: graphical window and player interaction
- `templates.py`: reusable templates and game presentation helpers

## Game model

Actors are represented as points on a Cartesian plane. Birds follow projectile-motion calculations under constant gravity. Collisions with obstacles, pigs, or the ground update actor states. A level ends in victory when no active pigs remain; otherwise, the result is a defeat.

## Demonstration

[Python Birds video playlist](https://www.youtube.com/watch?v=b899h0lNd7U&list=PLA05yVJtRWYTm0sIa6n56UpCjCsR5ekla)

## Contributors

- [Giovane Liberato](https://github.com/giovaneliberato)
- [Guido Luz](https://github.com/GuidoBR)
- [Michel Amaral](https://github.com/michelamaral)
- [Renzo Nuccitelli](https://github.com/renzon)

The repository includes a LICENSE file. See it for the applicable terms.
