# Pattern cheat sheet

Every recognition table from the seven sessions, in one page. Two ways to use it:

- **While practising:** read the problem, guess the technique yourself, *then* check the table. Checking first does the hard part for you.
- **Before an interview:** read the right-hand column and try to recall each template from memory. Any technique whose template you cannot recall — reopen that session.

## Arrays, strings, hash maps

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| Find a pair or a complement, unsorted array, original indices needed | Hash map of "what I've seen" | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Counting, duplicates, anagrams, grouping | `Counter`, or a hash map keyed on a normalised form | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Sorted array, find a pair or triple by sum | Two pointers from both ends | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Modify the array in place, O(1) extra space | Two pointers in the same direction | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Palindrome, compare both ends | Two pointers from both ends | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Longest or shortest contiguous run satisfying a condition | Elastic sliding window | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Contiguous run of exactly length k | Fixed sliding window | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Subarray sums with negative numbers, or counting subarrays | Prefix sums plus a hash map | [1](01-arrays-hashing-two-pointers-sliding-window.md) |
| Many sum queries over the same array | Prefix sums | [1](01-arrays-hashing-two-pointers-sliding-window.md) |

"Subarray" and "substring" are contiguous; "subsequence" is not. Sliding windows only apply to the contiguous kind.

## Binary search and stack

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| Sorted array, O(log n) required | Binary search | [2](02-binary-search-and-stack.md) |
| First or last position of a value, insertion point | Boundary search (`first_true`) | [2](02-binary-search-and-stack.md) |
| Rotated sorted array, mountain array, find the peak | Binary search with a custom half-discarding test | [2](02-binary-search-and-stack.md) |
| "Smallest such that...", "largest such that...", checking is easier than finding | Binary search on the answer | [2](02-binary-search-and-stack.md) |
| Brackets, nested tags, open and close pairs | Stack | [2](02-binary-search-and-stack.md) |
| Expression evaluation, undo, directory paths | Stack | [2](02-binary-search-and-stack.md) |
| "Next greater element", "how many days until" | Monotonic stack | [2](02-binary-search-and-stack.md) |
| Largest rectangle in a histogram, trapping rain water | Monotonic stack | [2](02-binary-search-and-stack.md) |

## Linked lists and trees

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| Build a new list, merge two lists, the head may be removed | Dummy node | [3](03-linked-lists-and-trees.md) |
| Reverse a list or a segment, check for a palindrome | Reversal with `prev`, `cur`, `nxt` | [3](03-linked-lists-and-trees.md) |
| Middle node, cycle detection, kth node from the end | Fast and slow pointers | [3](03-linked-lists-and-trees.md) |
| Depth, node count, balanced, diameter | Bottom-up DFS | [3](03-linked-lists-and-trees.md) |
| Root-to-node path sums, a constraint set by ancestors | Top-down DFS, passing a parameter | [3](03-linked-lists-and-trees.md) |
| Level by level, right-side view, minimum depth | BFS by level | [3](03-linked-lists-and-trees.md) |
| BST, kth smallest, validation | Inorder gives a sorted sequence, or pass an allowed range | [3](03-linked-lists-and-trees.md) |
| Two identical trees, symmetric tree | Recurse on two nodes at once | [3](03-linked-lists-and-trees.md) |

## Graphs

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| A grid, count regions, islands, region area | DFS or BFS on the grid | [4](04-graphs.md) |
| Friend circles, provinces, is the network connected | Count connected components, or union-find | [4](04-graphs.md) |
| Fewest steps, shortest transformation from A to B | BFS | [4](04-graphs.md) |
| Spreading over time from several starting points | Multi-source BFS | [4](04-graphs.md) |
| Prerequisites, execution order, dependencies | Topological sort (Kahn) | [4](04-graphs.md) |
| "Can everything be finished" given ordering constraints | Topological sort to detect a cycle | [4](04-graphs.md) |
| Edges added one by one, is this pair connected, redundant edge | Union-find | [4](04-graphs.md) |
| Shortest path, non-negative weights | Dijkstra | [5](05-heaps-intervals-greedy.md) |

