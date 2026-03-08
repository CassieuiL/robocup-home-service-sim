## September 9

Finished the first full reading of `nfsq`.

## September 10

There are roughly three types of test problems, centered around the core classes.

**Plan:** Before next Wednesday (the 17th), finish the second full pass through the code, distinguish the problem types, and understand why some problems can or cannot achieve high scores.

## September 11

Reviewed the `int plan` function.

## September 12

Reviewed task-risk and constraint management.

## September 13

“Put all red cups into the fridge?” Is this valid? If only the IDs are different, is that acceptable? The position is in `Task.X`.

Section 7.1 says that each question should have only one answer. Then how can `GetSmallObject` assume that asking twice and getting the same result means the answer is correct?

## September 15

Fixed the Boost library issue in `CMakeLists.txt`.

**Wang Zhiyuan said that there is a type of unsolved problem where the robot has to `goto` many objects located in different places, so in the end it can only choose one `goto`, earning very few points. But if those objects are first moved to the same location and then `goto` is executed, much higher scores can be achieved.**

## September 16

High-density constraint problems can score well because if the risk is too high and greater than 2, the task simply will not be executed.

```
AskLoc → Move?
```

**Need to inspect the `Move` function and the two `Sense` functions.**

**Can there be location 0 or negative locations?**

### Problem 16

This problem puts many objects into the same location and mainly tests efficiency.

Improvement ideas:

1. Optimize execution actions
2. Optimize task scheduling
3. Cache `ask` results

### Problem 4

Constraint violations make the reward of some tasks too low.

Need to sacrifice small gains for bigger gains: violate two constraints in order to complete a more valuable task.

1. Reduce redundant queries
2. Replace `risk < 2` with `E(score)`
3. Introduce a hard “high-risk forbidden zone”
4. Move the “open door first, then put object in” logic from Stage 1 into Stage 2, to avoid repeated pickup / putdown / open / pickup / putin chains

**5. There is a potential index bug in the `sense` function (fixed).**

1. Reduce the side effects of “protective `PutDown/FromPlate`”.

Location: the part in `Move()` where `PutDown/FromPlate` is automatically used to avoid `move_cons`.
 If `findrightlocation()` returns an unreasonable fallback location (currently defaulting to 2), it can cause unnecessary movement and placement.

Suggestion:

- Let `findrightlocation(a)` first try returning the current safe location (no movement),
- then the target-task-required location,
- and only then an arbitrary safe location.

If the current location is already safe, do not force `PutDown` inside `Move()`. This can reduce oscillation.

1. `MustChooseOne` can be optimized.

## September 17

`takeout` and `solvetask_takeout`.

Should we first pick up `a` and then open `b`, or first open `b` and then take `a`?

## September 18

Organized low-scoring problems and national competition problems, looking for ideas from earlier versions of the code.

Should I modify `E(x)`, or should I add solving logic for unsolvable problems?

## September 19

Replaced `risk < 2` with `E(score)`.

Score improved from 9k to 11k.

Tried again at night, but performance did not seem to improve significantly.

## September 20

New problem types:

- Problem 17: multiple goals + strong constraint conflicts
- Problem 20: repeated tasks + multi-`goto`
- Problem 7: timeout

## September 21

Modified the `goto` problem, only a small bug remains.

## September 22

Fixing bugs.

## September 23

`nfsq4.2` completed support for multi-`goto` problems.

## September 24

Competition workflow.

## September 25

How to handle large objects in multi-`goto` tasks?

Problems 23 and 24: multiple tasks at the same location, false high-risk judgment, no tasks executed.

Problem-setting idea: is a higher score always better, or is a lower-risk strategy more cost-effective?

Problem 25 includes both large-object and small-object `goto`. Should repeated-task detection be added?

Problems 25, 26, and 27 are exactly the same.
 **Excellent problem set worth over 800 points!**

Problem 28: multi-`goto`

Problems 29 and 30: multi-`goto`, both can get 600+, and problem 30 can get 800+.

