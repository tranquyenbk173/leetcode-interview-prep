# Session 4 — Graphs (DFS, BFS, topological sort, union-find)

This session covers four graph tools: DFS, BFS, topological sort and union-find. A graph is a tree with the restrictions lifted: a node may have many neighbours, there may be cycles, and the whole thing may be disconnected. Read the theory today; the practice problems in part 7 are for the next sitting.

## 1. Graph basics

A graph consists of vertices (nodes) and edges joining them. Edges may be undirected (traversable both ways) or directed (one way).

### Representation

Problems usually give you an edge list, and the first thing you do is almost always convert it into an adjacency list: for each vertex, store its neighbours.

```python
from collections import defaultdict

# n vertices numbered 0..n-1, edges = [[0, 1], [0, 2], [3, 4]]
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)        # drop this line if the edge is directed u -> v
```

For that example, `graph` is `{0: [1, 2], 1: [0], 2: [0], 3: [4], 4: [3]}`. This graph has two connected components: `{0, 1, 2}` and `{3, 4}`.

### A grid is an implicit graph

Many problems hand you a two-dimensional grid. Each cell is a vertex, and two cells adjacent in one of the four directions have an edge. You do not build an adjacency list; you just need a loop that generates the neighbours:

```python
rows, cols = len(grid), len(grid[0])
for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols:
        ...                   # (nr, nc) is a valid neighbour
```

### The visited set

This is the biggest difference from trees. A tree has no cycles, so recursion terminates by itself. A graph has cycles, so without remembering the vertices you have visited you will go round forever. Every graph traversal needs a `visited` set, and the rule is to **mark a vertex as you push it into the queue, not when you pop it**. Marking late lets the same vertex be queued several times.

DFS and BFS are O(V + E), where V is the number of vertices and E the number of edges. On a grid that is O(rows × cols).

## 2. DFS on a graph

DFS on a graph is DFS on a tree plus a `visited` set. Use it for connectivity questions: can B be reached from A, how many separate groups are there, how large is a region.

```python
def dfs(node, graph, visited):
    visited.add(node)
    for nei in graph[node]:
        if nei not in visited:
            dfs(nei, graph, visited)
```

After calling `dfs(s, ...)`, `visited` contains exactly the vertices reachable from `s`.

### Counting connected components

Try starting a DFS from every vertex. Each time you meet an unvisited vertex you have found a new component, and the DFS from it marks the whole component.

```python
def count_components(n, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node):
        visited.add(node)
        for nei in graph[node]:
            if nei not in visited:
                dfs(nei)

    count = 0
    for node in range(n):
        if node not in visited:
            count += 1
            dfs(node)
    return count
```

The outer `for node in range(n)` is the part people forget: one DFS covers only one component, so a disconnected graph needs this loop to avoid missing any.

### DFS on a grid

For example, computing the size of the land region (adjacent cells with value 1) containing cell `(r, c)`:

```python
def region_size(grid, r, c, visited):
    rows, cols = len(grid), len(grid[0])
    if not (0 <= r < rows and 0 <= c < cols):
        return 0                       # outside the grid
    if grid[r][c] != 1 or (r, c) in visited:
        return 0                       # not land, or already visited
    visited.add((r, c))
    size = 1
    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
        size += region_size(grid, r + dr, c + dc, visited)
    return size
```

This style checks the conditions at the top of the function rather than before each call, which keeps the code shorter. The order of checks matters: you must be sure `(r, c)` is inside the grid before reading `grid[r][c]`.

Two practical notes:

- Many solutions mark cells as visited by writing into the grid itself, turning 1 into 0. That saves memory but destroys the input; in an interview, ask first whether modifying the input is allowed.
- Recursion on a large grid can go very deep. If you hit `RecursionError`, switch to the BFS in part 3, or to DFS with an explicit stack: replace the `deque` with a list and `popleft()` with `pop()`.

## 3. BFS on a graph

BFS visits vertices in order of increasing distance from the start: first everything one step away, then two steps, and so on. As a result, **the first time BFS reaches a vertex is along a shortest path to it**, counted in edges. This is the single but very important reason to choose BFS over DFS.

It only holds when every edge has the same length. Edges with differing weights need Dijkstra's algorithm, which comes in the heap session.

```python
from collections import deque

def shortest_path(graph, start, target):
    visited = {start}
    queue = deque([(start, 0)])            # (vertex, distance from start)
    while queue:
        node, dist = queue.popleft()
        if node == target:
            return dist
        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)           # mark on push, not on pop
                queue.append((nei, dist + 1))
    return -1                              # unreachable
```

Compared with BFS on a tree in session 3, the only addition is the `visited` set. There are two ways to track the distance: carry it in the queue as above, or process level by level with `for _ in range(len(queue))` as in session 3 and increment a counter after each level.

### Multi-source BFS