Many problems never say "graph". If there are objects and a relation between pairs of them, try treating objects as vertices and the relation as edges.

## Heaps, intervals, greedy

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| kth largest, k largest, k most frequent | Heap of size k | [5](05-heaps-intervals-greedy.md) |
| Repeatedly take the smallest, then push something new | Heap | [5](05-heaps-intervals-greedy.md) |
| Merge k sorted lists, median of a stream | Heap (two heaps for the median) | [5](05-heaps-intervals-greedy.md) |
| Merge intervals, insert an interval, does the schedule conflict | Sort by `start` | [5](05-heaps-intervals-greedy.md) |
| Most non-overlapping intervals, fewest removals, fewest arrows | Sort by `end`, then greedy | [5](05-heaps-intervals-greedy.md) |
| How many meeting rooms at once | Sort by `start`, min-heap of `end` values | [5](05-heaps-intervals-greedy.md) |
| Can you reach the end, fewest jumps | Greedy on the farthest reachable position | [5](05-heaps-intervals-greedy.md) |

## Dynamic programming and backtracking

| Signal in the problem | First technique to consider | Session |
| --- | --- | --- |
| Count the number of ways to do something | DP, summing over branches | [6](06-dynamic-programming.md) |
| Maximum or minimum, and greedy has a counterexample | DP, max or min over branches | [6](06-dynamic-programming.md) |
| Is it reachable, can it be split | DP over a `bool` table | [6](06-dynamic-programming.md) |
| Pick a subset subject to a sum constraint | Knapsack-style DP | [6](06-dynamic-programming.md) |
| You may not pick two adjacent elements | 1D DP, House Robber shape | [6](06-dynamic-programming.md) |
| Subsequence, not necessarily contiguous | DP with an "ending at i" state | [6](06-dynamic-programming.md) |
| Grid, count paths or minimise a sum | 2D DP on a grid | [7](07-dp-2d-backtracking-mock.md) |
| Two strings, find what they share | 2D DP over pairs of prefixes | [7](07-dp-2d-backtracking-mock.md) |
| Turn one string into another in the fewest operations | Edit distance | [7](07-dp-2d-backtracking-mock.md) |
| List all subsets, permutations, combinations | Backtracking | [7](07-dp-2d-backtracking-mock.md) |
| N-queens, Sudoku, colouring | Backtracking with pruning | [7](07-dp-2d-backtracking-mock.md) |
| Find a word in a grid of letters | Backtracking on a grid, remember to undo | [7](07-dp-2d-backtracking-mock.md) |

## The constraints tell you the complexity you need

Rough assumption: about 10⁸ operations per second.

| Maximum n | Complexity the problem expects | Usually |
| --- | --- | --- |
| ≤ 10 | O(n!) | Permutations, exhaustive search |
| ≤ 20 | O(2ⁿ) | Backtracking, bitmask |
| ≤ 100 | O(n³) | Heavy 2D DP, Floyd–Warshall |
| ≤ 1,000 | O(n²) | 2D DP, nested loops |
| ≤ 10⁵ | O(n log n) | Sorting, heap, binary search outside a loop |
| ≤ 10⁶ | O(n) | Single pass, hash map, two pointers |
| up to 10⁹ | O(log n) or a formula | Binary search on the answer, maths |

Read the constraints **before** thinking about the approach. It rules out most wrong directions at no cost.

## The two distinctions you will keep having to make

**Greedy or DP?** State the greedy rule as one sentence, then spend two minutes looking for a counterexample. Find one and it is DP. Find none and sketch an exchange argument; if the argument flows, use greedy. A reasonably reliable secondary signal: if the problem **forbids** something (no two adjacent elements, each item at most once), it is probably DP, because that constraint is exactly what makes the immediate choice affect the future. Details and exercises in the [greedy workshop, session 6](06-dynamic-programming.md).

**Backtracking or DP?** Look at what is being asked: list each solution and it is backtracking; count them, ask for the best value, or ask whether one exists, and it is DP. DP stores the *value* of a subproblem so it never recomputes it, while backtracking has to emit every solution and so cannot collapse them.
