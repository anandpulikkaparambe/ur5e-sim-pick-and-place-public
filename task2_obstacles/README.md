# Task 2: pick and place around obstacles

![Task 2](../media/task2_obstacles.gif)

A wall, two pillars and a block stand between the cube and the bin. [Video](../videos/task2_obstacles.mp4)

## How it works

- The obstacles are added to the planning scene with 2 cm of clearance.
- If the direct path is blocked, two kinds of path are planned: up, across and down above the obstacles, and several sampled paths (OMPL RRTConnect). The shortest is used.
- The obstacles are loose, not fixed to the table. If the arm or the cube touched one, it would move, and the run would count as failed.

## Result

9 of 9 runs put the cube in the bin and no obstacle moved, in 33 to 42 s. Two of the runs had the cube at other positions.

The path is the shortest of the ones tried, not the shortest possible, and it differs from run to run.

[Back to the overview](../README.md) · [Next: from a shelf](../task3_shelf/README.md)
