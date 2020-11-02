### Overview

- **Description** 
  - Third branch of [pygame-football repos](https://github.com/tara-nguyen/pygame-football/wiki)
  - Developed from branch [`add-goalkeeper`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-2:-add-goalkeeper) 
    - Major changes:
      - [Enable outfielder to move in any direction using only the arrow keys](https://github.com/tara-nguyen/pygame-football/milestone/2)
      - [Fix strange ball behavior](https://github.com/tara-nguyen/pygame-football/milestone/4)
  - **Status:** Completed
- **Author:** [Tara Nguyen](https://github.com/tara-nguyen)
- **Language:** Python 3.7.8
- **PyGame version:** 1.9.6

### List of modules

**New modules**
- `MyFirstGameUsingClassesVer3` – main program, from which the game is initiated
- `MoveFunctionsUpdated` – updated version of `MoveFunctions`

**Unused modules**

From branch [`add-goalkeeper`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-2:-add-goalkeeper)
- `MyFirstGameUsingClassesVer2`
- `MoveFunctions`

From branch [`master`](https://github.com/tara-nguyen/pygame-football/wiki/Branch-1:-master)
- `ClassesForMyFirstGame`
- `MyFirstGame`
- `MyFirstGameUsingClassesVer1`

### Commits

**Changes to `LineParams`**
- Add functions: `getIntersect()`, `getDistToLine()`, `isBetween()`, and `checkSide()`

**Changes from `MoveFunctions` to `MoveFunctionsUpdated`**
- Split big chunks of a function into several other functions for neatness
- Add code for diagonal movements
- Rename most of the functions

**Changes from `MyFirstGameUsingClassesVer2` to `MyFirstGameUsingClassesVer3`**
- Move `processMovements()` function to `Game` in `NonplayerClasses`

**Changes to `Game` class**
- Add to `Game`: `processMovements()` method (moved from `MyFirstGameUsingClassesVer3`)
- Remove: `addToLists()`, `getLists()`, and `isBetween()`

**Changes to `Goal` class in `NonplayerClasses`**
- Remove `getCenter()` and `getCenterPos()`

**Changes to `Ball` class in `NonplayerClasses`**
- Remove: 
  - `setVelocity()`
  - `getVelocity()` 
  - `setFinalStep1()`  
  - `setFinalStep2()`  
  - `decrementStep()`
  - `hitGoalPosts()`  
  - `checkBouncing()`  
  - `hitPlayer()` 
  - `checkGoal()`
- Rename:
  - `setFirstStep()` to `setStep1`,
  - `setStep()` to `setStep2()`,
  - `setFinalStepSB()` to `apprScrBounds()`,
  - `setFinalStepGP()` to `apprGoalPosts()`,
  - `bounceBack()` to `bounceOff()`,
  - `resetBall()` to `reset()`, and
  - `updateBall()` to `update()`
- Add methods: `getNewStep1()`, `getNewStep2()`, `apprPlayer()`, and `bounceOffPl()`
- Modify code for setting final step (`apprScrBounds()`, `apprGoalPosts()`, and `apprPlayer()`)
- Modify `bounceOff()` so that the ball bounces off properly (see [#17](https://github.com/tara-nguyen/pygame-football/issues/17))
- Modify `move()` so that the ball makes only one movement per keypress

**Changes to `PlayerClasses`**
- Add to `Player`: `getCorners()` method
- Move code for `getMidpoint()` into `getRotation()` and remove `getMidpoint()`
- Combine `moveStraight()`, `moveToBall()`, and `moveAroundBall()` into one method called `move()` in `Player`. Remove `move()` method in `Outfielder`
- Rename: 
  - `getDistanceToBall()` to `getDistToBall()`
  - `getDistanceMoved()` to `getDistMoved()`
  - `updatePlayer()` to `updateAll()`
  - `move()` in `Goalkeeper` to `moveAcross()`
- Combine `prepareBallKick()` and `updateKickingFoot()` into one method called `kickBall()` in `Player`. Remove `kickBall()` methods in `Goalkeeper` and `Outfielder`