When several starting points act at once — fire spreading from several cells, or the distance to the nearest gate — push **all** the sources into the queue at the start with distance 0, then run ordinary BFS. The result is each cell's distance to its nearest source.

```python
queue = deque()
visited = set()
for r in range(rows):
    for c in range(cols):
        if is_source(grid[r][c]):
            queue.append((r, c, 0))
            visited.add((r, c))
# then the BFS while loop as above
```

Running a separate BFS from each source gives the right answer but costs as many times more as there are sources. One multi-source BFS is still O(rows × cols).

### Choosing DFS or BFS

| What the problem asks | Choose |
| --- | --- |
| Is it reachable, count regions, region area | Either; recursive DFS is shorter |
| Fewest steps, shortest path, spreading time | BFS |
| Spreading simultaneously from several points | Multi-source BFS |
| List every path, detect a cycle in a directed graph | DFS |

## 4. Topological sort

A topological sort arranges the vertices of a directed graph in a line so that every edge points left to right. It answers "in what order do I do these tasks when some must finish before others": course prerequisites, build order, package dependencies.

Such an order exists only when the graph has **no cycle**. If A needs B, B needs C and C needs A, nothing can start. So the same algorithm both finds the order and detects a cycle.

### Kahn's algorithm

The idea matches how you would plan your own timetable: any course with no outstanding prerequisites can be taken now; once taken, every course depending on it has one fewer condition left.

The concept you need is a vertex's **in-degree**: the number of edges coming into it, that is, the number of conditions still outstanding.

```python
from collections import defaultdict, deque

def topo_order(n, edges):
    # edges holds pairs (a, b) meaning a must come before b
    graph = defaultdict(list)
    indegree = [0] * n
    for a, b in edges:
        graph[a].append(b)
        indegree[b] += 1

    queue = deque(i for i in range(n) if indegree[i] == 0)
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for nei in graph[node]:
            indegree[nei] -= 1             # node is done, nei loses a condition
            if indegree[nei] == 0:
                queue.append(nei)

    return order if len(order) == n else []    # missing vertices means a cycle
```

Traced on 4 vertices with edges `(0,1)`, `(0,2)`, `(1,3)`, `(2,3)`:

| Step | Popped | `order` | In-degrees of 0, 1, 2, 3 | Queue after this step |
| --- | --- | --- | --- | --- |
| Start |  | \[\] | 0, 1, 1, 2 | \[0\] |
| 1 | 0 | \[0\] | 0, 0, 0, 2 | \[1, 2\] |
| 2 | 1 | \[0, 1\] | 0, 0, 0, 1 | \[2\] |
| 3 | 2 | \[0, 1, 2\] | 0, 0, 0, 0 | \[3\] |
| 4 | 3 | \[0, 1, 2, 3\] | 0, 0, 0, 0 | \[\] |

Why `len(order) < n` means there is a cycle: vertices on a cycle wait on each other forever, their in-degrees never reach 0, so they never enter the queue.

Three common mistakes:

- **Edge direction.** Read carefully whether the pair `[a, b]` means a before b or b before a. Course Schedule gives `[a, b]` meaning "to take a you must take b first", so the edge runs from b to a.
- **No `visited` set is needed.** Each vertex enters the queue exactly once, at the moment its in-degree hits 0.
- **The order is not unique.** In the example above, `[0, 2, 1, 3]` is equally valid.

The complexity is O(V + E).

## 5. Union-find

Union-find (also called disjoint set union) maintains disjoint groups and makes two operations fast: merging two groups, and asking whether two elements are in the same group. Use it when edges arrive one at a time and you only care who is connected to whom, not about the actual path.

### The idea

Each group is a tree, and the root of the tree represents the group. Each element stores its `parent`; a root is an element whose `parent` is itself.

