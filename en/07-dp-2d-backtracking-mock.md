# Session 7 — 2D DP, backtracking and the mock interview

The last of the seven sessions. It extends DP to two dimensions, adds backtracking, and ends with a timed mock interview in part 6.

## 0. Warm-up

Two new greedy problems, 15 minutes each. Write one sentence stating the greedy rule on paper before you code:

| Problem | Difficulty | Technique |
| --- | --- | --- |
| [134. Gas Station](https://leetcode.com/problems/gas-station/) | Medium | Greedy — this is exercise F from part 8 of session 6 |
| [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium | Greedy on reach, following on from problem 55 |

Problem 134 is the full version of exercise F: the station with the largest `gas[i] - cost[i]` is not the answer, so the correct rule has to rest on a running total over the whole circuit rather than on a single station. Problem 45 is problem 55 but asking for the fewest jumps instead of whether the end is reachable: still one `for` loop, but you must track both ends of the current reach rather than one.

Redo list, 10–15 minutes each, without looking at your old code: [33](https://leetcode.com/problems/search-in-rotated-sorted-array/), [15](https://leetcode.com/problems/3sum/), [994](https://leetcode.com/problems/rotting-oranges/), [35](https://leetcode.com/problems/search-insert-position/), [153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/).

From this session on, the redo list matters more than new problems. A problem counts as learned only when you can rewrite it a few days later with no hints.

## 1. 2D DP on a grid

The state needs two indices because a position on a grid has two coordinates. Otherwise the thinking is no different from 1D DP: it is still the two questions from part 2 of session 6.

### Counting paths

From the top-left corner to the bottom-right, each step going only down or right, with some cells blocked. How many paths are there?

State: `dp[r][c]` is the number of paths from the corner to cell `(r, c)`.

Last choice: the final step into `(r, c)` came from above or from the left; those two groups are disjoint, so you add them:

```latex
dp[r][c] = dp[r-1][c] + dp[r][c-1]
```

Since each row needs only the row directly above, you can use a one-dimensional array and overwrite it left to right:

```python
def unique_paths(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [0] * cols
    dp[0] = 1 if grid[0][0] == 0 else 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                dp[c] = 0                  # blocked cell: no path goes through it
            elif c > 0:
                dp[c] += dp[c-1]           # old dp[c] is "from above", dp[c-1] is "from the left"
    return dp[-1]
```

Verified by running it: a 3×3 grid with an obstacle in the middle gives 2, a 2×2 grid with one obstacle gives 1, and a blocked starting cell gives 0.

How to read the line `dp[c] += dp[c-1]`: at that moment `dp[c]` still holds the previous row's value (the cell above), while `dp[c-1]` has already been updated for this row (the cell to the left). That is the two-dimensional recurrence, written compactly.

### Minimum path sum

The problem ([LeetCode 64](https://leetcode.com/problems/minimum-path-sum/)): given a grid of non-negative numbers, walk from the top-left cell to the bottom-right one, moving only down or right, minimising the sum of the numbers along the path. For `[[1,3,1],[1,5,1],[4,2,1]]` the answer is 7, along 1 → 3 → 1 → 1 → 1 (two steps right, then two steps down).

Same template, with `+` replaced by `min` and the current cell's value added:

```python
def min_path_sum(grid):
    rows, cols = len(grid), len(grid[0])
    dp = [float("inf")] * cols
    dp[0] = 0
    for r in range(rows):
        dp[0] += grid[r][0]                       # the first column is only reachable from above
        for c in range(1, cols):
            dp[c] = min(dp[c], dp[c-1]) + grid[r][c]
    return dp[-1]
```

Verified by running it: `[[1,3,1],[1,5,1],[4,2,1]]` gives 7, `[[1,2,3],[4,5,6]]` gives 12.

### Three common mistakes

- **The first row and first column.** They do not have both incoming directions, so they need special handling or a condition like the one above.
- **The iteration order.** `dp[r][c]` needs `dp[r-1][c]` and `dp[r][c-1]`, so iterate rows top to bottom and columns left to right.
- **The initial values.** Counting problems use 0 with the start cell at 1; minimisation problems use infinity. Mixing these two up is a silent bug.

Complexity for both: O(rows × cols) time, O(cols) space after the one-dimensional squeeze. In an interview, write the two-dimensional table first because it is easier to check, then offer the squeeze as an improvement.

## 2. 2D DP on two strings

When a problem involves **two** sequences or strings, the state is usually a pair of prefixes: `dp[i][j]` computed over the first `i` characters of the first string and the first `j` of the second. Recognising this shape solves a whole family of problems.

### Longest common subsequence (LCS)

The problem ([LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence/)): given two strings, find the length of their longest common subsequence. A subsequence is what you get by deleting some characters without reordering the rest, so it need not be contiguous. For `"abcde"` and `"ace"` the longest common subsequence is `"ace"`, of length 3.

Last choice: look at the two final characters `a[i-1]` and `b[j-1]`.

- Equal: add them to the common subsequence, then step back on **both**.
- Different: at least one of the two characters goes unused, so try stepping back on each side and take the better result.

```python
def lcs(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[n][m]
```

Verified by running it: `"abcde"` and `"ace"` give 3, two identical strings give 3, and two strings sharing no character give 0.

### Edit distance

The problem ([LeetCode 72](https://leetcode.com/problems/edit-distance/)): given two strings, how few operations are needed to turn the first into the second, where an operation inserts, deletes or replaces a single character. Turning `"horse"` into `"ros"` takes 3: replace `h` with `r` giving `rorse`, delete the middle `r` giving `rose`, delete `e` giving `ros`.

Same template, but the last choice has three operations instead of two, and this is the table worth memorising:

| Operation | Consumes from string 1 | Consumes from string 2 | Formula | Meaning |
| --- | --- | --- | --- | --- |
| Delete a character of string 1 | 1 character | none | `dp[i-1][j] + 1` | Drop `a[i-1]` |
| Insert a character into string 1 | none | 1 character | `dp[i][j-1] + 1` | Add `b[j-1]` |
| Replace a character | 1 character | 1 character | `dp[i-1][j-1] + 1` | Change `a[i-1]` into `b[j-1]` |

The rule behind all three rows: whichever side an operation consumes a character from is the side whose index goes down. Inserting takes no character from string 1, so `i` stays put — that is why it gives `dp[i][j-1]` rather than `dp[i-1][j-1]`.

If the two final characters already match, no operation is needed: `dp[i][j] = dp[i-1][j-1]`.

```python
def edit(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = i              # delete all i characters
    for j in range(m + 1):
        dp[0][j] = j              # insert all j characters
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[n][m]
```

Verified by running it: `"horse"` to `"ros"` gives 3, `"intention"` to `"execution"` gives 5, and the empty string to `"abc"` gives 3.

### Three things this whole family shares

- **The table is (n+1) × (m+1)**, not n × m. Row 0 and column 0 correspond to an empty string, and they are the base cases.
- **The off-by-one.** `dp[i][j]` talks about the first `i` characters, so the `i`th character is `a[i-1]`. This is the most common bug in this family.
- **Complexity O(n × m)** in both time and space. It can be squeezed to O(min(n, m)) space because each row needs only the previous one — but only mention that if asked: once squeezed, you can no longer reconstruct the actual solution.

## 3. Backtracking

Backtracking is a systematic walk over the entire solution space: build a solution incrementally, go deep down one branch, then **undo the step you just took** to try another branch.

Use it when the problem asks you to **enumerate** rather than count or optimise: "list all subsets", "list all permutations", "find all the ways". The number of results is exponential, so the constraints are always small, usually n ≤ 20.

### The template and three questions

```python
def backtrack(state):
    if the state is a complete solution:
        res.append(path[:])          # copy; do not append path itself
        return
    for each valid choice:
        path.append(choice)          # choose
        backtrack(new state)         # go deeper
        path.pop()                   # undo
```

Three questions to answer before writing it:

1. **When is a `path` a complete solution?**
2. **At each step, which choices are valid?**
3. **What does undoing have to restore?** Everything you modified before recursing must be restored.

### Subsets

The problem ([LeetCode 78](https://leetcode.com/problems/subsets/)): given an array of distinct integers, list every subset of it, the empty set and the whole array included. An array of n elements has 2ⁿ subsets, so `[1,2,3]` gives 8 results. The order they come in does not matter.

```python
def subsets(nums):
    res, path = [], []
    def bt(start):
        res.append(path[:])              # every path is a valid subset
        for i in range(start, len(nums)):
            path.append(nums[i])
            bt(i + 1)                    # i + 1: do not reuse a chosen element
            path.pop()
    bt(0)
    return res
```

On `[1,2,3]` it produces 8 subsets, beginning with the empty set.

The `start` parameter is what prevents duplicates: it forces the chosen elements to follow increasing index order, so `[1,2]` appears once rather than alongside `[2,1]`.

### Permutations

The problem ([LeetCode 46](https://leetcode.com/problems/permutations/)): given an array of distinct integers, list every way of reordering all of its elements. An array of n elements has n! permutations, so `[1,2,3]` gives 6 results.

These differ from subsets in that order matters, so instead of `start` you use a flag array `used`, where `used[i]` says whether index `i` is currently sitting in `path`. `start` is a cursor that closes off every smaller index permanently, whereas a flag can be switched back off, so after undoing you can use an earlier index again — exactly what permutations need, since `[2,1,3]` has to reuse index 0 after index 1 has been chosen.

```python
def permute(nums):
    res, path, used = [], [], [False] * len(nums)
    def bt():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True; path.append(nums[i])
            bt()
            path.pop(); used[i] = False       # undo BOTH things
    bt()
    return res
```

On `[1,2,3]` it produces 6 permutations. Note that the undo line restores both `path` and `used`; forgetting one of the two is a classic bug.

### Pruning

Pruning means abandoning branches early when they cannot possibly lead to a solution. It does not change the complexity on paper, but it often decides whether you get a Time Limit Exceeded.

The example below is [LeetCode 39](https://leetcode.com/problems/combination-sum/): given an array of distinct positive integers and a `target`, list every combination of those numbers that sums to exactly `target`. Each number may be used any number of times, but two combinations differing only in order count as one.

```python
def combination_sum(candidates, target):
    candidates.sort()                        # sort so that pruning is possible
    res, path = [], []
    def bt(start, remain):
        if remain == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remain:
                break                        # later numbers are larger still, no point
            path.append(candidates[i])
            bt(i, remain - candidates[i])    # i, not i+1: reuse is allowed
            path.pop()
    bt(0, target)
    return res
```

Verified by running it: `[2,3,6,7]` with target 7 gives `[[2,2,3],[7]]`; `[2,3,5]` with 8 gives three combinations.

The `break` is only correct because the array is sorted. That is why the `sort()` line is there, even though the problem demands no ordering.

### The most common bug

`res.append(path)` instead of `res.append(path[:])`. The first stores a **reference** to the same list, so once backtracking finishes, every entry in `res` points at an empty list. This is the same trap as `a = b` in session 3.

## 4. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| A grid, go from one corner to another, counting or optimising | 2D DP on a grid |
| Two strings, find what they share | 2D DP over pairs of prefixes |
| Turn one string into another in the fewest operations | Edit distance |
| Wildcard matching, substring checking | 2D DP over pairs of prefixes |
| List all subsets, permutations, combinations | Backtracking |
| Find every way, print every path | Backtracking |
| N-queens, Sudoku, colouring | Backtracking with pruning |
| Find a word in a grid of letters | Backtracking on a grid, remember to undo |

### Telling backtracking and DP apart

These two get confused because both "try every possibility". Separate them by what the problem asks:

| The problem asks | Use | Typical constraint |
| --- | --- | --- |
| List each solution | Backtracking | n ≤ 20 |
| Count how many there are | DP | n up to thousands |
| What the best value is | DP or greedy | n up to thousands |
| Whether one exists | DP with a `bool` table, or backtracking if n is tiny | varies |

The deeper reason: DP stores the **value** of a subproblem so it never recomputes it, while backtracking has to emit every solution and so cannot collapse them. When the number of solutions is itself exponential, no technique saves you — which is why the problem has to give you a small n.

A tip on reading constraints, tying back to the table in session 1: n ≤ 20 almost certainly means the problem expects a 2ⁿ solution, i.e. backtracking or bitmask.

## 5. Practice problems

Four main problems, two 2D DP and two backtracking. Hints are in part 8.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [62. Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium | 2D DP on a grid | O(rows × cols) |
| 2 | [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | 2D DP over pairs of prefixes | O(n × m) |
| 3 | [78. Subsets](https://leetcode.com/problems/subsets/) | Medium | Basic backtracking | O(n × 2ⁿ) |
| 4 | [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | Medium | Backtracking with pruning | — |

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | Medium | 2D DP on a grid |
| [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) | Medium | A grid with obstacles |
| [72. Edit Distance](https://leetcode.com/problems/edit-distance/) | Medium | The three operations |
| [46. Permutations](https://leetcode.com/problems/permutations/) | Medium | Backtracking with a marker array |
| [79. Word Search](https://leetcode.com/problems/word-search/) | Medium | Backtracking on a grid |
| [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | Medium | Backtracking plus a palindrome check |

For the two DP problems, keep the habit of writing the definition and the recurrence first. For the two backtracking problems, write the three answers from part 3 first.

## 6. The mock interview

Do this at the end of session 7, once you have been through all seven topics. The goal is not to solve the problem but to **practise talking while thinking**, which is a completely different thing from working alone.

### The 45-minute script

| Time | What you do |
| --- | --- |
| 0–5 min | Read the problem, **restate it in your own words**, ask about constraints and edge cases |
| 5–15 min | State the brute force with its complexity, then the optimisation and why |
| 15–35 min | Write the code, narrating what you are doing |
| 35–40 min | Trace a small example by hand, find your own bugs |
| 40–45 min | State the final complexity and suggest one further improvement |

### How to run it alone

1. Pick a medium problem you have **never seen**. A random one from Top Interview 150 is fine.
2. Set a 45-minute timer and start recording on your phone.
3. **Speak out loud from start to finish**, in English. No thinking silently and then announcing the conclusion.
4. No running code, no searching, no hints. Write in a plain text editor or on paper.
5. Only run and submit after the timer is up.

### Scoring yourself

Listen back to the recording and score five items, pass or fail:

- [ ] Did you ask about the constraints before solving?
- [ ] Did you state the brute force with its complexity before optimising?
- [ ] Were you ever silent for more than 30 seconds?
- [ ] Did you trace an example by hand before saying "done"?
- [ ] Was the complexity you stated correct?

The third item is usually the one that fails on a first mock. The fix: when you are stuck, say what you are stuck on. For example, "I'm thinking greedy but I'm not sure it's correct — let me try to find a counterexample." That keeps you talking and gives the interviewer an opening to hint.

### English

You will interview in English, so the mock has to be in English too. A handful of phrases recur, and it is worth knowing them by heart so that you are not composing sentences while also thinking about the algorithm:

- "Let me make sure I understand the problem correctly."
- "What are the constraints on n?" / "Can the input be empty?"
- "The brute force would be O(n²) because ... Let me think about how to do better."
- "I'll use a hash map to remember what I've seen so far."
- "Let me trace through the first example."
- "This runs in O(n log n) time and O(n) extra space."

Keep each session's self-score to compare with the next one. If you have someone else preparing too, swap roles: one of you poses the problem and presses on complexity and edge cases, the other solves it out loud.

## 7. Self-check and what comes next

### End-of-session self-check

- [ ] In grid DP, why do the first row and first column need special handling?
- [ ] In two-string DP, why is the table (n+1) × (m+1)?
- [ ] Which three cells of the table do the three edit-distance operations correspond to?
- [ ] What three questions must you answer before writing a backtracking function?
- [ ] Why must you write `res.append(path[:])` rather than `res.append(path)`?
- [ ] In `combination_sum`, why call `bt(i)` rather than `bt(i + 1)`?
- [ ] When you see the constraint n ≤ 20, what should come to mind?
- [ ] Rewrite from memory: `lcs`, `subsets` and `permute`.

### After the seven sessions

These seven sessions cover almost all of the shapes that come up in intern interview rounds. But as said from the start, knowing a shape is not the same as being fluent in it. The next stage differs from the one just finished in three ways:

| Activity | How | Frequency |
| --- | --- | --- |
| Mix the topics | Take random problems, not knowing in advance which shape they are | 3–4 problems per sitting |
| Redo old problems | The ones where you had to read a solution, 3–7 days apart | 1–2 problems per sitting |
| Timed mocks | Following the script in part 6 | 1–2 sittings per week |

Recognising the shape of a new problem is the hardest skill and can only be trained by mixing topics. Working session by session, as in the last seven sittings, you already knew the answer was going to be a heap or DP — so the hardest part was skipped.

The recognition tables scattered across the seven documents have been collected into a single page for quick revision before an interview: the [pattern cheat sheet](cheatsheet.md). The other two pages worth reading at this stage are the [45-minute playbook](interview-playbook.md) and the [references](references.md).

## 8. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**62. Unique Paths**

- Tier 1: where did the final step into the bottom-right cell come from? Do those two possibilities overlap?
- Tier 2: `dp[r][c] = dp[r-1][c] + dp[r][c-1]`, with the first row and first column all 1, since there is only one straight path. This problem also has a combinatorial solution; mentioning it earns credit but is not required.

**1143. Longest Common Subsequence**

- Tier 1: compare the final characters of the two strings. What do you do if they match, and what if they differ?
- Tier 2: the `lcs` function in part 2. Remember the (n+1) × (m+1) table and the off-by-one.

**78. Subsets**

- Tier 1: each element has exactly two possibilities. How do you cover them all without generating duplicate subsets?
- Tier 2: the `subsets` function in part 3. Every `path` is valid, so record it at the top of the function; no separate stopping condition is needed.

**39. Combination Sum**

- Tier 1: a number may be used several times, but `[2,3]` and `[3,2]` count as one. How do those two requirements affect the parameters you pass to the recursive call?
- Tier 2: the `combination_sum` function in part 3. `bt(i, ...)` allows reusing the same number, while starting from `start` prevents duplicate combinations.

**Extra problems, tier 1 only**

- 64: the same template as 62, with addition replaced by `min` and the current cell's value added.
- 63: a blocked cell has zero paths through it; be careful when the starting cell itself is blocked.
- 72: the three operations in the table in part 2; the base case is turning a string into the empty string.
- 46: the `permute` function in part 3; remember to undo both `path` and `used`.
- 79: backtracking on a grid; mark the cell you are passing through and then **restore** it when you come back, quite unlike the `visited` set of DFS in session 4.
- 131: at each step try every cut point; only recurse when the piece you just cut is a palindrome — that is the pruning.
