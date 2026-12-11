# Session 1 — Arrays, hash maps, two pointers, sliding window

This session covers the four tools that come up most often in interviews: arrays with prefix sums, hash maps, two pointers and sliding windows. Allow about 30 minutes for the theory, then do the four problems at the end.

## How to use this document

1. Read the theory and **retype each template once by hand**. No copy-paste.
2. For each problem: think on your own for 15 minutes. State the brute force first, then optimise.
3. Stuck after 15 minutes: read the tier-1 hint at the end, keep thinking.
4. Stuck after 30 minutes: read the tier-2 hint, or the LeetCode solution.
5. If you read a solution: close it and code from scratch until all tests pass.
6. Mark every problem where you needed a hint. Redo those after 2–3 days.

When you get stuck, write out your idea and the exact point you are stuck on, in words, before looking at a hint. All code here is Python.

## 1. Arrays, complexity and prefix sums

The first thing to do when you read a problem is look at the constraint on n, because it tells you the complexity the author expects.

| Constraint on n | Acceptable complexity | Usual techniques |
| --- | --- | --- |
| n ≤ 20 | O(2ⁿ) | Backtracking, bitmask |
| n ≤ 1,000 | O(n²) | Nested loops, 2D DP |
| n ≤ 100,000 | O(n log n) or O(n) | Sort, heap, hash map, two pointers, sliding window |
| n ≥ 1,000,000 | O(n) or O(log n) | Single pass, binary search |

The cost of Python list operations is worth memorising:

- `a[i]`, `append`, `pop()` at the end: O(1).
- `insert(0, x)`, `pop(0)`, `x in a`, slicing `a[i:j]`: O(n). If you need to take from the front, use `collections.deque`.
- `sort()`: O(n log n).

**Prefix sums** answer "what is the sum from l to r" in O(1) after O(n) preparation. Let `prefix[i]` be the sum of the first i elements.

```python
prefix = [0] * (len(nums) + 1)
for i, x in enumerate(nums):
    prefix[i + 1] = prefix[i] + x

# sum of nums[l..r], both ends included
total = prefix[r + 1] - prefix[l]
```

Use an array of length n + 1 with `prefix[0] = 0` so you never have to special-case l = 0. Off-by-one errors here are the most common bug in this family.

## 2. Hash maps and hash sets

A hash map trades memory for speed: lookup, insert and delete are all O(1) on average, which is why it so often turns an O(n²) solution into O(n). The question that suggests it: "am I looking up something I have already seen?"

Four uses worth knowing:

- **Remember what you have seen.** One pass; at each element, ask the map for what you need, *then* record the current element.
- **Count frequencies.** `Counter(s)` gives the number of occurrences of each element.
- **Group by a normalised key.** Equivalent elements get reduced to the same key; use `defaultdict(list)`.
- **A set for membership.** `x in s` is O(1) for a set, O(n) for a list.

The "remember what you have seen" template — here, checking whether two equal elements sit at most k positions apart:

```python
def has_near_duplicate(nums, k):
    last = {}                      # value -> most recent index
    for i, x in enumerate(nums):
        if x in last and i - last[x] <= k:
            return True
        last[x] = i                # record after asking
    return False
```

Counting and grouping:

```python
from collections import Counter, defaultdict

count = Counter(nums)              # count[x] = how many times x occurs

groups = defaultdict(list)
for item in items:
    groups[key_of(item)].append(item)
```

Three things people get wrong:

- Keys must be immutable: use a `tuple` or a `str`; a `list` cannot be a key.
- The order "ask, then record" decides whether you can pair an element with itself.
- Prefix sums plus a hash map solve "count subarrays summing to k" even with negative numbers: a subarray sums to k exactly when `prefix[j] - prefix[i] = k`, so at each j you ask the map how many times `prefix[j] - k` has occurred.

## 3. Two pointers

Two pointers replace a pair of nested loops with two indices that each move in one direction only, so the total number of steps is O(n) and the extra space is O(1). There are two kinds.

**Opposite directions**, on a sorted array: one pointer at each end, moving inwards. For example, finding two numbers that sum to a target in an increasing array:

```python
def pair_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return l, r
        if s < target:
            l += 1                 # need a larger sum
        else:
            r -= 1                 # need a smaller sum
    return None
```

Why discarding is allowed: if `nums[l] + nums[r] < target`, then pairing `nums[l]` with anything else left is also below the target, because `nums[r]` was already the largest remaining value. So dropping `nums[l]` loses no answer. In an interview, being able to state that argument matters as much as writing the code correctly.

**Same direction** (slow and fast), for modifying an array in place: the fast pointer reads, the slow pointer marks the next write position. For example, removing duplicates from a sorted array:

```python
def dedupe_sorted(nums):
    write = 0
    for read in range(len(nums)):
        if read == 0 or nums[read] != nums[read - 1]:
            nums[write] = nums[read]
            write += 1
    return write                   # length of the kept prefix
```

The invariant to hold in your head: everything before `write` is the correct answer for the part already read.

Two notes:

- If the array is unsorted and the problem does not need the original indices, sorting first and then using two pointers is a legitimate choice, at O(n log n).
- Triple- and quadruple-sum problems are usually an outer loop fixing one element, then two pointers on the rest.

## 4. Sliding window

