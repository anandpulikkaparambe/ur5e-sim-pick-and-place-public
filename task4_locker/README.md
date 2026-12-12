# Task 4: two arms and doors

![Task 4](../media/task4_locker.gif)

Each of the four cubes is behind a door with a handle. A second UR5e opens the door, the first one takes the cube out and drops it into the bin, and the second one closes the door again. [Video, 5x speed](../videos/task4_locker.mp4)

## How it works

- The doors turn freely on a hinge. Nothing in the simulation drives them: they only move when the gripper pulls or pushes the handle. They are closed, but not locked.
- The gripper holds the handle and follows its circle around the hinge by 95 degrees, turning along with the door.
- Both arms are planned in one scene, so every path is checked against the other arm. While the gripper holds a door, the swinging door is checked as well.
- Before the arm moves to a handle, the whole way is computed: in, the full circle, and out. Only arm configurations that can do all of it are used.

## What went wrong first

- **One door stopped at 43 degrees.** Its handle came too close to the second arm, which could not fold any further. A search over base positions gave a place from which all four doors open fully.
- **The arms blocked each other.** Each arm now goes back to its start pose while the other one works.

## Result

8 of 8 runs: all four cubes in the bin and all doors closed again, in 325 to 353 s per run. The arms work one after the other, which is the main reason for the long time.

[Back to the overview](../README.md)
