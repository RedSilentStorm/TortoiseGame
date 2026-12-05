# Tortoise Game

## Overview
The Tortoise Game is a console-based grid game coded in **C**, where the player controls a tortoise and moves it around a grid. The objective is to collect berries and avoid pits while managing the energy levels.

## Features
- Tortoise represented by the symbol `@`.
- Berries represented by `*` that the player collects for energy.
- Pits represented by `0` that cause the player to lose the game when stepped on.
- A grid where the tortoise moves and interacts with berries and pits.
- Dynamic energy system where each movement costs energy.
- The game ends when the player runs out of energy or collects all berries.

## Screenshots

![Gameplay](https://github.com/user-attachments/assets/5f38f997-573d-4d21-b3d2-39f1b5598892)

| Start | Board | Eating a berry |
|:---:|:---:|:---:|
| ![Start](https://github.com/user-attachments/assets/74003720-b982-4fbd-bda5-78e4445d5f26) | ![Board](https://github.com/user-attachments/assets/76c902b0-70c3-49be-9abe-4deb848022db) | ![Berry](https://github.com/user-attachments/assets/b5188414-5a85-43d8-8ed7-49c5490dd2b9) |
| Asks for the grid size | Tortoise `@`, berries `*`, pits `0` | Each berry adds energy |

| You win | Fell into a pit | Out of energy |
|:---:|:---:|:---:|
| ![Win](https://github.com/user-attachments/assets/ead532b7-d5ce-4beb-b87b-1c11ca017373) | ![Pit](https://github.com/user-attachments/assets/e28d5292-ed12-417b-9c7f-acc77bf94719) | ![Out of energy](https://github.com/user-attachments/assets/16c728eb-38d6-4796-ac49-c68eeda1ee3a) |
| All berries collected | Stepping on `0` ends the game | Energy reached 0 |

## How to Play
1. The game starts by displaying a grid populated with the tortoise (`@`), berries (`*`), and pits (`0`).
2. You control the tortoise (`@`) using the following controls:
    - **w**: Move up
    - **a**: Move left
    - **s**: Move down
    - **d**: Move right
3. The goal is to collect all berries (`*`) and avoid stepping on pits (`0`).
4. Each move costs energy (starting at 20). Collecting a berry adds energy.
5. The game ends when:
    - All berries are collected (***You win***).
    - You step on a pit (***Game over***).
    - You run out of energy (***Game over***)