Actually, I think if there is something on the plate, it is very likely to be a “bad” object and should be handled first, otherwise it moves together with the robot.

Problem 31: constraints conflict with the environment; after correction the score became 564, theoretical full score 700.

Problems 31, 32, and 33 are the same.

Problems 34, 35, and 36 are the same, action-planning type problems.

## September 28

Problem 36 has two large objects with the same name, which can easily cause ambiguity in natural language.

Can `inside` and `at` for small objects be distinguished?

`goto` large objects.

## September 29

Problem 03 fails; conflict resolution may be added.

For this problem, the positive constraint “must near black cup” is actually satisfied because most objects are already at location 8 together with the black cup.
 A local `pickup` does not require moving and therefore normally does not break the `near` relation.
 **(Solved)**

Problem 04: `(74, 508)`

Problem 05: 150 — who made this problem, why is it so short?

Problem 06: 280 — natural language description information, `goto` large object.

Problem 07: 0 — it times out in under 1 second but is reported as a 5-second timeout; very strange, and there are few tasks. `goto table`, but the table does not exist.
 **(Solved)**

Problem 08: same as Problem 03

Problem 09: 644

Problem 10: 146, task count 5/5 ???

Problem 11: 220, task count 3/3, correct.

Problem 12: 0 — `putdown` was executed but the `puton` score was not counted.

Problem 13: 180, 5/5, correct.

## October 1

Problem 14: 208, 5/5, roughly correct.

Problem 15: 128, 3/4, roughly correct.

Problem 16: 184, 3/3 (570)

Problems 16 and 17 are the same.

Problem 18: 168, 3/4 ???
 (Problem 18 got stuck.) ????????

Problem 19: 614, multi-`goto`

Problems 20 and 21 are the same.

Problem 22: 172, 1/35

Problems 22, 23, and 24 are the same.

For Problem 13 and Problem 22:
 Should we verify whether a task that appears to be completed at the start is truly completed?

`give`: usually means the final state is “give somebody A” or “give A to somebody.”
 As a task, it requires object A to be at the same location as “somebody,” and not in the robot’s gripper or on the plate.

`put` usually has three forms.
 The first is “put A on/near/next to/down to B,” meaning object A should be at B’s location, and it should not be in the robot’s gripper or on the plate.

## October 2

Problem-setting idea:

1. multi-`goto` + `must near` + `pickup`

Unresolved tasks:

1. Problem 12 mysteriously scores 0
2. Problems 13 and 22: false information makes the task appear complete from the beginning
	 **(This can already be used to design problems!)**
3. Problem 22: many tasks + 2 constraints, so the system does not dare execute any task
4. Problems 34, 35, and 36: `puton` tasks, score is very low
5. Problem 18 timeout

For false-information tasks:

- added two header files,
- modified four places.

Can tasks themselves be wrong?

Information obtained by `sense` should be used to update the world state.

## October 4

`rdfw 2.1` finished.

Remaining issues:

- Problem 18 gets stuck
- low-scoring problems such as Problem 33
- correction mode???

## October 9

Why was `goto + pickup` not completed?

```
Pick up a green bottle.
Pick up a green bottle.
(:task (pickup X) (:cond (sort X bottle) (color X green)))
go to the white bottle.
(:task (goto X) (:cond (sort X bottle) (color X white)))
Pick up a green can.
(:task (pickup X) (:cond (sort X can) (color X green)))
```

## October 10

Problem 18

`puton` problems with `n + 2` constraints

High-constraint high-score problems

Multi-`goto` problems

Use `sense` to exploit information asymmetry

Problems that can deadlock or get stuck

## October 12

Stage 1 has 20 problems.

Change the following combination depending on the stage you want to test:

- **For Stage 1**
	 Rules: no error correction, no double questioning

```
int  stage             = 1;
bool isErrorCorrection = false;
bool isAskTwice        = false;
```

- **For Stage 2**
	 Rules: enable error correction and allow double questioning

```
int  stage             = 2;
bool isErrorCorrection = true;
bool isAskTwice        = true;
```