A sliding window is same-direction two pointers applied to contiguous runs: instead of recomputing each run, you update the state as you add an element on the right and drop one on the left. Each pointer moves at most n steps, so the total is O(n) even with a `while` loop nested inside.

**Fixed window** of length k — for example, the largest sum of k consecutive elements:

```python
def max_window_sum(nums, k):
    window = sum(nums[:k])
    best = window
    for r in range(k, len(nums)):
        window += nums[r] - nums[r - k]   # add right, drop left
        best = max(best, window)
    return best
```

**Elastic window, longest run satisfying a condition.** Expand on the right; when the window becomes invalid, shrink from the left until it is valid again. For example, the longest run with at most k distinct characters:

```python
from collections import defaultdict


def longest_at_most_k_distinct(s, k):
    count = defaultdict(int)
    l = best = 0
    for r, ch in enumerate(s):
        count[ch] += 1                    # 1. add the right element
        while len(count) > k:             # 2. shrink while invalid
            count[s[l]] -= 1
            if count[s[l]] == 0:
                del count[s[l]]
            l += 1
        best = max(best, r - l + 1)       # 3. the window is valid here
    return best
```

**Elastic window, shortest run satisfying a condition.** The other way round: once the window satisfies the condition, record the answer and then shrink from the left to try to make it shorter.

```python
for r in range(n):
    add(nums[r])
    while window_is_valid():
        best = min(best, r - l + 1)
        remove(nums[l])
        l += 1
```

A sliding window is only correct when the condition is monotone: expanding the window pushes the condition one way, shrinking pushes it the other. For sums, that holds only when every number is non-negative. With negative numbers a sliding window is wrong, and you switch to prefix sums plus a hash map.

## 5. Recognising the pattern

When you read a problem, look for these signals before thinking about code.

| Signal in the problem | First technique to consider |
| --- | --- |
| Find a pair or a complement, unsorted array, original indices needed | Hash map of "what I've seen" |
| Counting, duplicates, anagrams, grouping | `Counter`, or a hash map keyed on a normalised form |
| Sorted array, find a pair or triple by sum | Two pointers from both ends |
| Modify the array in place, O(1) extra space | Two pointers in the same direction |
| Palindrome, compare both ends | Two pointers from both ends |
| Longest or shortest contiguous subarray or substring satisfying a condition | Elastic sliding window |
| Contiguous run of exactly length k | Fixed sliding window |
| Subarray sums with negative numbers, or counting subarrays | Prefix sums plus a hash map |
| Many sum queries over the same array | Prefix sums |

One distinction to keep straight: "subarray" and "substring" are contiguous, "subsequence" is not. Sliding windows only apply to the contiguous kind.

## 6. Practice problems

Do the four main problems in order, at most 30 minutes of solo effort each. The hints are in part 8 at the end so that you do not read them by accident.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hash map | O(n) |
| 2 | [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Hash map grouping | O(n · L log L) or O(n · L) |
| 3 | [15. 3Sum](https://leetcode.com/problems/3sum/) | Medium | Sort plus two pointers | O(n²) |
| 4 | [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Elastic sliding window | O(n) |

Extra problems, for spare time or a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two pointers from both ends, and the argument for discarding |
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | "Shortest" sliding window |
| [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Hash set |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix sums plus a hash map |

For each problem, before coding, write three lines: the brute force and its complexity, the idea for the optimisation, and the edge cases (empty array, one element, all elements equal, negative numbers).

## 7. End-of-session self-check

You have this session when you can answer the following without looking back at the document.

- [ ] Why do opposite-direction two pointers need a sorted array, and why does discarding an element lose no answer?
- [ ] Why is a sliding window still O(n) when it has a `while` loop nested inside a `for`?
- [ ] When is a sliding window wrong for a subarray-sum problem, and what replaces it?
- [ ] In the "remember what you have seen" template, what breaks if you record before asking?
- [ ] Rewrite three templates from memory: prefix sums, opposite-direction two pointers, and the "longest" sliding window.

## 8. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**1. Two Sum**

- Tier 1: for each number x, what number has to pair with it? How can you tell immediately whether that number has appeared?
- Tier 2: keep a map from value to index. At each x, ask the map about `target - x` first, then record x.

**49. Group Anagrams**

- Tier 1: two words that are anagrams share something you can compute from each word on its own. Can that thing be a key?
- Tier 2: the key is the word with its characters sorted, or a tuple of 26 counts. Group with `defaultdict(list)`.

**15. 3Sum**

- Tier 1: sort the array. If you fix one element, what known problem is the rest?
- Tier 2: the outer loop picks i, then two pointers on the part to the right of i with a target of `-nums[i]`. The hard part is avoiding duplicate triples: skip i when `nums[i] == nums[i-1]`, and after finding a triple, advance the left pointer past all repeated values.

**3. Longest Substring Without Repeating Characters**

- Tier 1: this is a "longest" elastic window. What makes the window invalid, and what state do you need to detect it?
- Tier 2: keep a set of the characters in the window. When `s[r]` is already in the set, remove `s[l]` and increase l until the duplicate is gone, then add `s[r]`.

**Extra problems, tier 1 only**

- 11: which side should you move to still have a chance of a larger area — the short one or the tall one?
- 209: all numbers are positive, so the window sum is monotone in the window length.
- 128: only start counting from x when `x - 1` is not in the set.
- 560: there are negative numbers; re-read the last point of part 2.
