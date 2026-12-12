# Session 6 — Dynamic programming and the greedy workshop

This session covers dynamic programming, the tool you use when greedy is wrong. Part 8 is a separate workshop on greedy: how to argue, how to prove, and how to find counterexamples, with exercises that need no code.

## 0. Warm-up

Start this session with a redo list, without looking at your old code. Prioritise the problems where you had to read a hint or a solution, because those are exactly the ones you do not yet know.

| Problem | Why it is worth redoing | Target time |
| --- | --- | --- |
| [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | The problem where the two binary-search templates get mixed up most | 15 min |
| [15. 3Sum](https://leetcode.com/problems/3sum/) | The duplicate-skipping part is very easy to forget after a few days | 15 min |
| [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Two traps: no fresh oranges at all, and counting one extra minute | 20 min |
| [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | The boundary template in its most compact form | 10 min |
| [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Same idea as 33; a check on whether you really understood it | 10 min |

If you run short of time, drop the last two; do not drop 33 and 994.

A problem passes when you finish within the target time, without opening your old code or a hint, and pass on the first submit.

## 1. Why DP is needed

Recall the example from part 4 of session 5: making change for 6 with denominations 1, 3 and 4. The greedy rule "take the largest coin that still fits" gives 4 + 1 + 1, three coins, while 3 + 3 needs only two.

Greedy fails because it **tries only one route**. The first choice that looks best (the 4) blocks the globally best solution.

The opposite approach is to try **every** first choice. For an amount of 6 there are three possibilities for the first coin, and each one reduces the problem to a smaller instance of the same shape:

```
f(6) = 1 + min( f(5),    # use a 1
                f(3),    # use a 3
                f(2) )   # use a 4
```

Do the same for `f(5)`, `f(3)`, `f(2)` and so on, down to `f(0) = 0`.

So far this is only exhaustive recursion, and it is very slow: the recursion tree grows exponentially. But count how many times `f(2)` gets called: once from `f(6)`, once from `f(5)`, once from `f(3)` — and each time it is recomputed from scratch even though the answer is always the same.

**That is where DP steps in.** Dynamic programming = structured exhaustive search + recording results so nothing is recomputed. That takes the complexity from exponential to polynomial.

Two conditions make it applicable. They have proper names, and it is worth using the right names in an interview:

- **Optimal substructure:** the optimal solution of the large problem is assembled from optimal solutions of subproblems. Here: the best way to make 6 contains the best way to make 3.
- **Overlapping subproblems:** the same subproblem appears many times. Without overlap, memoising buys nothing and the problem is just ordinary divide-and-conquer.

A compact way to remember it: greedy chooses once and moves on; DP tries everything and remembers.

## 2. The two components of a DP solution

Every DP problem, however hard, reduces to answering two questions. In an interview, say both out loud before writing a line of code.

### Question 1: what is the state

Define `dp[...]` as a complete sentence in plain English, not as a formula.

A good example: "`dp[a]` is the fewest coins needed to make exactly the amount `a`".

A bad example: "`dp[i]` is the result at `i`". That says nothing, and it is why people then write the wrong recurrence.

A quick test: if you cannot say what `dp[i]` means looking at it alone, detached from the code, the state is not right yet.

There are two common kinds of definition, and picking the wrong one is a frequent mistake:

- **"Considering the first i elements"**: `dp[i]` is computed over the range 0 to i-1. Use it when the answer is `dp[n]`.
- **"Ending exactly at i"**: `dp[i]` is required to use element i. Use it when the answer is `max(dp)` rather than `dp[n-1]`, as in longest increasing subsequence.

### Question 2: the recurrence and the base case

From the state `dp[i]`, ask: **what could the last choice have been?** List every possibility; each one leads back to a smaller, known state.

For coin change, the last coin is one of the denominations `c`, so

```latex
dp[a] = 1 + \min_{c \le a} dp[a - c]
```

The base case: `dp[0] = 0`, no coins are needed to make 0.

Two things you must check before coding:

- **The order of computation.** When computing `dp[a]`, every `dp[a - c]` must already exist. Here `a - c < a`, so iterating `a` upwards is correct.
- **Unreachable states.** Some amounts cannot be made at all — 3 with only 2s, say. You need a distinct marker value, usually infinity, and you must not let it be mistaken for a real answer.

### Complexity

The general formula: **number of states × cost of computing each state**.

Coin change has `amount` states, each scanning `len(coins)` denominations, so O(amount × number of denominations). Saying that sentence is enough; no further thought required.

## 3. Two ways to implement it

The same recurrence can be written in two styles. Knowing both lets you pick whichever is easier to explain for a given problem.

### Top-down: recursion with memoisation

Write the recursive function exactly as the recurrence reads, then add a decorator so Python records the results.

```python
from functools import lru_cache

def coin_change(coins, amount):
    @lru_cache(maxsize=None)
    def f(a):
        if a == 0:
            return 0
        best = float("inf")
        for c in coins:
            if c <= a:
                best = min(best, f(a - c) + 1)
        return best
    res = f(amount)
    return -1 if res == float("inf") else res
```

Advantages: the code is almost a transcription of the recurrence, you never have to work out the computation order, and only the states actually needed get computed.

Disadvantages: it is still recursion, so it hits the depth limit of 1000 discussed in session 4. Arguments must be immutable to serve as cache keys, so do not pass a `list`; use a `tuple`, or keep the list outside as above.

### Bottom-up: fill a table with loops

Compute upwards from the base case, each state exactly once.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount          # dp[a] = fewest coins to make a
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return -1 if dp[amount] == INF else dp[amount]
```

Verified by running it: `coins = [1,3,4], amount = 6` gives 2, as argued in part 1; `[1,2,5]` with 11 gives 3; `[2]` with 3 gives -1; `amount = 0` gives 0.

Advantages: no recursion, so no stack overflow, and usually faster because there is no function-call overhead. It also allows the space optimisation in part 4.

Disadvantages: you have to determine the iteration order yourself, and you compute states that are never needed.

### What to do in an interview

If you are stuck, write top-down first, because it is closest to how you think: state the recurrence, transcribe it into a recursive function, add `lru_cache`. Then add a sentence saying you could convert it to bottom-up to avoid recursion. Interviewers care more about the recurrence than the implementation style.

## 4. 1D DP

This is the shape that covers most medium-level DP problems: the state needs only one index.

### Example 1: climbing stairs

You can climb 1 or 2 steps at a time. How many ways are there to climb n steps?

State: `dp[i]` is the number of ways to reach step `i`.

Last choice: the final move was 1 step (from `i-1`) or 2 steps (from `i-2`). Those two groups do not overlap and cover everything, so you add them:

```latex
dp[i] = dp[i-1] + dp[i-2]
```

Base cases: `dp[1] = 1`, `dp[2] = 2`.

```python
def climb(n):
    if n <= 2:
        return n
    prev2, prev1 = 1, 2
    for _ in range(3, n + 1):
        prev2, prev1 = prev1, prev1 + prev2
    return prev1
```

Verified by running it: n = 1..7 gives 1, 2, 3, 5, 8, 13, 21.

**This is also the space-optimisation pattern worth remembering:** the recurrence looks back only two steps, so you do not need the whole `dp` array, just two variables. Space drops from O(n) to O(1). In an interview, write the array version first because it is easier to check, then offer this as an improvement.

### Example 2: House Robber

Each house holds some money, and you may not rob two adjacent houses. What is the largest total?

Last choice: house `i` is **taken** or **not taken**.

- Taken: add `nums[i]` to the best result up to `i-2`.
- Not taken: keep the best result up to `i-1`.

Those two choices written as a recurrence:

```latex
dp[i] = \max(dp[i-1],\ dp[i-2] + nums[i])
```

Base cases: `dp[0] = nums[0]` and `dp[1] = max(nums[0], nums[1])`.

```python
def rob_table(nums):
    if len(nums) == 1:
        return nums[0]
    dp = [0] * len(nums)
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])
    for i in range(2, len(nums)):
        dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    return dp[-1]
```

The recurrence looks back only two steps, so it squeezes down to two variables exactly as in the stairs problem. In the version below, `take` is `dp[i-2] + nums[i]` and `skip` is `dp[i-1]`:

```python
def rob(nums):
    take, skip = 0, 0          # take: rob the house just considered; skip: do not
    for x in nums:
        take, skip = skip + x, max(skip, take)
    return max(take, skip)
```

Verified by running it: `[1,2,3,1]` gives 4, `[2,7,9,3,1]` gives 12, `[5]` gives 5, `[2,1,1,2]` gives 4.

Note the double assignment: the right-hand side is **fully evaluated** with the old values before anything is assigned, so `skip + x` uses the previous iteration's `skip`. Split into two separate lines, you would need a temporary variable or the result is wrong.

### The general template

```python
dp = [base value] * (n + 1)
for i in range(...):              # in an order where smaller states already exist
    for each possible last choice:
        dp[i] = better(dp[i], dp[smaller state] + cost)
return dp[n]
```

Three questions to check before running it: what `dp[i]` means, whether the base case is right, and whether the loop guarantees the smaller states are already computed.

## 5. Knapsack-style DP

This shape adds a dimension: besides "which item have I reached", you must also remember "how much capacity have I used". It is exactly the problem where greedy-by-ratio failed in session 5.

### 0/1 knapsack

Each item is taken whole or left behind. Maximise the total value within a capacity limit.

The full state is two-dimensional: `dp[i][w]` is the largest value using only the first `i` items with `w` capacity left. Last choice: take item `i` or not.

But since `dp[i]` depends only on `dp[i-1]`, you can use a one-dimensional array and overwrite it:

```python
def knapsack(weights, values, cap):
    dp = [0] * (cap + 1)              # dp[w] = largest value with capacity w
    for i in range(len(weights)):
        for w in range(cap, weights[i] - 1, -1):      # iterate BACKWARDS
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[cap]
```

Run on the very counterexample that broke greedy in session 5 (capacity 10; three items of weight 6, 5, 5 with values 7, 5, 5): DP gives 10, while greedy by ratio gives only 7.

**Why `w` must be iterated backwards.** When computing `dp[w]`, you want `dp[w - weights[i]]` to be the previous round's value, i.e. not yet using item `i`. Going backwards, the smaller cells have not been overwritten in this round.

Written out in two dimensions it is obvious:

```latex
dp[i][w] = \max(dp[i-1][w],\ dp[i-1][w - w_i] + v_i)
```

Both terms on the right read **row i-1**; neither reads row i. So the rule from part 2 that smaller states must already exist is guaranteed by the **outer** loop: before item `i` is considered, the whole of row i-1 is already sitting in the array. The inner `w` loop computes no smaller state, it only writes row i over row i-1 — and going backwards is what keeps row i-1's values from being overwritten before they are read.

Going forwards is not a syntax error; it quietly solves a different problem: the **unbounded** knapsack. Try one item of weight 5 and value 4 with capacity 10: the correct version gives 4, the forward version gives 8, because it takes that item twice. This is the single most classic bug in the knapsack family.

A mnemonic: **0/1 goes backwards, unbounded goes forwards.** The coin-change problem in part 3 allows a denomination to be used repeatedly, so it iterates forwards.

### The yes/no variant: split an array into two equal halves

The problem ([LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum/)): given an array of positive integers, decide whether it can be split into two subsets with equal sums. Every element must go into exactly one of the two subsets. For example `[1,5,11,5]` splits into `[11]` and `[1,5,5]`, while `[1,2,3,5]` does not split at all.

When the problem only asks "is it achievable" rather than "what is the maximum", the table can be `bool`.

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2:
        return False                  # an odd total cannot be halved
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True                      # a sum of 0 is always achievable: pick nothing
    for x in nums:
        for w in range(target, x - 1, -1):
            dp[w] = dp[w] or dp[w - x]
    return dp[target]
```

Verified by running it: `[1,5,11,5]` gives True, `[1,2,3,5]` gives False, `[2,2]` gives True.

Recognising that "split the array into two equal halves" *is* "pick a subset summing to half the total" is the hard part of this problem. The rest is the template.

The complexity of both: O(n × cap) time, O(cap) space. Note that this is **pseudo-polynomial**: it depends on the value of `cap`, not on its number of digits, so a `cap` around 10⁹ is infeasible. Saying this in an interview earns credit.

More concretely: complexity is measured against the input size, meaning the number of characters needed to write the input down. For an array of n numbers that size *is* n, so O(n²) is genuinely polynomial. But `cap = 1000000000` takes only 10 digits to write, while the algorithm runs n × 10⁹ steps. Adding one digit to `cap` makes the input exactly one character longer and the running time ten times larger — exponential in the number of digits, which is where the "pseudo" comes from. The interview consequence: read the constraint on `cap` or on the total, not only the one on n.

## 6. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| Count the number of ways to do something | DP, summing over branches |
| Maximum or minimum, and greedy has a counterexample | DP, max or min over branches |
| Is it achievable, can it be split | DP over a `bool` table |
| Pick a subset subject to a sum constraint | Knapsack-style DP |
| You may not pick two adjacent elements | 1D DP, House Robber shape |
| Subsequence, not necessarily contiguous | DP with an "ending at i" state |
| Two strings, matching or transforming one into the other | 2D DP, session 7 |
| Grid, count paths or minimise a sum | 2D DP on a grid |

### Telling greedy and DP apart

You will ask yourself this in every optimisation problem, so have a procedure ready:

1. Try to think of a greedy rule and state it as one sentence.
2. Spend two minutes looking for a counterexample, using the shapes in part 8.
3. If you find one, switch to DP. If you do not, try sketching an exchange argument; if the argument flows, use greedy.

A secondary but fairly reliable signal: if the problem **forbids** something (no two adjacent elements, each item at most once, items must be taken whole), it is probably DP. That kind of constraint is exactly what makes an immediate choice affect the future, which breaks what greedy needs.

Conversely, if the problem allows arbitrary splitting (fractional knapsack) or only asks you to count disjoint objects, greedy is usually right.

## 7. Practice problems

Four main problems, in the order of the theory above. Hints are in part 10.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | 1D DP, the basic template | O(n) time, O(1) space |
| 2 | [198. House Robber](https://leetcode.com/problems/house-robber/) | Medium | 1D DP, take or skip | O(n) time, O(1) space |
| 3 | [322. Coin Change](https://leetcode.com/problems/coin-change/) | Medium | Unbounded knapsack DP | O(amount × denominations) |
| 4 | [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | Medium | 0/1 knapsack, `bool` table | O(n × total) |

Problems 1 and 2 should take about 10 minutes each, since the theory above already contains the code. Problems 3 and 4 are the real practice.

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [746. Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) | Easy | Variant of 70, mind the starting point |
| [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | The "ending at i" state |
| [139. Word Break](https://leetcode.com/problems/word-break/) | Medium | DP over a string, `bool` table |
| [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | The "ending at i" state, O(n²) first |
| [152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | Medium | Two states must be kept at once |
| [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | 2D DP, a bridge into session 7 |

For each problem, before coding, write **two lines**: what `dp[...]` means, and the recurrence. Write those two lines before you code. A wrong definition is the cause of nearly every DP bug.

## 8. The greedy workshop

This part needs no code. The goal is to be able to say within two minutes whether a greedy rule is correct, because that is exactly what you have to do at the start of every interview problem.

### A four-step procedure

1. **State the rule as one sentence** of the form "always take ... first". If you cannot say it concisely, you do not have an algorithm.
2. **Look for a counterexample for two minutes**, using the four shapes below.
3. **If you find none, try to prove it** with one of the two templates below. If it writes itself, keep greedy.
4. **Wherever the proof gets stuck is the hint for the counterexample.** Steps 2 and 3 talk to each other; do not do them separately.

### Four shapes of counterexample

Almost every counterexample in an interview falls into one of these four, and all of them are under five elements.

| Shape | The idea | Example already seen |
| --- | --- | --- |
| The tempting item blocks the road | One large, attractive element blocks two smaller ones that are better together | Coin change with 1, 3, 4 for 6; 0/1 knapsack |
| Equal values | Supply several elements with equal values to break "largest" or "smallest" rules | Min Stack with two equal zeros |
| Boundaries | n = 1, two elements, zeros, negatives, all elements equal | `[2,5,0,0]` in Jump Game |
| Same total, different distribution | Keep the total but change how it is divided | Splitting jobs across two machines, exercise B below |

A tip: start from the optimal solution you want greedy to miss, then build the numbers around it. That is far easier than guessing arrays at random.

### The exchange-argument template, four sentences

Fill in the four blanks and you are done. Saying these four sentences in an interview is enough.

1. Let `g` be the first greedy choice, namely \_\_\_.
2. Take `O` to be any optimal solution that does not contain `g`, and `o` to be what `O` chooses in that position.
3. Replacing `o` with `g` is still valid, because \_\_\_ (this is where you use the specific property of `g`).
4. The new solution is no worse, because \_\_\_. So some optimal solution begins with `g`; repeat for the later steps.

If you cannot fill in sentence 3, the rule is probably wrong, and the counterexample is sitting in exactly the situation that makes the replacement invalid.

### The greedy-stays-ahead template, three sentences

Use this when the problem asks for a count ("at most how many", "at fewest how many").

1. Line both solutions up in order: `g1, g2, ...` for greedy and `o1, o2, ...` for the optimal one.
2. Prove by induction that after each step i, greedy is "no worse" than o\_i by a specific measure (usually the finishing point, the position, or the total used).
3. Conclude that greedy never runs out of options first, so its count cannot be lower.

### Exercises

For each rule: TRUE or FALSE? If false, give a counterexample; if true, say sentence 3 of the exchange template. Three of the six are true and three are false.

**A.** There are n jobs, job i taking `t_i` minutes, run one after another on a single machine. To minimise the total waiting time of all jobs: **always run the shortest job first**.

**B.** The same n jobs but with **two machines** running in parallel, minimising the moment when both machines have finished: **consider jobs from longest to shortest, assigning each to whichever machine becomes free sooner**.

**C.** Pick exactly k elements of an array, never two adjacent ones, maximising the sum: **always take the largest element still allowed**.

**D.** There are n people of differing heights, to be paired into n/2 pairs minimising the total height difference across pairs: **sort them, then pair adjacent people**.

**E.** Each meeting has a time range and a **value**. Pick non-overlapping meetings maximising the total value: **take them in decreasing order of value, skipping any that clashes with one already taken**.

**F.** The gas station problem (LeetCode 134), given that a solution exists: **start at the station with the largest `gas[i] - cost[i]`**.

Answer each one yourself first, then compare with the answers just below.

### Answers

- **A. TRUE.** Shortest-job-first lowers the total waiting time: swap two adjacent jobs where the longer one runs first, and the total waiting time falls by exactly the difference.
- **B. FALSE.** Five jobs of durations 3, 3, 2, 2, 2 on two machines: this rule gives 7, while splitting them as 3+3 and 2+2+2 gives 6.
- **C. FALSE.** The array `[5, 6, 5]` with k = 2: taking 6 first leaves no non-adjacent cell, whereas 5 + 5 = 10.
- **D. TRUE.** If two pairs covering four people are crossed, rearranging them into adjacent pairs never increases the total difference.
- **E. FALSE.** Three meetings `[0,10]` worth 10, `[0,5]` worth 6, `[5,10]` worth 6: this rule gives 10, while the two short ones give 12. This problem needs DP.
- **F. FALSE.** `gas = [2,0,1]`, `cost = [0,3,0]`: the station with the largest difference is station 0, but starting there runs out of fuel; the correct answer is station 2.

## 9. End-of-session self-check

- [ ] What are the two conditions for using DP, and what are they called?
- [ ] How does a good state definition differ from a bad one?
- [ ] When do you use the "first i elements" state, and when "ending exactly at i"?
- [ ] By what formula do you compute the complexity of a DP solution?
- [ ] In 0/1 knapsack, why must capacity be iterated backwards? What problem does iterating forwards solve instead?
- [ ] What does "pseudo-polynomial" mean, and why is it a concern?
- [ ] Rewrite from memory: `rob`, the bottom-up `coin_change`, and `knapsack`.
- [ ] Recite the four sentences of the exchange-argument template without looking.

## 10. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**70. Climbing Stairs**

- Tier 1: was the final move onto step n one step or two? Do those two cases overlap?
- Tier 2: it is the `climb` function in part 4. Mind the cases n = 1 and n = 2.

**198. House Robber**

- Tier 1: for the last house you have exactly two options. Which subproblem does each one lead to?
- Tier 2: the `rob` function in part 4. With an array, `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`; mind the first two cells.

**322. Coin Change**

- Tier 1: this is exactly the running example of parts 1 to 3.
- Tier 2: the bottom-up version in part 3. Three easy mistakes: `dp[0] = 0`, using infinity for unreachable states, and returning -1 rather than infinity.

**416. Partition Equal Subset Sum**

- Tier 1: if the two halves are equal, what does each half sum to? So what are you really looking for?
- Tier 2: the `can_partition` function in part 5. Check for an odd total first to exit early, and remember to iterate backwards, since each number is used at most once.

**Extra problems, tier 1 only**

- 746: differs from 70 in that you may start on step 0 or step 1, and the goal is to get past the last step.
- 53: use the state "best subarray ending exactly at i"; the answer is the max over all states, not the last state.
- 139: `dp[i]` is "can the first i characters be cut into valid words"; the last choice is the final word.
- 300: `dp[i]` is "longest increasing subsequence ending at i"; try every `j < i`.
- 152: a negative element flips the sign, so you must track both the largest and the smallest product ending at i.
- 1143: `dp[i][j]` over two prefixes; compare the last characters, and if they match take the point and step back on both, otherwise try stepping back on each side.
