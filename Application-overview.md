# 2048FX Application Overview

## 1. Introduction
2048FX is a Java-based desktop version of the popular 2048 puzzle game. It uses JavaFX to provide a graphical user interface.

## 2. Purpose
The purpose of the application is to allow users to play the 2048 puzzle game by moving numbered tiles on a grid and combining tiles with the same value.

## 3. Main Features
- Move tiles using keyboard controls.
- Combine tiles with the same number.
- Generate new tiles after successful moves.
- Save and restore game sessions.
- Undo previous moves.
- Pause and resume the game.
- Change game settings and grid size.
- Display the game board and status information.

## 4. Main Components

### App package
Contains the application entry point. `Game2048.java` starts the JavaFX application, creates the main window and loads the game interface.

### UI package
Contains the graphical interface. `GamePane.java` manages the game display and user input, including keyboard and swipe controls.

### Game package
Contains the main game logic. `GameManager.java` manages game operations, while `GameModel.java` handles the game state and tile movement rules.

### Persistence package
Handles saving and restoring game information and user settings.

### Settings package
Contains configuration-related functionality used by the application.

## 5. Technologies Used
- Java
- JavaFX
- Maven
- Git and GitHub

## 6. Intended Users
The application is intended for users who enjoy simple puzzle games and want to play 2048 on a desktop computer.

## 7. Conclusion
2048FX separates its application interface, game logic and supporting functionality into different packages. This structure makes the application easier to understand, maintain and extend.