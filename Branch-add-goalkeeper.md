### Overview

- **Description:** 
  - Second branch of [pygame-football repos](https://github.com/tara-nguyen/pygame-football/wiki)
  - Developed from branch [`master`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-master) 
    - See [repos at initial commit](https://github.com/tara-nguyen/pygame-football/tree/4a8ffb20957ad7faba00bda1d9cf337846650662)
    - **Major change:** [Add a goalkeeper who is able to move between goal posts, catch the ball, and kick it back to the outfielder.](https://github.com/tara-nguyen/pygame-football/milestone/1)
  - **Status:** Completed
- **Author:** [Tara Nguyen](https://github.com/tara-nguyen)
- **Language:** Python 3.7.8
- **PyGame version:** 1.9.6

### List of modules

**New modules:**
- `MyFirstGameUsingClassesVer2` – main program, from which the game is initiated
- `NonplayerClasses` – adapted from `ClassesForMyFirstGame` (from branch [`master`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-master)); contains classes `Game`, `Background`, `Goal`, and `Ball`
- `PlayerClasses` – adapted from `ClassesForMyFirstGame` (from branch [`master`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-master)); contains classes `Player`, `Goalkeeper`, and `Outfielder`

**Unused modules (from branch [`master`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-master)):**
- `ClassesForMyFirstGame`
- `MyFirstGame`
- `MyFirstGameUsingClassesVer1`

### Commits

**Changes from `MyFirstGameUsingClassesVer1` to `MyFirstGameUsingClassesVer2`:**
- Add goalkeeper
- Add `processMovements()` function

**Changes from `ClassesForMyFirstGame` to `NonplayerClasses`, excluding changes to `Ball` class:**
- Remove `Player` class
- Add to `Game`: `addToLists()` and `getLists()` methods
- Add to `Background`: `load()` method
- Add `isBetween()` and `getTrig()` functions, outside of the classes

**Changes to `Ball` class in `NonplayerClasses`:**
- Add method `load()`
- Remove `getSinCos()`
- Rename `moveBall()` to `move()` and modify it to accommodate goalkeeper movements
- Modify `hitPlayer()` to accommodate the presence of multiple players

**Changes from `ClassesForMyFirstGame` to `PlayerClasses`:**
- Keep only `Player` class and remove the rest
- Add classes: `Goalkeeper` and `Outfielder`
- Rename `setStartPos()` to `setFootStartPos()`
- Add to `Player`: `adjustFootStartPos()` method
- Split `blit()` into `blitFeet()` and `blitBody()`
- Remove `getSinCos()`
- Move `move()` method from `Player` to `Outfielder`. `Goalkeeper` has its own `move()` method
- Modify `updatePlayer()` and `updateFoot()` to accommodate movements of multiple players
- Split `kickBall()` method in `Player` into:
  - `prepareBallKick()`, `updateKickingFoot()`, and `checkBallTouch()` in `Player`; and
  - `kickBall()` in `Goalkeeper` and in `Outfielder`