# Game Logic and Model

This document explains how FX2048 implements the rules of the 2048 game. It covers the two classes that do most of the work, `GameManager` and `GameModel`, and traces one move from key press to the end of the turn.

All statements were checked against the source on the `development` branch. Line numbers refer to that branch and may change later.

## 1. Responsibilities

The game logic is split between a pure model class and a JavaFX controller class:

| Class | Package | Responsibility |
|---|---|---|
| `GameModel` | `game` | Pure game rules: stores tile values, moves and merges tiles, adds random tiles, and detects whether any merge is still possible. It has no JavaFX UI code. |
| `GameManager` | `ui` | Connects the model to the screen. It extends JavaFX `Group`, owns the `Board`, keeps a map of `Tile` nodes, runs the animations, and updates score, move count, undo, win/game-over and auto-save. |
| `GridOperator` | `game` | Holds the grid size (default 6, allowed 4–16) and decides the order in which cells are visited for each direction. |
| `UndoManager` | `game` | Counts the undos still available (starts at 1, max 4, extra undos earned at 512, 1024 and 2048). |

The class comment of `GameManager` states this split directly: it "delegates the game rules to GameModel and keeps JavaFX animation concerns here" (`GameManager.java`, lines 69–75).

### 1.1 GameModel – important fields and methods

| Member | What it does |
|---|---|
| `Map<Location, Integer> values` | The board. An empty cell holds `null`. |
| `startGame()` | Clears the board and places the first tile. A second tile is added only if `random.nextFloat() <= 0.8f`, so a game can start with **one or two** tiles (lines 55–73). |
| `randomTileValue()` | Returns 2 with 90% probability, otherwise 4 (line 179). |
| `move(Direction)` | Moves and merges all tiles in one direction and returns a `MoveResult` (lines 87–127). It does **not** add a new tile. |
| `addRandomTile()` | Puts a 2 or 4 on a random empty cell; returns `Optional.empty()` if the board is full (lines 128–137). |
| `isFull()` / `hasMergeMovements()` | Used for game-over detection (lines 138–153). |
| `snapshot()` / `restoreSnapshot()` | Copy the board to and from a `Map` (empty = `0`). Used by undo, save/restore and auto-save. |

`move()` returns a `MoveResult` record with three parts: the list of `Movement`s (each one is a plain move or a merge), the points earned in this move, and whether a 2048 tile was created (`won`).

### 1.2 GameManager – important fields and methods

| Member | What it does |
|---|---|
| `GameModel model` | The rules engine. |
| `Map<Location, Tile> gameGrid` | The JavaFX `Tile` node shown in each cell; kept in sync with the model. |
| `UndoManager undoManager`, `MoveSnapshot undoSnapshot` | Undo support: the board, score and move count before the last move. |
| `move(Direction)` (public) | Entry point from the UI. Ignores input while an overlay (pause, quit, settings, …) is shown (lines 425–429). |
| `moveTiles(Direction)` (private) | Runs one turn: calls the model, animates, updates score/undo/win (lines 152–194). |
| `finishMoveAfterTileMotion(boolean)` | Runs after the slide animation: adds the new random tile, checks game over, and auto-saves if enabled (lines 209–225). |

## 2. Tracing one move

Example: the player presses the **Left arrow**.

1. **Input** – `GamePane.addKeyHandlers()` receives the key. Because `keyCode.isArrowKey()` is true, it calls `move(Direction.valueFor(keyCode))`, which calls `gameManager.move(Direction.LEFT)` (`GamePane.java`, lines 109–128).
2. **Overlay check** – `GameManager.move()` only continues if `board.isLayerOn()` is false. While a pause/quit/settings overlay is open, arrow keys do nothing.
3. **Previous move still animating** – `moveTiles()` first checks `isMovingTiles()`. If an animation is still running, `finishActiveTileMovement()` jumps it to the end so the new move starts from a consistent board.
4. **Save undo state** – `createMoveSnapshot()` stores the board, score and move count *before* the move.
5. **Rules** – `model.move(Direction.LEFT)` updates the board:
   - `GridOperator.sortGrid(LEFT)` sorts the traversal so cells nearest the left edge are processed first (lines 39–42).
   - For every non-empty cell, `findFarthestLocation()` slides the tile left until it reaches the edge or another tile.
   - If the next cell holds the **same value** and has **not already been merged in this move** (`mergedLocations`), the two tiles merge, and the new value is added to the points.
   - Otherwise, if the tile can slide, it is recorded as a plain move.
