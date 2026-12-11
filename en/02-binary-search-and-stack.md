# Session 2 — Binary search and stack

This session covers binary search (three forms: find a value, find a boundary, search on the answer) and stacks (plain and monotonic). The method is the same as session 1: 15 minutes on your own, then tier-1 hints, then tier-2 hints at 30 minutes.

## 0. Warm-up

The two remaining problems from session 1, each practising a shape you have not touched yet. Do them if you have time, otherwise leave them for a reinforcement session.

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | "Shortest" sliding window |
| [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix sums plus a hash map |

A habit to start building in this session: before you hit Run, reread your code once and trace it by hand on a 3–4 element input, writing out the value of every variable. Interviews usually have no interpreter, and binary search is where off-by-one errors appear most often.

## 1. Basic binary search

Binary search discards half the search space at every step, so it runs in O(log n). The requirement is not "the array is sorted" but: looking at the middle element, you can tell for certain which half the answer is in. A sorted array is simply the most common case.

The template for finding one exact value, using the closed interval `[lo, hi]`:

```python
def binary_search(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:                # [lo, hi] still contains elements
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[mid] < target:
            lo = mid + 1           # discard mid and the left half
        else:
            hi = mid - 1           # discard mid and the right half
    return -1
```

The invariant to hold: if the target is in the array, it is always inside `[lo, hi]`. Every line of the code follows from that invariant.

Three common mistakes, and how to check for them:

- **The loop condition.** With a closed interval, `lo == hi` still leaves one unexamined element, so it must be `lo <= hi`.
- **The boundary update.** Once you have examined `mid`, you must discard it: `mid + 1` and `mid - 1`. Writing `lo = mid` loops forever when two elements remain.
- **Test with arrays of 1 and 2 elements.** If your code is right on `[5]` and `[5, 7]` for every target, it is almost certainly right.

In Python, `(lo + hi) // 2` cannot overflow. In Java or C++ people write `lo + (hi - lo) // 2` to avoid overflow; mentioning this in an interview earns credit.

## 2. Finding the left and right boundary

Most interview problems do not ask "where is the target" but "the first position satisfying a condition". The template below is the one most worth memorising in this session, because it also solves everything in part 3.

Picture the array split in two by a condition: all False on the left, all True on the right. You are looking for the first True index.

```python
def first_true(lo, hi, cond):
    # smallest index in [lo, hi) where cond holds; returns hi if none does
    while lo < hi:
        mid = (lo + hi) // 2
        if cond(mid):
            hi = mid               # mid may be the answer, keep it
        else:
            lo = mid + 1           # mid is definitely not, discard it
    return lo
```

This template uses the half-open interval `[lo, hi)`, so it differs from part 1 in three places: it starts at `hi = len(nums)`, the condition is `lo < hi`, and it uses `hi = mid` rather than `mid - 1`. Never mix the two styles inside one function.

Two direct applications on an increasing array:

```python
n = len(nums)

# left boundary: first index with nums[i] >= target
left = first_true(0, n, lambda i: nums[i] >= target)

# right boundary: first index with nums[i] > target
right = first_true(0, n, lambda i: nums[i] > target)

# number of occurrences of target = right - left
# target is present when left < n and nums[left] == target
```

Python ships both of these in the `bisect` module: `bisect_left(nums, target)` is the left boundary, `bisect_right(nums, target)` the right. In an interview, be able to write it yourself first, then ask the interviewer whether `bisect` is allowed.

## 3. Binary search on the answer

When a problem asks "the smallest value such that X is possible", you search not inside the array but over the range of possible answers. The requirement is monotonicity: if value v works, then every larger value works too. The sequence of "works or not" then looks like False, False, True, True — which is exactly the first-True problem from part 2.

The approach is always three steps:

1. Determine the range of the answer: the smallest and largest possible value.
2. Write a `feasible(v)` function answering "with value v, is it possible", usually one O(n) pass.
3. Binary search for the smallest v where `feasible(v)` holds.

For example: a sequence of packages must be shipped in order within at most `days` days; find the smallest ship capacity.

```python
def min_capacity(weights, days):
    def feasible(cap):
        used, load = 1, 0
        for w in weights:
            if load + w > cap:     # this package does not fit, start a new day
                used += 1
                load = 0
            load += w
        return used <= days

    lo, hi = max(weights), sum(weights)   # hi certainly works
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

The complexity is O(n log R), where R is the width of the answer range. `lo` is `max(weights)` because the ship must at least carry the heaviest package; picking the wrong range is the most common bug in this family.

How to recognise the shape: the problem contains "minimum ... such that" or "maximise the minimum", and checking a given answer is far easier than finding the answer directly.

## 4. Basic stack

A stack is last-in, first-out. Use one when the most recently seen thing is the thing to handle first: nested pairs, undo operations, or an element that is "waiting" for a later element to resolve it.

In Python, a stack is a list:

```python
stack = []
stack.append(x)      # push, O(1)
top = stack[-1]      # peek without removing
x = stack.pop()      # pop, O(1)
if not stack: ...    # emptiness check
```

`stack[-1]` and `stack.pop()` raise `IndexError` on an empty list. Always check `if stack` first, and in a compound condition put it first: `while stack and stack[-1] == x`.

The "compare with the top, then decide to push or pop" template — here, removing every pair of adjacent equal characters until none remain:

```python
def remove_adjacent_pairs(s):
    stack = []
    for ch in s:
        if stack and stack[-1] == ch:
            stack.pop()            # ch cancels with the top
        else:
            stack.append(ch)
    return "".join(stack)
```

For `"abbaca"` the result is `"ca"`: removing `bb` puts the two `a`s next to each other, and they cancel in turn. The stack handles this chain reaction in a single pass, O(n).

Two things to remember when the loop ends:

- Whatever is left on the stack is usually part of the answer. For validity problems, the stack must be empty.
- Many problems need you to store indices rather than values, because an index gives you the value but not the other way round.

## 5. Monotonic stack

A monotonic stack answers "for each element, what is the nearest larger (or smaller) element in one direction" in O(n) instead of O(n²). The idea: the stack holds the elements still awaiting an answer, and is kept in monotone order.

For example, finding the next greater element to the right of each position, or -1 if there is none:

```python
def next_greater(nums):
    res = [-1] * len(nums)
    stack = []                         # indices of elements still waiting
    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            j = stack.pop()
            res[j] = x                 # x is the answer for position j
        stack.append(i)
    return res
```

Traced by hand on `[2, 1, 5, 3]`:

| i | x | What happens | Stack after this step (indices) | res |
| --- | --- | --- | --- | --- |
| 0 | 2 | push | \[0\] | \[-1, -1, -1, -1\] |
| 1 | 1 | 1 is not greater than 2, push | \[0, 1\] | \[-1, -1, -1, -1\] |
| 2 | 5 | 5 is greater than 1 and 2, pop both, then push | \[2\] | \[5, 5, -1, -1\] |
| 3 | 3 | 3 is not greater than 5, push | \[2, 3\] | \[5, 5, -1, -1\] |

The values in the stack always decrease from bottom to top. The reason: anything smaller than x was popped before x was pushed. Whatever remains on the stack when the loop ends are the elements with no answer.

Why it is O(n) despite a `while` nested in a `for`: each index is pushed exactly once and popped at most once. This is the same argument as for the sliding window in session 1.

Four variants differing only in the comparison and the direction of travel:

| What you want | Comparison in the `while` | Stack order |
| --- | --- | --- |
| Next greater to the right | `nums[top] < x` | Decreasing |
| Next smaller to the right | `nums[top] > x` | Increasing |
| Nearest greater to the left | Iterate right to left, `nums[top] < x` | Decreasing |
| Nearest smaller to the left | Iterate right to left, `nums[top] > x` | Increasing |

If the problem asks for a distance rather than a value, record `i - j` instead of `x`. That is why the stack stores indices.

## 6. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| Sorted array, O(log n) required | Binary search |
| First or last position of a value, insertion point | Boundary search (part 2) |
| Rotated sorted array, mountain array, find the peak | Binary search with a custom half-discarding test |
| "Smallest such that...", "largest such that...", checking is easier than finding | Binary search on the answer (part 3) |
| Brackets, nested tags, open and close pairs | Stack |
| Expression evaluation, undo, directory paths | Stack |
| "Next greater or smaller element", "how many days until" | Monotonic stack |
| Largest rectangle in a histogram, trapping rain water | Monotonic stack |

A hint from the constraints: if n goes up to 10⁹, or the problem demands O(log n), it is almost certainly binary search.

## 7. Practice problems

Do the four main problems in order. Hints are in part 9.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Easy | Left boundary | O(log n) |
| 2 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary search on a rotated array | O(log n) |
| 3 | [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Plain stack | O(n) |
| 4 | [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack | O(n) |

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Medium | Left and right boundary |
| [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | Rotated array |
| [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Medium | Binary search on the answer |
| [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Stack for expression evaluation |
| [155. Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Data-structure design |

For problem 33, trace it on paper with `[4, 5, 6, 7, 0, 1, 2]` and two different targets before you code. It is the hardest problem in this session and a very common one.

## 8. End-of-session self-check

- [ ] In which three places do the closed-interval `[lo, hi]` and half-open `[lo, hi)` templates differ?
- [ ] Why can `lo = mid` loop forever, while `hi = mid` in the boundary template does not?
- [ ] What condition makes binary search on the answer valid?
- [ ] Why is a monotonic stack O(n) despite two nested loops?
- [ ] Why does a monotonic stack usually store indices rather than values?
- [ ] Rewrite from memory: `first_true` and `next_greater`.

## 9. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**35. Search Insert Position**

- Tier 1: can "insertion point" be restated as "the first index satisfying what condition"?
- Tier 2: it is the first index with `nums[i] >= target`. Use the template from part 2 with `hi = len(nums)`, so that a target larger than every element correctly returns n.

**33. Search in Rotated Sorted Array**

- Tier 1: cut the rotated array at `mid`; at least one of the two halves is always a normal increasing run. How do you tell which one, and what can you check about that half?
- Tier 2: if `nums[lo] <= nums[mid]` the left half is increasing; the target is in it when `nums[lo] <= target < nums[mid]`, so `hi = mid - 1`, otherwise `lo = mid + 1`. Otherwise the right half is increasing; the target is in it when `nums[mid] < target <= nums[hi]`, so `lo = mid + 1`, otherwise `hi = mid - 1`.

**20. Valid Parentheses**

- Tier 1: a closing bracket must match which of the opening brackets seen so far?
- Tier 2: push on an opening bracket. On a closing bracket: if the stack is empty or the top is not the matching opener, it is invalid; otherwise pop. Use a dict from closing to opening bracket. At the end the stack must be empty.

**739. Daily Temperatures**

- Tier 1: "how many days until it is warmer" is the distance to what, from part 5?
- Tier 2: use the `next_greater` template, initialise `res` to all zeros, and when you pop j, record `res[j] = i - j`.

**Extra problems, tier 1 only**

- 34: two boundary searches, one with `>=` and one with `>`.
- 153: compare `nums[mid]` with `nums[hi]` to tell which side holds the minimum.
- 875: the answer lies between 1 and `max(piles)`; write a check for whether a given speed finishes in time.
- 150: push numbers, and on an operator pop two; watch the order of the operands and that division truncates towards zero.
- 155: what extra piece of information could each stack entry carry so that you know the minimum at that moment?
