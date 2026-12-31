# CG-Mine-Sweeper

## About the Project:
A C++ Minesweeper console game for a Data Structures and Algorithms semester project, developed collaboratively by a team of two. This project is about building a console version game of mine sweeper that the player can install and play in termainal.

## Features:
- Multiple dificulty levels.
- Limited time.
- Limited flags (maxFlags = mines - 2).
- Max undos 3.
- Mines placement.

## Technologies used:
c++

## How to play:
- Select the difficulty level.
- Reveal the safe cells using the command and typing the row and column of that cell.
- Put flags on the cells that u suspect to be mines.
- Avoid revealing any mine.
- Open all safe cells to Win.


**Use the following commands to play the game:**
- o row col(open)
- f row col(flag)
- u(undo max 3)
- q(quit)

## Installation and run:
Install the minesweeper.cpp file. Open it on Vscode. If u have a c++ compiler already installed  just run the game, if not install the c++ compiler. 
**Compile the code using:**
```
g++ minesweeper.cpp -o minesweeper
```
**Run the game using:**
```
./minesweeper.exe
```
## Data Structures used:
- 2D Array to create internal board.
- 2D vector to create render board.
- Queue for cascading.
- Vector as a Stack for undo feature.

## Screenshots:
<img width="880" height="419" alt="Screenshot 2026-11-29 205013" src="https://github.com/user-attachments/assets/7fe407b9-1e39-40f6-87af-a2d3bd1a17c6" />



## Authors:
- Joshua William
- Samra Ghaffar

## License:
This project is developed for educational purposes.















