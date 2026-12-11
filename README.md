# LeetCode interview prep — a 7-session course

A short, opinionated course for coding interviews: seven sessions of theory, each with verified Python templates and a small set of practice problems, plus a method for practising that builds instincts instead of memorised solutions.

Available in [English](#the-seven-sessions) and [Tiếng Việt](README.vi.md).

## Who this is for

Someone who can already write Python and now has interviews coming up. You do not need a competitive-programming background. You do need about 1.5 hours a session.

The course deliberately does **not** cover every topic. It covers the ones that actually come up, in the order that lets each one build on the last.

## The seven sessions

| # | Session | Topics |
| --- | --- | --- |
| 1 | [Arrays, hash maps, two pointers, sliding window](en/01-arrays-hashing-two-pointers-sliding-window.md) | prefix sums, hash map/set, two pointers, sliding window |
| 2 | [Binary search and stack](en/02-binary-search-and-stack.md) | the two interval conventions, find-first-true, binary search on the answer, monotonic stack |
| 3 | [Linked lists and trees](en/03-linked-lists-and-trees.md) | dummy node, reversal, fast/slow pointers, DFS top-down vs bottom-up, BFS by level |
| 4 | [Graphs](en/04-graphs.md) | adjacency lists, grids as graphs, multi-source BFS, topological sort, union-find |
| 5 | [Heaps, intervals, greedy](en/05-heaps-intervals-greedy.md) | `heapq`, top-k, sort-by-start vs sort-by-end, exchange arguments |
| 6 | [Dynamic programming](en/06-dynamic-programming.md) | state definition, 1D DP, knapsack, and a greedy proof workshop |
| 7 | [2D DP, backtracking, mock interview](en/07-dp-2d-backtracking-mock.md) | grid DP, LCS, edit distance, choose/recurse/undo, a 45-minute mock script |

Extras:

- [Pattern cheat sheet](en/cheatsheet.md) — every recognition table in one page. Read this before an interview.
- [Interview playbook](en/interview-playbook.md) — how to spend the 45 minutes, what to say out loud, what loses points.
- [References](en/references.md) — five books and sites worth your time, and what each one is actually for.

## How to practise

The method matters more than the material. All seven sessions assume it.

1. Read the theory and **retype each template once by hand**. No copy-paste.
2. For each problem, think on your own for 15 minutes. **State the brute force and its complexity first**, then optimise.
3. Stuck after 15 minutes: read the tier-1 hint at the end of the session, keep thinking.
4. Stuck after 30 minutes: read the tier-2 hint, or the solution.
5. **If you read a solution, close it and write the code from scratch** until it passes. Reading a solution teaches you nothing; reproducing it does.
6. Mark every problem where you needed a hint. **Redo those after 2–3 days.**

Memorise *templates*, not problems. There are about a dozen templates in this course and thousands of problems; the templates are what transfer.

A problem counts as learned only when you can rewrite it from scratch a few days later with no hints.

## Why this exists

I put this together while preparing for research-internship interviews. I hope it works as a starting system — a sensible order and a basic set of exercises — that helps you build the right instincts from the beginning when you approach an interview problem.

All code is Python 3 and was run before being published. If you find a mistake, open an issue.