- `find(x)`: follow `parent` up to the root. Two elements are in the same group exactly when they have the same root.
- `union(x, y)`: find both roots, then point one root at the other.

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))       # initially every element is its own group
        self.size = [1] * n
        self.count = n                     # current number of groups

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # path compression
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                   # already together; this edge makes a cycle
        if self.size[rx] < self.size[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx               # attach the smaller tree to the larger
        self.size[rx] += self.size[ry]
        self.count -= 1
        return True
```

Traced on 5 elements with `union(0, 1)`, `union(3, 4)`, `union(1, 4)` in turn:

| Operation | `parent` | Groups |
| --- | --- | --- |
| Start | \[0, 1, 2, 3, 4\] | 5 |
| `union(0, 1)` | \[0, 0, 2, 3, 4\] | 4 |
| `union(3, 4)` | \[0, 0, 2, 3, 3\] | 3 |
| `union(1, 4)` | \[0, 0, 2, 0, 3\] | 2 |

In the last operation, the root of 1 is 0 and the root of 4 is 3, so root 3 is attached to root 0. Element 4 still points at 3, but `find(4)` walks 4 → 3 → 0 and returns 0. The result is two groups: `{0, 1, 3, 4}` and `{2}`.

### The two optimisations in the template

- **Path compression:** as `find` walks up, point each element at its grandparent, so the tree keeps getting shallower.
- **Union by size:** always attach the smaller tree to the larger, so the tree never grows taller than it needs to.

With both, each operation is near-O(1). In an interview, "effectively constant" is enough.

### When to use union-find instead of DFS

| Situation | Use |
| --- | --- |
| The whole graph is given, asked once for the number of groups or connectivity | DFS or BFS; shorter code |
| Edges arrive one at a time, interleaved with "are these two connected yet" | Union-find |
| Find the redundant edge that creates a cycle in an undirected graph | Union-find: the edge whose `union` returns `False` |
| Merge groups by an equivalence relation, e.g. accounts sharing an email | Union-find |

The `True`/`False` return of `union` and the `count` field are the two things you use most: one detects cycles, the other gives the number of connected components.

## 6. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| A grid, count regions, islands, region area | DFS or BFS on the grid |
| Friend circles, provinces, is the network connected | Count connected components with DFS, or union-find |
| Fewest steps, shortest transformation from A to B | BFS |
| Spreading over time from several points, distance to the nearest point | Multi-source BFS |
| Prerequisites, execution order, dependencies | Topological sort (Kahn) |
| "Can everything be finished" given ordering constraints | Topological sort to detect a cycle |
| Edges added one by one, is this pair connected, redundant edge | Union-find |
| Clone a graph, traverse without looping forever | A hash map from old node to new node, doubling as `visited` |

Many problems never say "graph". If there are objects and a relation between pairs of them, try treating objects as vertices and the relation as edges — for example words differing by exactly one character, or the states of a combination lock.

## 7. Practice problems

Four main problems, one per tool. Hints are in part 9.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS on a grid | O(rows × cols) |
| 2 | [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | Multi-source BFS | O(rows × cols) |
| 3 | [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological sort | O(V + E) |
| 4 | [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Medium | Union-find | O(n²), since the input is a matrix |

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [133. Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium | DFS with a hash map |
| [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topological sort returning the order |
| [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | Medium | DFS on a grid, starting from the border |
| [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium | Union-find for cycle detection |
| [127. Word Ladder](https://leetcode.com/problems/word-ladder/) | Hard | BFS on an implicit graph |

For problem 547, use union-find to practise the template even though DFS also solves it. Retype the `UnionFind` class from memory rather than copying it from part 5.

## 8. End-of-session self-check

- [ ] Why does graph traversal need a `visited` set when tree traversal does not?
- [ ] Why must you mark `visited` on push rather than on pop?
- [ ] Why does BFS give a shortest path, and under what condition does that stop being true?
- [ ] How does multi-source BFS differ from running a separate BFS from each source?
- [ ] In Kahn's algorithm, why does `len(order) < n` mean there is a cycle?
- [ ] When does `union` return `False`, and what is that used for?
- [ ] Rewrite from memory: the four-neighbour loop on a grid, Kahn's algorithm, and the `UnionFind` class.

## 9. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**200. Number of Islands**

- Tier 1: each island is a connected component on the grid. Which template in part 2 counts connected components?
- Tier 2: scan every cell; on an unvisited land cell, increment the counter and run a DFS from it to mark the whole island. Note the grid holds the characters `"1"` and `"0"`, not numbers.

**994. Rotting Oranges**

- Tier 1: every rotten orange spreads at the same time, and the question asks for a number of minutes. Which technique in part 3 describes that?
- Tier 2: push every rotten orange into the queue and count the fresh ones. Run BFS level by level, one level per minute; a fresh orange that is reached becomes rotten and decrements the count. If any fresh orange remains at the end, return -1. Watch two cases: no fresh oranges at all to begin with, and not counting one extra minute on the final level.

**207. Course Schedule**

- Tier 1: being able to take every course is equivalent to what property of the dependency graph?
- Tier 2: use Kahn's algorithm and count how many courses leave the queue; if it equals `numCourses`, return `True`. For a pair `[a, b]`, the edge runs from `b` to `a`.

**547. Number of Provinces**

- Tier 1: the input is an adjacency matrix rather than an edge list. The problem asks for the number of connected components.
- Tier 2: create `UnionFind(n)`; for every pair `i < j` with `isConnected[i][j] == 1`, call `union(i, j)`; return `count`.

**Extra problems, tier 1 only**

- 133: keep a dict from original node to its copy; that dict is also your `visited` set.
- 210: this is exactly `topo_order` from part 4; mind the edge direction.
- 130: instead of finding the surrounded regions, find the ones that are **not** surrounded: start a DFS from every `O` on the border.
- 684: call `union` on each edge in order; the first edge that returns `False` is the answer.
- 127: each word is a vertex, two words differing by exactly one character have an edge; BFS from the start word to the target word.