6. **Apply to the UI** – `applyMovements()` updates `gameGrid` and adds a slide animation for each tile, plus a "pop" (scale 1.2 → 1.0) for merged tiles. Merged source tiles are collected in `mergedToBeRemoved`.
7. **Bookkeeping** – only if tiles actually moved: save the undo snapshot, `board.incrementMoveCount()`, and `undoManager.awardEarnedUndos()`. Points are added with `board.addPoints()`; if `won` is true, `board.setGameWin(true)`.
8. **Invalid move** – if nothing moved, `shakeGamePane()` plays a short shake animation and **no new tile is added**.
9. **End of turn** – after the animation, `finishMoveAfterTileMotion()`:
   - removes the merged tiles from the board,
   - calls `model.addRandomTile()` and shows the new tile,
   - if no empty cell was found and `hasMergeMovements()` is false, sets game over. The same check also runs after the new tile appears (`addRandomTileToBoard()` / `animateNewlyAddedTile()`),
   - calls `doAutoSaveSession()` if the auto-save setting is `AFTER_EVERY_MOVE`.

Summary: **key press → `GamePane` → `GameManager.move()` → `moveTiles()` → `GameModel.move()` → animations → `finishMoveAfterTileMotion()` → `GameModel.addRandomTile()` → game-over / auto-save check.**

## 3. Worked example: moving one row left

One row of a 4×4 board (empty cells shown as `0`). I ran these cases directly against `GameModel.move(Direction.LEFT)` using the compiled classes:

| Before | After | Points | Why |
|---|---|---|---|
| `2 2 2 0` | `4 2 0 0` | 4 | The first two 2s merge. The third 2 slides next to the new 4 but cannot merge with it. |
| `2 2 2 2` | `4 4 0 0` | 8 | Two separate merges. The new 4s do **not** merge again in the same move, because of `mergedLocations`. |
| `0 4 0 4` | `8 0 0 0` | 8 | The first 4 slides to the edge; the second 4 slides and merges with it. |
| `2 0 0 0` | `2 0 0 0` | 0 | Nothing can move, so `tilesMoved()` is false: no new tile, and the board shakes. |

The new random tile is added later by `GameManager`, not by `GameModel.move()`, so it is not shown in the "After" column.

### 3.1 Runtime check

I ran the game with `mvnw.cmd javafx:run` (Windows 11, Temurin JDK 25.0.1) and saw the following:

- A new game on the default 6×6 grid started with **only one tile** (a single `2`, score 0, moves 0, undos 1). This matches `startGame()`: the second tile is optional.
- After pressing **Down** once, the `2` slid from the fifth row to the bottom row, and one new `2` appeared in a random empty cell. MOVES changed from 0 to 1 and SCORE stayed 0, because no tiles merged. The undo button in the toolbar became enabled, because `moveTiles()` stores an undo snapshot via `setUndoSnapshot()` and `updateUndoAvailability()` sets `undoAvailable` to true.
- After each valid move, the tiles slid with an animation and one new tile appeared.
- When a move could not change the board, the board shook and no new tile appeared.

## 4. Game-over detection

`hasMergeMovements()` only checks the **UP** and **LEFT** neighbour of each cell. That is enough: if a tile matches its right neighbour, that neighbour also matches its left neighbour, so checking one side of each pair covers every pair. The game is over when the board is full **and** no adjacent pair has the same value.

## 5. Observations for maintenance

