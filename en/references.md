# References

Five sources, and the more important part: what each one is actually for. Most of the time wasted while preparing goes on using the wrong source — reading CLRS to learn how to code, or watching solution videos instead of thinking.

## The order to use when you are stuck

This matters more than the sources themselves:

1. Think on your own for 15 minutes, having stated the brute force.
2. The tier-1 hint at the end of that session.
3. The tier-2 hint, or **one** outside solution. One.
4. Close the solution and write the code from scratch.
5. Add the problem to your redo list for 2–3 days later.

Reading two or three different solutions to the same problem feels like understanding it, but what you learn is how to read solutions, not how to find them.

## Problem sources

**[LeetCode — Top Interview 150](https://leetcode.com/studyplan/top-interview-150/)** — use it as a problem bank, not as a curriculum. The order is already in the seven sessions here; that list is for pulling extra problems of the same shape when you want more volume on one topic, and for finding unseen problems for a mock.

**[NeetCode](https://neetcode.io/)** — roadmap and explanation videos. Use it at step 3 above, after you have tried and failed. Its strength is explaining why a direction was chosen rather than just showing code.

## Books

**Steven Skiena, *The Algorithm Design Manual*** — part two is a lookup catalogue in the shape of "I have this problem, what is known about it". Use it to answer "what family is this problem in, which structure fits", not to learn to write code. The war stories are worth reading because they show the process of choosing an approach, which is exactly what interviews grade.

**Cormen et al., *Introduction to Algorithms* (CLRS)** — a reference, not a book to read front to back for interview prep. Open it when you need a precise statement or a proof: why Dijkstra needs non-negative weights, why union-find with path compression is near-O(1). Reading it sequentially costs hundreds of hours on material interviews do not ask about.

**Gayle Laakmann McDowell, *Cracking the Coding Interview*** — the problem set is dated relative to the current bar, but the material on the interview process, how to present, and behavioural rounds still holds up.

## Python documentation

**[Standard library: `collections`, `heapq`, `bisect`, `functools`](https://docs.python.org/3/library/)** — the only entry on this list worth reading completely, once. `heapq` and `bisect` are both short, ten minutes each, and they are what you type over and over in every heap or binary-search problem. Knowing `deque`, `defaultdict`, `Counter` and `lru_cache` in advance saves you from reimplementing things that already exist.

Three places in the Python docs worth reading closely, because they are where people actually go wrong:

- `list.sort` sorts in place and returns `None`, while `sorted` returns a new list. Confusing the two is the single most common bug.
- `heapq` only provides a min-heap. For a max-heap, push negated values.
- The default recursion limit is 1000, so recursive DFS breaks on large inputs; that is why session 4 switches to BFS for large grids.

## What is deliberately not on this list

"Learn algorithms in 30 days" courses and 500-problem lists. The problem is not their quality but their ratio: a lot of volume, very little transferable instinct. Twelve templates you can rewrite from scratch are worth more than three hundred problems whose solutions you once read.
