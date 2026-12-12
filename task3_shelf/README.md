# Task 3: pick from a shelf

![Task 3](../media/task3_shelf.gif)

Four coloured cubes lie in the racks of a storage shelf beside the table, at 0.90, 1.20 and 1.50 m. The robot takes them out one by one and drops them into the bin. [Video, 3x speed](../videos/task3_shelf.mp4)

## How it works

There is a rack above every cube, so the gripper cannot come from the top. It goes in from the front:

1. Move in front of the cube, in an arm configuration from which the way in is free.
2. Straight in, close, 2 cm up, straight out.
3. Carry the cube to its own corner of the bin and let go.

All parts of the shelf and the cubes still on it are obstacles for the planner.

## What went wrong first

- **A cube shot 2 m through the shelf.** The fingers were told to close far beyond the cube's width. Closing to just under it fixed this.
- **The arm got stuck once.** The table in the planner was 5 cm lower than the real one, and paths were only checked at points up to 9 cm apart. Both were corrected.

## Result

10 of 10 runs put all four cubes in the bin (40 cubes), in 89 to 103 s per run.

[Back to the overview](../README.md) · [Next: two arms and doors](../task4_locker/README.md)
