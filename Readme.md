# Tic-Tac-Toe

A classic console-based implementation of the timeless Tic-Tac-Toe game built in Java.

## Description

This project provides a fully functional command-line Tic-Tac-Toe game that can be played by two players taking turns. The game features a simple ASCII board display and handles all game logic including win detection, draw conditions, input validation, and game state management.

## Features

- **Two-player gameplay** - Players alternate between X and O
- **Console-based interface** - Clean ASCII board display with numbered slots (1-9)
- **Win detection** - Automatically detects winning combinations (rows, columns, diagonals)
- **Draw detection** - Recognizes when the board is full with no winner
- **Input validation** - Handles invalid inputs, occupied slots, and non-numeric entries
- **Turn-based system** - Clear indication of whose turn it is
- **Slot numbering** - Easy-to-understand numbered grid system

## How to Play

1. The game is played on a 3x3 grid with numbered slots (1-9)
2. Player X always goes first
3. Players take turns by entering the number of the slot where they want to place their mark
4. The board shows the current state with X's, O's, and remaining numbered slots
5. The first player to get 3 of their marks in a row (horizontally, vertically, or diagonally) wins
6. If all 9 squares are filled and no player has 3 in a row, the game is a draw
7. Run the program again to start a new game

### Board Layout
```
|---|---|---|
| 1 | 2 | 3 |
|-----------|
| 4 | 5 | 6 |
|-----------|
| 7 | 8 | 9 |
|---|---|---|
```



## Technologies Used

- **Java** - Programming language and runtime environment
- **Scanner Class** - For handling user input
- **Arrays** - For board state management

## Game Logic

The game implements the following core mechanics:

- **Board State Management** - Uses a String array to track the state of all 9 squares
- **Player Turn System** - Alternates between X and O players using a ternary operator
- **Win Condition Checking** - Evaluates all 8 possible winning combinations (3 rows, 3 columns, 2 diagonals)
- **Input Validation** - Handles invalid inputs, out-of-range numbers, occupied slots, and non-numeric entries
- **Draw Detection** - Checks if all slots are filled without a winner

### Key Methods

- `checkWinner()` - Evaluates the current board state and returns the winner or null
- `printBoard()` - Displays the current board state in ASCII format
- `main()` - Contains the game loop and handles user interaction

## Winning Combinations

The game checks for wins in 8 possible combinations:
- 3 horizontal rows
- 3 vertical columns  
- 2 diagonal lines

## Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow consistent code formatting
- Add comments for complex logic
- Test thoroughly across different browsers
- Maintain responsive design principles

## Future Enhancements

Potential features for future development:

- **Game Reset Option** - Allow players to restart without rerunning the program
- **AI Opponent** - Single-player mode with computer AI
- **Score Tracking** - Keep track of wins across multiple games
- **Custom Board Size** - Support for larger grids (4x4, 5x5)
- **Player Names** - Allow custom player names instead of just X and O
- **GUI Version** - Graphical user interface using JavaFX or Swing
- **Network Play** - Multiplayer over network connections

## System Requirements

- Java Runtime Environment (JRE) 8 or higher
- Any operating system that supports Java (Windows, macOS, Linux)
- Terminal/Command Prompt access

## output
![alt text](image.png)
![alt text](image-1.png)