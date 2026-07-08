# DSA for Data Engineering — Roadmap

Goal: master the ~20% of DSA that covers ~80% of what shows up in Data Engineering
interviews at top companies. Each phase is designed to fit in ~2 hours, theory +
practice side-by-side in a Jupyter notebook. Python only, standard library.

De-prioritized (touched only if time permits, no dedicated phase): heavy Dynamic
Programming, backtracking/permutations, tries, segment trees/Fenwick trees, bit
manipulation.

## Phases

- [ ] **Phase 0 — Complexity Foundations**
  Big-O, time/space tradeoffs, analyzing loops & recursion.
  Notebook: `time_complexity_basics.ipynb`

- [ ] **Phase 1 — Arrays & Strings**
  Traversal patterns, in-place ops, prefix sums.

- [ ] **Phase 2 — Hashing**
  HashMap/HashSet, frequency counters, grouping/dedup (`dict`, `set`, `Counter`, `defaultdict`).

- [ ] **Phase 3 — Two Pointers & Sliding Window**
  Fixed/variable window, fast-slow pointers.

- [ ] **Phase 4 — Recursion Basics**
  Base cases, call stack, simple tree/array recursion.

- [ ] **Phase 5 — Sorting & Binary Search**
  Merge sort (deep dive — maps to external/distributed sorting), quicksort (concept),
  binary search variants (`bisect`).

- [ ] **Phase 6 — Stacks & Queues**
  Stack ops, monotonic stack, queue/deque (`collections.deque`).

- [ ] **Phase 7 — Linked Lists** (light)
  Traversal, reversal, fast-slow pointer.

- [ ] **Phase 8 — Trees**
  DFS/BFS traversal, BST basics.

- [ ] **Phase 9 — Heaps / Priority Queues**
  Min/max heap (`heapq`), Top-K pattern, K-way merge.

- [ ] **Phase 10 — Graphs I**
  Representation (adjacency list), BFS/DFS.

- [ ] **Phase 11 — Graphs II**
  Topological sort, cycle detection, Union-Find — maps to DAG scheduling (Airflow).

- [ ] **Phase 12 — Capstone: Pattern Integration**
  Mixed problems combining hashing + sorting + graphs, mock DE-style interview questions.

## Notes
- Format per phase: theory inline in notebook cells, followed immediately by
  runnable code and 2-4 practice problems framed around realistic DE scenarios
  (dedup a log stream, detect cycles in a task DAG, top-K frequent error codes, etc).
