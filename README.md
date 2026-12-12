# UR5e pick and place in simulation

A UR5e with a Robotiq 2F-140 gripper picks cubes and drops them into a bin, in Gazebo with ROS 2 and MoveIt 2. It starts with one cube on a table and ends with two arms that work together: one opens the doors of a shelf, the other takes the cubes out. Each step is its own task, with its own page:

| # | Task | What it shows | Result |
|---|---|---|---|
| 1 | [Direct pick and place](task1_direct/README.md) | Short arm paths: nearest inverse kinematics solution, straight lines at the cube | 9 of 9 runs |
| 2 | [Around obstacles](task2_obstacles/README.md) | Going over or around a wall, pillars and a block | 9 of 9 runs, nothing touched |
| 3 | [From a shelf](task3_shelf/README.md) | Reaching horizontally into a storage rack, four cubes in a row | 10 of 10 runs, 40 cubes |
| 4 | [Two arms and doors](task4_locker/README.md) | A second arm pulls each door open by its handle and closes it again | 8 of 8 runs, 32 cubes |

| Task 1 | Task 2 |
|---|---|
| ![Task 1](media/task1_direct.gif) | ![Task 2](media/task2_obstacles.gif) |
| **Task 3** | **Task 4** |
| ![Task 3](media/task3_shelf.gif) | ![Task 4](media/task4_locker.gif) |

The animations run at 2x (tasks 1 and 2), 6x (task 3) and 10x speed (task 4). Videos: [Task 1](videos/task1_direct.mp4) · [Task 2](videos/task2_obstacles.mp4) · [Task 3 (3x speed)](videos/task3_shelf.mp4) · [Task 4 (5x speed)](videos/task4_locker.mp4)

## How it works

1. **Where is the cube?** The position comes from Gazebo (ground truth). There is no camera in these tasks.
2. **Which arm pose?** Inverse kinematics gives several joint configurations for the same gripper position. The one that needs the least joint motion is tried first.
3. **Which path?** A direct move if it is free. Otherwise a path over the obstacle and several sampled paths (OMPL) are planned, and the shortest is used.
4. **Is it free?** The whole path is checked in small steps against the table, the bin, the obstacles and the shelf, including the cube in the gripper.
5. **Did it work?** The final cube position is read from Gazebo. A run only counts if the cube is really inside the bin.

## What I learned

- A planner that only gets a gripper position may pick any arm configuration. Going down 5 cm to the cube turned the joints by 8.4 rad, until the nearest configuration was chosen first.
- A check at the points of a path is not a check of the path: in a fast move they can be 9 cm apart.
- "Closed" is not a good gripper command in simulation: closing far beyond the cube's width pressed the fingers into it, and the physics engine shot the cube away.
- Where a robot stands decides what it can do. One door could only be opened by 43 degrees until a search over base positions gave a place from which all four handles can be followed.
- Repeating runs matters. The shelf task passed five full runs before one failed and showed two gaps in the collision model.

## Next

- Find the cubes with a camera instead of using ground truth.
- Sort the colours into separate bins.
- Let the two arms move at the same time.

## Tech

ROS 2 Humble · MoveIt 2 (Pilz, OMPL) · Ignition Gazebo Fortress · ros2_control · Python · Docker · Universal Robots UR5e · Robotiq 2F-140

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
