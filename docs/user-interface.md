# FX2048 user interface and controls

## How the interface is assembled

[Game2048](../src/main/java/io/github/brunoborges/fx2048/app/Game2048.java) uses [GamePane](../src/main/java/io/github/brunoborges/fx2048/ui/GamePane.java) as the root of its JavaFX scene. The pane is a `StackPane` containing the main game area and a bottom system status bar. `GamePane.createGameManager()` creates a [GameManager](../src/main/java/io/github/brunoborges/fx2048/ui/GameManager.java) for the selected grid size and adds it to the pane. `GameManager` creates the game model and the [Board](../src/main/java/io/github/brunoborges/fx2048/ui/Board.java), adds the board as a child, and wires up its toolbar actions.

`Board.createScore()` builds the title, score, best score, move count, undo count, and timer display. The counters bind to properties in `GameState`, and the timer label binds to `GameTimer.clockProperty()`. `Board.createGrid()` draws a background cell for every grid position. `Board.addTile()` places a numbered tile in the same grid group using `positionTile()`. `calculateGridScale()` scales that group for the selected grid size.

## Keyboard controls

`GamePane.addKeyHandlers()` registers the key-press and key-release handlers. The key-press handler implements these controls.

| Key | Action |
| --- | --- |
| Up, Right, Down, Left | Request a move in the corresponding direction through `Direction.valueFor()` and `GameManager.move()`. |
| `S` | Open the save-session confirmation through `GameManager.saveSession()`. |
| `R` | Open the restore-session confirmation through `GameManager.restoreSession()`. |
| `P` | Pause the game and show the pause overlay through `GameManager.pauseGame()`. |
| `U` | Request an undo through `GameManager.undoMove()`. |
| `Q` | Request to quit through `GameManager.quitGame()` when neither Control nor Command is tracked as pressed. The first request opens the confirmation overlay. |
| `F` | Toggle full-screen mode on the JavaFX `Stage`. |

The Control and Command press and release cases update the flag used by `Q`. `GamePane.addSwipeHandlers()` also sends the four swipe directions to the same movement method. `GameManager.move()` checks whether an overlay is active before calling `moveTiles()`, which applies the model's move result to the board.

## Keyboard focus

JavaFX sends a key event to the node with keyboard focus. The handlers live on `GamePane`, so the event must reach the pane for its shortcuts to run. Giving the pane focus during play directs key events there. `Game2048.start()` calls `gamePane.requestFocus()` after showing the stage. The pane makes itself focus-traversable with `setFocusTraversable(true)` and requests focus on mouse clicks and after `changeGridSize()` replaces the game manager.

When an overlay opens, the layer listener in `Board.initGameProperties()` calls `OverlayPanel.focusFirstButton()`. When the layer closes, the listener removes the overlay and requests focus on the board's parent, `GameManager`. That node sits inside `GamePane`, which can receive key events as they bubble up from it.

## Toolbar, status bar, and resizing

- **Toolbar.** `Board.createToolBar()` reserves space below the grid, and `Board.setToolBar()` adds the [ToolbarPanel](../src/main/java/io/github/brunoborges/fx2048/ui/ToolbarPanel.java). Its buttons cover Save Session, Restore Session, Pause Game, Try Again, Undo Move, Best Scores, Settings, About the Game, and Quit Game. The board disables the toolbar while an overlay is active.
- **System status bar.** `GamePane.createStatusBar()` gives the [SystemStatusBar](../src/main/java/io/github/brunoborges/fx2048/ui/SystemStatusBar.java) a fixed height of 20 and binds its preferred width to the pane. `SystemStatusBar.update()` refreshes process CPU load, JVM memory usage, and the garbage collection count every two seconds.
- **Resizing.** The pane's width and height listeners call `resizeGameManager()`. After allowing for the configured margin and the status bar, `calculateGameScale()` takes the smaller of the available width and height ratios. `GameManager.setScale()` applies the same scale on both axes, and the pane centers the game area above the status bar.