- **Javadoc vs. code:** the `GameManager` constructor comment says "default 6x6". This matches `GridOperator.DEFAULT_GRID_SIZE = 6`, but the actual size comes from `UserSettings.LOCAL.getGridSize()`, so a saved setting can change it.
- **Settings file is read on every move:** `finishMoveAfterTileMotion()` calls `UserSettings.LOCAL.getAutoSave()` after every move (`GameManager.java`, line 222). `getAutoSave()` calls `restore(...)`, which reads `settings.properties` from disk each time (`UserSettings.java`, lines 128–130). When the file does not exist, every move logs `INFO: Properties file not found: settings.properties`; I saw this message repeat in the console while playing. It does not stop the game, but it is unnecessary file I/O and log noise, so it is a candidate for a preventive/perfective change (for example, caching the setting).
- **Numeric keypad input (possible issue, not tested at runtime):**
  1. *Possible exception.* `GamePane` sends every key where `isArrowKey()` is true to `Direction.valueFor()`, which calls `Direction.valueOf(keyCode.name())`. In JavaFX 27, `isArrowKey()` is also true for the numeric-keypad keys `KP_UP`, `KP_DOWN`, `KP_LEFT` and `KP_RIGHT`, and there is no `Direction.KP_UP`. In theory, this could throw `IllegalArgumentException`.
  2. *Not tested at runtime.* No `IllegalArgumentException` appeared in the console during my Windows test. However, my laptop has no physical numeric keypad (see point 4), so the keypad case itself could not be exercised. This point is based on source code only.
  3. *NumLock on.* With NumLock on, the keypad sends `NUMPAD8`, `NUMPAD2`, `NUMPAD4` and `NUMPAD6`. These are not arrow keys (`isArrowKey()` is false; checked with jshell against JavaFX 27), so they are ignored and do not move tiles.
  4. *Proposed change: WASD controls.* My device has no numeric keypad, so keypad keys cannot serve as an alternative way to move. Many compact laptop keyboards have the same limitation. I therefore propose adding **W / A / S / D** as movement keys (up / left / down / right), alongside the existing arrow keys. Because `S` is currently mapped to `saveSession()` in `GamePane.addKeyHandlers()`, **save would move to `Ctrl+S`**. The existing `cmdCtrlKeyPressed` flag, already used to change the behaviour of `Q`, could detect Ctrl, or `KeyEvent.isShortcutDown()` could be used instead. This change is **not implemented** in this pull request. It is a proposal for a future change request (perfective, user-facing enhancement). The keyboard-controls documentation would need to be updated with it. The toolbar Save button's tooltip only says "Save Session" (`ToolbarPanel.java`, line 26) and does not mention the key, so it would not need to change.

## 6. Existing tests

`src/test/java/io/github/brunoborges/fx2048/game/GameModelTest.java` already covers these rules:

- `moveLeftMergesAdjacentTilesAndTracksScore`
- `moveLeftOnlyMergesEachDestinationOnce`
- `moveRightSlidesTilesToFarthestAvailableLocation`
- `moveReportsWinningMerge`
- `fullBoardWithoutPairsHasNoAvailableMergeMovements`
- `fullBoardWithAdjacentPairHasMergeMovements`
- `addRandomTileFillsAnAvailableLocation`

I ran `mvnw clean test` on Windows 11 with Temurin JDK 25.0.1. Result: 37 tests, 0 failures, 0 errors, 0 skipped.

## 7. Source references

- `src/main/java/io/github/brunoborges/fx2048/game/GameModel.java`
- `src/main/java/io/github/brunoborges/fx2048/ui/GameManager.java`
- `src/main/java/io/github/brunoborges/fx2048/game/GridOperator.java`
- `src/main/java/io/github/brunoborges/fx2048/game/UndoManager.java`
- `src/main/java/io/github/brunoborges/fx2048/game/Direction.java`
- `src/main/java/io/github/brunoborges/fx2048/ui/GamePane.java` (`addKeyHandlers()`)

*AI assistance: Claude (Anthropic) was used to read the source and draft this document. Every claim was checked against the source files listed above, and the worked examples were produced by running `GameModel.move()` directly.*
