# Task 1: direct pick and place

![Task 1](../media/task1_direct.gif)

The arm picks the red cube from the table and drops it into the bin. [Video](../videos/task1_direct.mp4)

## The problem

In the first version the arm turned and folded for no visible reason. The planner only got the position of the gripper. The arm can reach one position in many joint configurations, and the planner took a random one and its first path to it.

## The solution

- All reachable configurations are sorted by how far the joints have to turn, and the nearest comes first.
- The arm moves there directly. Lowering and lifting are straight vertical lines.
- It starts from wherever it is, without going to a home pose first.

| | First version (1 run) | This version (9 runs) |
|---|---|---|
| Total joint path | 34 rad | 3.1 to 5.3 rad |
| Time | about 2 min | 16 to 18 s |
| Cube in the bin | yes | 9 of 9 |

Three of the nine runs had the cube at other positions on the table.

[Back to the overview](../README.md) · [Next: around obstacles](../task2_obstacles/README.md)
