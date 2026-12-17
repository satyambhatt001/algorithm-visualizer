# Algorithm Visualizer

**Live demo: https://satyambhatt001.github.io/algorithm-visualizer/**

An interactive visualizer for sorting and shortest-path algorithms. Step through every operation, watch the pseudocode highlight line by line, and race algorithms against each other on the same input. Built as a revision tool for competitive programming and interviews.

Single HTML file. No build step, no dependencies: open `index.html` in a browser.

## Sorting

Seven algorithms: **bubble, insertion, selection, merge, quick (Lomuto), heap, shell**.

- Play, pause or single-step; adjustable speed and array size (8–200)
- Live counters: comparisons, swaps/writes, progress
- Pseudocode panel highlights the line being executed
- Best/average/worst time, extra space and stability for each algorithm
- Input shapes: random, nearly sorted, reversed, few unique. Try *reversed* to watch Lomuto quicksort hit O(n²).
- **Race**: every algorithm runs on the exact same array, ranked by total operations

## Pathfinding

Six algorithms on a grid: **Dijkstra, A\*, greedy best-first, BFS, DFS, bidirectional BFS**.

- Draw walls and *heavy terrain* (cost 5) by dragging; drag S and E to move start and end
- Four maze generators: recursive division, DFS backtracker, random walls, random terrain
- Optional diagonal moves (octile heuristic for A\*, no corner cutting)
- Live counters: nodes visited, frontier size, path cost
- **Race**: nodes visited and path cost for all six on the current grid. It shows why BFS ignores terrain, why A\* visits far fewer nodes than Dijkstra for the same cost, and why greedy best-first is fast but not optimal.

## How it works

Each algorithm is a JavaScript **generator** that `yield`s one event per operation (compare, swap, write, visit, push to frontier). The UI just pulls events and animates them, so the algorithm code stays readable and close to textbook form. The same generators power the races: run to completion without animation and count events. Dijkstra, A\* and greedy best-first share one binary-heap priority queue.

## Run locally

```bash
git clone https://github.com/satyambhatt001/algorithm-visualizer
open algorithm-visualizer/index.html      # or double-click it
```
