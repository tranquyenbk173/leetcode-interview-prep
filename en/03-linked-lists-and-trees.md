# Session 3 — Linked lists and trees (DFS/BFS)

This session covers two pointer-based structures: linked lists (three techniques) and binary trees (DFS and BFS). Same method as before: 15 minutes on your own, then tier-1 hints, then tier-2 at 30 minutes.

## 0. Warm-up

| Problem | Difficulty | Purpose |
| --- | --- | --- |
| [15. 3Sum](https://leetcode.com/problems/3sum/) | Medium | Redo from scratch without looking at your old code. Two days have passed since session 1. |
| [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Stack for expression evaluation, an extra from session 2 |
| [155. Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Data-structure design, an extra from session 2 |

For 3Sum, the goal is to finish within 15 minutes and pass on the first submit. If you cannot, mark it to redo once more in three days. Hints for 150 and 155 are at the end of session 2.

A habit specific to this session: **draw it on paper**. With linked lists and trees the bug is almost always a pointer aimed at the wrong place, and reading the code will not show it. Draw three or four nodes, then walk through line by line redrawing the arrows.

## 1. Linked list basics

A linked list is a chain of nodes, each holding a value and a pointer to the next node. Unlike an array, it has no index access: reaching the kth node means walking k steps from the front. In exchange, inserting or deleting at a known position is O(1) — just a couple of pointer changes.

LeetCode predefines the node, so you do not write it yourself:

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

Your function receives `head`, the first node, or `None` for an empty list. The last node has `next` equal to `None`.

The traversal template:

```python
cur = head
while cur:                 # stop after passing the last node
    print(cur.val)
    cur = cur.next
```

Two stopping conditions that are easily confused:

| Condition | When the loop ends, `cur` is | Use when |
| --- | --- | --- |
| `while cur:` | `None` | You need to process every node |
| `while cur.next:` | The last node | You need to stop at the last node to append |

The most common error in this whole session is `AttributeError: 'NoneType' object has no attribute 'next'`. It happens when you write `x.next` or `x.val` while `x` is `None`. Before every dot, ask yourself: can this variable be `None` here? In particular, `while cur.next:` requires `cur` to be non-`None` from the start, i.e. a non-empty list.

One Python point: `a = b` on a node does not copy the node; it makes `a` and `b` point at the same node. Change `a.next` and you see the change through `b` too.

## 2. Three linked-list techniques

Almost every linked-list interview problem is a combination of the following three.

### Dummy node

When building a new list, or when the head may be removed, create a fake node in front of `head`. Every real node then has a predecessor, and you do not need a special case for the head. For example, removing every node whose value equals `val`:

```python
def remove_value(head, val):
    dummy = ListNode(0, head)
    cur = dummy
    while cur.next:
        if cur.next.val == val:
            cur.next = cur.next.next   # skip past the node to delete
        else:
            cur = cur.next
    return dummy.next                  # the new head, possibly different
```

To delete a node you must stand at the node **before** it. That is why the code tests `cur.next` rather than `cur`. Always return `dummy.next`, not `head`, because the old `head` may have been deleted.

### Reversing a list

This is the one most worth memorising, because it is a sub-step of many harder problems. The idea: walk the list, and at each node flip the `next` arrow backwards.

```python
def reverse(head):
    prev = None
    cur = head
    while cur:
        nxt = cur.next     # 1. save the rest before cutting
        cur.next = prev    # 2. flip the arrow
        prev = cur         # 3. advance prev
        cur = nxt          # 4. advance cur
    return prev            # prev is the new head
```

Traced on `1 -> 2 -> 3`:

| After iteration | Reversed part (from `prev`) | Untouched part (from `cur`) |
| --- | --- | --- |
| Start | empty | 1 -> 2 -> 3 |
| 1 | 1 | 2 -> 3 |
| 2 | 2 -> 1 | 3 |
| 3 | 3 -> 2 -> 1 | empty |

Step 1 is the one people forget: flip the arrow before saving `cur.next` and you lose your way to the rest of the list.

### Fast and slow pointers

Both pointers start at the head; `slow` moves one step at a time, `fast` moves two. When `fast` reaches the end, `slow` is in the middle. For example, finding the middle node:

```python
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

The condition `fast and fast.next` needs both halves: `fast.next.next` is only safe when `fast` and `fast.next` are both non-`None`. The order matters too — `fast` must be checked first.

The technique has two further uses. Cycle detection: if there is a cycle, the fast pointer catches up with the slow one. Finding the kth node from the end: send one pointer k steps ahead, then advance both until the leading one reaches the end.

## 3. Tree basics and thinking recursively

A binary tree is a structure where each node has at most two children, left and right. LeetCode predefines it:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

The example used throughout this part:

```
        4
       / \
      2   6
     / \   \
    1   3   7
```

Terminology: the root is 4; the leaves are the nodes with no children, here 1, 3 and 7; the depth of the tree is the number of nodes on the longest root-to-leaf path, here 3. LeetCode writes this tree as `[4,2,6,1,3,null,7]`, listing it level by level, left to right.

**Thinking recursively.** Every subtree is itself a tree, so most tree problems are solved by answering three questions:

1. What is the answer for an empty tree (`None`)? This is the base case.
2. Assuming you have the answers for the left and right subtrees, what do you need from them?
3. How do you combine those two answers with the current node?

For example, counting the nodes of a tree: an empty tree has 0 nodes; a non-empty tree has 1 plus the counts of its two subtrees.

```python
def count(root):
    if not root:
        return 0
    return 1 + count(root.left) + count(root.right)
```

What you have to practise is **trusting the recursive call**: when you write `count(root.left)`, treat it as already returning the right answer, and worry only about the current node. Trying to follow every call in your head is the fastest way to get confused. If you need to check, tracing a one-node tree and a three-node tree is enough.

Complexity: each node is visited once, so time is O(n). Space is O(h) for the recursion stack, where h is the tree height: O(log n) if the tree is balanced, O(n) if it leans entirely to one side.

## 4. DFS on a tree

DFS goes deep down one branch before coming back, and recursion *is* DFS. Information can flow in two directions, and choosing the right one is the decisive step in every problem.

### Bottom-up: children return results to the parent

Use this when a node's answer depends on its subtrees. The `count` function in part 3 is of this kind. Another example, the sum of every value in the tree:

```python
def tree_sum(root):
    if not root:
        return 0
    return root.val + tree_sum(root.left) + tree_sum(root.right)
```

### Top-down: the parent passes information to children as a parameter

Use this when a node needs to know something about the path from the root to it. For example, checking whether any root-to-leaf path sums to `target`, passing the remaining amount downwards:

```python
def has_path_sum(root, target):
    if not root:
        return False
    remaining = target - root.val
    if not root.left and not root.right:      # root is a leaf
        return remaining == 0
    return has_path_sum(root.left, remaining) or has_path_sum(root.right, remaining)
```

The leaf test is `not root.left and not root.right`. Testing only `not root` is not enough, because a node with one child also has a `None` on one side without being a leaf.

### The three traversal orders

They differ only in when the current node is processed relative to the two recursive calls.

| Order | Current node processed | Result on the example tree |
| --- | --- | --- |
| Preorder | Before both children | 4, 2, 1, 3, 6, 7 |
| Inorder | Between left and right child | 1, 2, 3, 4, 6, 7 |
| Postorder | After both children | 1, 3, 2, 7, 6, 4 |

```python
def inorder(root, out):
    if not root:
        return
    inorder(root.left, out)
    out.append(root.val)       # move this line up for preorder, down for postorder
    inorder(root.right, out)
```

### Binary search tree (BST)

A BST is a binary tree with an extra constraint: every value in the left subtree is smaller than the node, every value in the right subtree is larger. The example tree in part 3 is a BST. Two properties to remember:

- An inorder traversal of a BST produces an increasing sequence. The table above shows it.
- Searching a BST is like binary search: compare with the current node and go left or right, costing O(h).

The constraint is about **every** node in the subtree, not just the direct children. That is the trap in the Validate BST problem in the practice set.

## 5. BFS on a tree

BFS visits the tree level by level, from the root down. Use it when the problem talks about levels, about distance from the root, or about the node closest to the root satisfying some condition. BFS uses a queue instead of recursion.

```python
from collections import deque

def level_sums(root):
    if not root:
        return []
    res = []
    queue = deque([root])
    while queue:
        level_sum = 0
        for _ in range(len(queue)):        # number of nodes on the current level
            node = queue.popleft()
            level_sum += node.val
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        res.append(level_sum)
    return res
```

On the example tree the result is `[4, 8, 11]`.

Three details make this template work:

- **`for _ in range(len(queue))`** is what separates the levels. `len(queue)` is evaluated once when the `for` begins, and equals the number of nodes on the current level. Children appended during the iteration belong to the next level and are not mixed in.
- **Use `deque` and `popleft()`**, not `list.pop(0)`. Removing from the front of a list costs O(n); `popleft` is O(1).
- **Check `if node.left` before appending**, so the queue never contains `None`.

Time complexity is O(n). Space is O(w), where w is the number of nodes on the widest level, which can reach n/2.

**Choosing DFS or BFS.** Many problems admit both. Choose BFS when the answer is tied to levels or you need the node nearest the root. Choose DFS when the answer is tied to root-to-leaf paths or to whole subtrees, because the recursive code is shorter.

## 6. Recognising the pattern

| Signal in the problem | First technique to consider |
| --- | --- |
| Build a new list, merge two lists, the head may be removed | Dummy node |
| Reverse a list or a segment, check for a palindrome | Reversal with `prev`, `cur`, `nxt` |
| Middle node, cycle detection, kth node from the end | Fast and slow pointers, or two pointers k steps apart |
| Depth, node count, balanced, diameter | Bottom-up DFS |
| Root-to-node path sums, a constraint set by ancestors | Top-down DFS, passing a parameter |
| Level by level, right-side view, minimum depth | BFS by level |
| BST, kth smallest, validation | Inorder gives a sorted sequence, or pass an allowed range |
| Two identical trees, symmetric tree | Recurse on two nodes at once |

## 7. Practice problems

This session has five main problems because the first three are Easy and short. Hints are in part 9.

| # | Problem | Difficulty | Technique practised | Target complexity |
| --- | --- | --- | --- | --- |
| 1 | [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Dummy node | O(n + m) |
| 2 | [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Fast and slow pointers | O(n) time, O(1) space |
| 3 | [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Bottom-up DFS | O(n) |
| 4 | [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS by level | O(n) |
| 5 | [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | Top-down DFS | O(n) |

Extra problems for a reinforcement session:

| Problem | Difficulty | Technique practised |
| --- | --- | --- |
| [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Rewrite the reversal template from memory |
| [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Medium | Dummy node plus two pointers n steps apart |
| [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | Medium | Dummy node, handling the carry |
| [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Basic recursion |
| [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) | Medium | BFS by level |
| [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium | Bottom-up DFS returning a node |

For problem 98, before coding, draw a tree in which every node is correct relative to its two direct children but the whole tree is still not a BST. If you can draw it, you have understood the trap.

## 8. End-of-session self-check

- [ ] Why must you return `dummy.next` rather than `head` when using a dummy node?
- [ ] In the reversal template, what breaks if you drop the line `nxt = cur.next`?
- [ ] Why is the fast-pointer condition `fast and fast.next`, and why does the order of the two halves matter?
- [ ] What are the three questions to answer when writing a recursive function on a tree?
- [ ] When does information need to flow top-down rather than bottom-up?
- [ ] What does the line `for _ in range(len(queue))` accomplish in BFS?
- [ ] Rewrite from memory: list reversal and BFS by level.

## 9. Hints (only after trying on your own)

Read tier 1 after 15 minutes, tier 2 after 30.

**21. Merge Two Sorted Lists**

- Tier 1: create a dummy node and a `tail` pointer at the end of the result list. Which node do you append at each step?
- Tier 2: while both lists have nodes, append the one with the smaller value to `tail.next`, advance that list and advance `tail`. When one list runs out, attach the whole remainder of the other with a single assignment. Return `dummy.next`.

**141. Linked List Cycle**

- Tier 1: if the list has a cycle, what happens to a fast and a slow pointer after enough steps?
- Tier 2: use the loop from the `middle` function. After each move, if `slow is fast` there is a cycle. The loop ending normally means there is none. Compare nodes with `is`, not by `val`.

**104. Maximum Depth of Binary Tree**

- Tier 1: answer the three questions from part 3 for this problem.
- Tier 2: an empty tree has depth 0. A non-empty tree has depth 1 plus the larger of its two subtree depths.

**102. Binary Tree Level Order Traversal**

- Tier 1: the template in part 5 computes a sum per level. What does this problem need in place of the sum?
- Tier 2: at the start of each level create an empty list, append each node's `node.val` into it, and at the end of the level append that list to the result. Remember the empty-tree case.

**98. Validate Binary Search Tree**

- Tier 1: comparing each node with its two direct children is not enough. Each node is constrained by all of its ancestors; which two numbers can that constraint be packed into and passed down?
- Tier 2: write a helper taking `(node, low, high)`, meaning the node's value must lie in the open interval from `low` to `high`. An empty node is valid. Going left, `high` becomes `node.val`; going right, `low` becomes `node.val`. Start with negative and positive infinity. Alternative: do an inorder traversal and check the sequence is strictly increasing.

**Extra problems, tier 1 only**

- 206: this is exactly the template in part 2; rewrite it without looking.
- 19: dummy node, send one pointer n steps ahead and then advance both; the trailing one stops just before the node to remove.
- 2: dummy node and a carry variable; loop while either list has nodes or there is still a carry.
- 226: swap the two children of the current node, then recurse into both.
- 199: BFS by level, take the last node of each level.
- 236: the function returns the node it found in a subtree. If both sides return non-`None`, the current node is the answer.
