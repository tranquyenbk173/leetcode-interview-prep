# Session 5 — Heaps, intervals and greedy

This document has two parts: a consolidation sitting for sessions 2, 3 and 4 (part 0), then the session-5 material on heaps, intervals and greedy (from part 1 onwards). Finish part 0 before reading the new theory.

## 0. Consolidation sitting before session 5

By now you have done four sessions and almost certainly have unfinished problems. Before moving to new topics, spend one or two sittings of about two hours clearing the backlog and redoing old problems. Below is a split that works; substitute whichever problems you actually owe.

### Sitting A: session 4 problems, plus redos

Do the session-4 problems first, while the graph theory is fresh.

| # | Problem | Purpose | Target time |
| --- | --- | --- | --- |
| 1 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Session 4: DFS on a grid | 30 min |
| 2 | [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Session 4: multi-source BFS | 30 min |
| 3 | [15. 3Sum](https://leetcode.com/problems/3sum/) | Redo without looking at your old code | 15 min |
| 4 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Redo | 15 min |
| 5 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Redo, using the boundary template | 10 min |

### Sitting B: the rest of session 4, plus the stack and linked-list problems

| # | Problem | Purpose | Target time |
| --- | --- | --- | --- |
| 1 | [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Session 4: topological sort | 30 min |
| 2 | [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Session 4: union-find | 30 min |
| 3 | [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Redo | 15 min |
| 4 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Redo | 10 min |
| 5 | [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Extra from session 2 | 20 min |
| 6 | [155. Min Stack](https://leetcode.com/problems/min-stack/) | Extra from session 2 | 20 min |

If you are short of time, the last two of sitting B can be dropped; do not drop the redos.

### When a redo counts as passed

You finish within the target time, without opening your old code or a hint, and pass on the first submit. Note down any problem that does not pass and redo it once more in three days. A problem that passes is done, and you only meet it again in the mixed-topic revision stage.

Hints for the session-4 problems are in part 9 of session 4. Keep the habit of tracing a small input by hand before you hit Run.

## 1. Heaps

A heap (priority queue) is a structure that answers one question quickly: what is the smallest element right now. It supports pushing an element and popping the smallest, each O(log n), and peeking at the smallest in O(1).

Use a heap when you need the smallest (or largest) element **repeatedly**, interleaved with pushing new elements. If you need it once, `min()` is enough; if the data never changes, sorting once is enough.

| Approach | Push | Pop the smallest |
| --- | --- | --- |
| Unsorted list | O(1) | O(n) |
| List kept sorted | O(n) | O(1) |
| Heap | O(log n) | O(log n) |

### heapq in Python

Python has no heap class. The `heapq` module provides functions that operate on an ordinary list, and that list is kept in heap order.

```python
import heapq

h = []
heapq.heappush(h, 5)
heapq.heappush(h, 2)
heapq.heappush(h, 8)

h[0]                      # 2: peek at the smallest without removing it
heapq.heappop(h)          # 2: pop the smallest
heapq.heappop(h)          # 5

nums = [5, 2, 8, 1]
heapq.heapify(nums)       # turn an existing list into a heap, O(n)
```

Three things to remember:

- **Only `h[0]` is meaningful.** A heap list is not fully sorted; `h[1]` is not the second smallest. To walk in order you must `heappop` repeatedly.
- **`heapq` is min-heap only.** For the largest element, push negated values: `heappush(h, -x)`, and negate again on the way out: `-heappop(h)`.
- **Push tuples to carry extra data.** `heappush(h, (dist, node))` orders by `dist` first; on ties it compares `node`. So the second element must be comparable; if it is not, insert a counter in between: `(dist, counter, obj)`.

```python
# a max-heap by negating
h = []
for x in [5, 2, 8]:
    heapq.heappush(h, -x)
largest = -heapq.heappop(h)    # 8
```

## 2. Two heap patterns

### Pattern 1: top-k with a heap of size k

To find the k largest elements out of n, keep a **min-heap holding only k elements**. That sounds backwards, but the reason is: the top of a min-heap is the smallest of the k candidates, i.e. the weakest one, and that is exactly the element to drop when a better candidate arrives.

```python
def k_largest(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)       # drop the smallest of the k + 1 candidates
    return h                       # the k largest, in no particular order
```

Traced on `nums = [3, 1, 5, 2, 4]`, `k = 2`:

| Read x | Heap after pushing | Over k? | Heap at end of step |
| --- | --- | --- | --- |
| 3 | {3} | no | {3} |
| 1 | {1, 3} | no | {1, 3} |
| 5 | {1, 3, 5} | yes, drop 1 | {3, 5} |
| 2 | {2, 3, 5} | yes, drop 2 | {3, 5} |
| 4 | {3, 4, 5} | yes, drop 3 | {4, 5} |

At the end the heap holds the two largest elements, and `h[0]` is the kth largest.

The complexity is O(n log k) time and O(k) space, better than sorting at O(n log n) when k is small relative to n. The rule to remember: **for the k largest use a min-heap, for the k smallest use a max-heap.**

### Pattern 2: always process the smallest next

Many problems have the shape: take the best element available, process it, the processing creates a new element, repeat. The heap holds the set of elements still waiting.

For example, joining sticks together, where joining two sticks costs the sum of their lengths, minimising the total cost. The optimal approach is to always join the two shortest:

```python
def min_cost_to_connect(sticks):
    heapq.heapify(sticks)
    total = 0
    while len(sticks) > 1:
        a = heapq.heappop(sticks)
        b = heapq.heappop(sticks)
        total += a + b
        heapq.heappush(sticks, a + b)   # the new stick rejoins the queue
    return total
```

With `[2, 4, 3]`: join 2 and 3 (cost 5), then 4 and 5 (cost 9), total 14. Sorting once at the start is not enough, because each newly created stick has to be placed back in the right position; that is the heap's job.

This pattern also underlies Dijkstra's algorithm in part 5, and merging k sorted lists.

## 3. Intervals

Interval problems give you a list of `[start, end]` pairs: meetings, time ranges, segments on a line. Almost all of them begin with one step: **sort**. The only question is whether to sort by start or by end.

### The overlap condition

Two intervals `a` and `b` overlap when each one starts before the other ends:

```python
overlap = a[0] <= b[1] and b[0] <= a[1]
```

After sorting by `start`, the condition collapses. The later interval certainly starts no earlier than the one before it, so only one half remains to check: does the later one start before the earlier one ends?

```python
overlap = cur[0] <= prev[1]      # prev comes before cur after sorting by start
```

Whether to use `<=` or `<` depends on the problem: `[1, 3]` and `[3, 5]` touch at 3. Merge-interval problems usually count that as overlapping; meeting-room problems usually do not, because one meeting ends exactly as the other begins. Always check this detail against the problem's own examples.

### Sort by start: merging, inserting, detecting conflicts

For example, checking whether one person can attend every meeting:

```python
def can_attend_all(meetings):
    meetings.sort()                          # sort by start
    for i in range(1, len(meetings)):
        if meetings[i][0] < meetings[i - 1][1]:
            return False                     # starts before the previous ends
    return True
```

Merging overlapping intervals uses the same idea: sort by `start`, keep a result list, and compare each new interval with **the last interval in the result**. If they overlap, extend that last one; if not, append the new one. When extending, the new end is the larger of the two ends, because the new interval may sit entirely inside the old one.

### Sort by end: the most non-overlapping intervals

When the problem asks to "keep as many intervals as possible" or "remove as few as possible" so that nothing overlaps, sort by `end` and always take the earliest-finishing interval that is still valid.

```python
def max_non_overlapping(intervals):
    intervals.sort(key=lambda x: x[1])       # sort by end
    count = 0
    last_end = float("-inf")
    for start, end in intervals:
        if start >= last_end:                # does not touch what we picked
            count += 1
            last_end = end
    return count
```

Why take the earliest finisher: it leaves the most room for everything after it. This is a greedy algorithm, and the argument is spelled out more carefully in part 4.

| Goal | Sort by | Compare against |
| --- | --- | --- |
| Merge overlapping intervals | `start` | The last interval in the result |
| Is there a scheduling conflict | `start` | The immediately preceding interval |
| Most non-overlapping intervals, fewest removals | `end` | The end of the last interval picked |
| How many meeting rooms at once | `start`, plus a min-heap of `end` values | The top of the heap |

## 4. Greedy

A greedy algorithm builds the solution step by step, at each step taking the option that looks best right now and **never going back to revise**. The code is usually very short: a sort, then one loop. The hard part is not the code but knowing whether that greedy choice is correct.

### An example that works

There are children, each needing a cookie of at least their greed factor, and a number of cookies. Each child gets at most one cookie. Maximise the number of satisfied children.

The greedy rule: consider cookies from smallest to largest, and give each cookie to the least demanding child who does not yet have one, if the cookie is big enough for them.

```python
def content_children(greed, cookies):
    greed.sort()
    cookies.sort()
    child = 0
    for size in cookies:
        if child < len(greed) and size >= greed[child]:
            child += 1                 # this child is satisfied
    return child
```

Why it works: a small cookie that is not big enough for the least demanding child is not big enough for anyone, so discarding it loses nothing. And if it is big enough for the least demanding child, giving it to that child is the least wasteful use of it, keeping the larger cookies for the more demanding children.

### An example that fails

Making change with denominations `[1, 3, 4]` for an amount of 6, using the fewest coins. The greedy rule "always take the largest coin that still fits" gives 4 + 1 + 1, i.e. three coins. The correct answer is 3 + 3, just two.

The locally best choice (taking the 4) blocked the globally best solution. This problem needs dynamic programming, which is session 6.

### How to tell whether greedy is correct

There is no general formula, but there are three things to do, in order:

1. **State the greedy rule as one sentence.** For example: "always take the earliest-finishing interval." If you cannot say it concisely, you do not have an algorithm yet.
2. **Try to find a small counterexample.** Try 3–4 elements with close values, with equal values, and with a first choice that looks attractive but leads to a dead end. The coin example above was found exactly this way.
3. **Try an exchange argument.** Suppose there is an optimal solution that does not make the greedy choice at the first step. Show that you can swap its choice for the greedy one without making the result worse. If you can, then some optimal solution always begins with the greedy choice.

Applying step 3 to the interval-selection problem in part 3: take any optimal solution and replace its first interval with the earliest-finishing one. The new interval ends no later than the old one, so it does not touch any of the remaining intervals, and the count is unchanged.

### In an interview

- State the rule and one sentence of justification before you code. The interviewer grades the justification more than the code.
- If you are not sure greedy is correct, say so, try one or two counterexamples out loud, and name DP as your fallback.
- Signs a problem may be greedy: it asks for a maximum or minimum, the data has a natural sort order, and the constraints are large enough that O(n²) will not pass.

## 5. Dijkstra

In session 4, BFS found shortest paths when every edge had the same length. When edges have different weights — travel time between cities, say — you need Dijkstra's algorithm. It is BFS with the plain queue replaced by a min-heap, and it is also a greedy algorithm: always finalise the unfinalised vertex nearest the source.

```python
import heapq
from collections import defaultdict

def dijkstra(edges, src):
    # edges holds triples (u, v, w): a directed edge from u to v of length w
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))

    dist = {}                              # vertex -> finalised shortest distance
    heap = [(0, src)]                      # (distance from src, vertex)
    while heap:
        d, node = heapq.heappop(heap)
        if node in dist:
            continue                       # already finalised by a shorter path
        dist[node] = d
        for nei, w in graph[node]:
            if nei not in dist:
                heapq.heappush(heap, (d + w, nei))
    return dist
```

Traced on the edges `(A, B, 4)`, `(A, C, 1)`, `(C, B, 2)` with source A:

| Step | Popped | Finalised | Heap after this step |
| --- | --- | --- | --- |
| Start |  |  | (0, A) |
| 1 | (0, A) | A = 0 | (1, C), (4, B) |
| 2 | (1, C) | C = 1 | (3, B), (4, B) |
| 3 | (3, B) | B = 3 | (4, B) |
| 4 | (4, B) | skipped, B is final | empty |

The direct edge from A to B has length 4, but the detour through C is only 3. Plain BFS would answer wrongly here, because it counts edges only.

Three things to remember:

- **A vertex can sit in the heap several times** with different distances, like B at step 2. The first time it is popped is the time with the smallest distance; later pops are skipped by the line `if node in dist: continue`. Unlike BFS, here you mark on **pop**, not on push.
- **Only correct with non-negative weights.** With a negative edge, an already-finalised vertex could still be improved later, and the greedy argument breaks.
- **The complexity** is O(E log E), since each edge causes at most one heap push.

| Graph | Find shortest paths with |
| --- | --- |
| Unweighted, or all edges of equal length | BFS |
| Non-negative weights | Dijkstra |
| Negative weights present | Bellman-Ford, rare in interviews |

## 6. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| kth largest, k largest, k most frequent | Heap of size k |
| Repeatedly take the smallest or largest, then push something new | Heap |
| Merge k sorted lists, median of a stream | Heap (two heaps for the median) |
| Merge intervals, insert an interval, does the schedule conflict | Sort by `start` |
| Most non-overlapping intervals, fewest removals, fewest arrows | Sort by `end`, then greedy |
| How many meeting rooms at once | Sort by `start`, min-heap of `end` values |
| Can you reach the end, fewest jumps on an array | Greedy on the farthest reachable position |
| Shortest path, non-negative edge weights | Dijkstra |
| Maximum or minimum, and greedy has a counterexample | Dynamic programming, session 6 |

## 7. Practice problems

Four main problems. Hints are in part 9.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Heap of size k | O(n log k) |
| 2 | [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Intervals, sort by `start` | O(n log n) |
| 3 | [55. Jump Game](https://leetcode.com/problems/jump-game/) | Medium | Greedy | O(n) |
| 4 | [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Medium | Intervals, sort by `end`, greedy | O(n log n) |

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Hash map plus a heap of size k |
| [57. Insert Interval](https://leetcode.com/problems/insert-interval/) | Medium | Intervals |
| [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium | Greedy |
| [134. Gas Station](https://leetcode.com/problems/gas-station/) | Medium | Greedy, needs an argument |
| [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra |
| [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Two heaps |

For the two greedy problems (55 and 452), write out one sentence stating the greedy rule and one sentence saying why it is correct, as described in part 4. Write both before you code: the argument matters as much as the code.

## 8. End-of-session self-check

- [ ] When do you use a heap instead of sorting once?
- [ ] Why does finding the k largest elements use a min-heap?
- [ ] How do you get a max-heap out of `heapq`?
- [ ] After sorting by `start`, why is it enough to compare each interval with the one immediately before it?
- [ ] Which problems sort by `start`, and which by `end`?
- [ ] Give an example where greedy returns a wrong answer.
- [ ] In what two ways does Dijkstra differ from BFS, and why does it fail on negative edges?
- [ ] Rewrite from memory: `k_largest`, `max_non_overlapping` and `dijkstra`.

## 9. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**215. Kth Largest Element in an Array**

- Tier 1: this is pattern 1 from part 2. After the whole pass, where in the heap is the kth largest element?
- Tier 2: keep a min-heap of size k as in `k_largest`, and return `h[0]` at the end.

**56. Merge Intervals**

- Tier 1: sort by `start`. Each new interval needs comparing with which single interval?
- Tier 2: keep a result list. If the result is non-empty and `cur[0] <= res[-1][1]`, set `res[-1][1] = max(res[-1][1], cur[1])`; otherwise append `cur`. Do not forget the `max`: try it with `[1, 10]` and `[2, 3]`.

**55. Jump Game**

- Tier 1: you do not need to know which route to take. You only need to track one number while scanning left to right; what is that number?
- Tier 2: keep `farthest`, the furthest index reachable. At each `i`, if `i > farthest` then `i` is unreachable, return `False`; otherwise update `farthest = max(farthest, i + nums[i])`. Finishing the scan means `True`.

**452. Minimum Number of Arrows to Burst Balloons**

- Tier 1: consider the earliest-finishing balloon. Where should you fire an arrow so that it certainly bursts that one and bursts as many others as possible?
- Tier 2: sort by `end`. Track the position of the most recent arrow. For each balloon, if its `start` is beyond that position you need a new arrow, fired at this balloon's `end`. Two balloons touching at a single point can still be burst together, so the comparison is `>`, not `>=`.

**Extra problems, tier 1 only**

- 347: count with `Counter`, then use a heap of size k over `(frequency, value)` pairs.
- 57: split into three phases: intervals entirely before the new one, overlapping intervals (merged into the new one), intervals entirely after.
- 45: treat it as BFS by level over the array: track the end of the current level and the farthest reachable index; when you reach the end of a level, increment the step count.
- 134: if total gas is at least total cost, an answer certainly exists. When the tank goes negative at station i, no station from the current start up to i can be the answer.
- 743: run `dijkstra` from the source; the answer is the largest distance, or -1 if some vertex is unreachable.
- 295: keep two heaps, a max-heap for the lower half and a min-heap for the upper half, with their sizes never differing by more than 1.
