# Peggle in C with SDL2

A version of the Peggle arcade game written in C99 with SDL2: aim the cannon with the mouse, shoot the ball and clear all the orange pegs of each level. Levels are read from a binary file; pegs can be circles, rectangles or polygons, and can be static or move in circles or side to side.

| | |
|---|---|
| **Date** | July – August 2021 |
| **Course** | Algoritmos y Programación I, Universidad de Buenos Aires (FIUBA), 1st semester 2021 |
| **Type** | Final course project (pair) |
| **Authors** | Galileo Cofone Polack, Tomás Giani ([GitHub](https://github.com/tomigiani)) |

## Academic objective

Build a complete program in C from a specification: modular design with abstract data types, dynamic memory, reading a binary file format, a simple physics simulation, and a graphical interface with SDL2.

## What was done

- **Physics** (`fisica.c`, `config.h`): the ball moves under gravity with a fixed time step (200 fps), with damping and a restitution coefficient. It bounces off walls and pegs by reflection about the surface normal.
- **Geometry** (`poligono.c`): a polygon ADT (add vertices, translate, rotate about a centre), the point-to-segment closest point, and the polygon–ball distance with its normal for collision detection.
- **Pegs** (`obstaculos.c`): each peg has a colour (blue, orange, green, grey), a geometry (circle, rectangle, polygon) and a movement (static, circular, horizontal). Pegs that were hit disappear when the ball leaves the screen or gets stuck; grey pegs cannot be removed, and orange ones count towards the level goal.
- **Level loader** (`lecturas.c`): parses the binary level file (header, then movement and geometry parameters), dispatching through tables of function pointers per movement and geometry type.
- **Data structure** (`lista.c`): a generic singly linked list with an iterator holds the pegs of each level.
- **Game loop** (`main.c`): SDL2 window and events, cannon aiming with the mouse, drawing, and the level progression over 6 levels.

Parts of `main.c` (SDL window setup and text rendering) come from the skeleton provided by the course; the modules above are ours.

## Building

Needs a C compiler and SDL2 (`libsdl2-dev` on Debian/Ubuntu).

```
make
./peggle
```

The game reads the course's level file `peggle.bin`, which is not included in this repository.

## Private materials

Some material stays in a private companion repository (`peggle-c-sdl2-private`):

```
peggle-c-sdl2-private/
├── peggle.bin                     level file provided by the course
└── suppressions_20211_tp1.supp    Valgrind suppressions provided by the course
```

These files belong to the course and are not shared.

## About this repository

Claude (Anthropic's AI assistant) may appear in this repository's contributor list because it was used in 2026 to organize the files and prepare them for GitHub. The project work itself was done by the authors listed above.
