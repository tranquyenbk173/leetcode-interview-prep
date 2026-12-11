# The 45-minute playbook

The course teaches techniques. This page is about something else: how to spend the 45 minutes in the room. The two are separate skills, and plenty of people who can solve a problem at home lose points in an interview on process rather than on algorithms.

The scripted mock and the self-scoring checklist are in [session 7, part 6](07-dp-2d-backtracking-mock.md). This page is the reasoning behind that script.

## The six-step loop

Always in this order, even when you see the answer in the first second.

**1. Restate the problem in your own words (1–2 min).**
One sentence: "So I'm given an array of integers and I need the contiguous subarray with the largest sum — is that right?" If you have misread the problem, this is the only place where you find out before it costs you anything.

**2. Ask about constraints (1–2 min).**
Four questions are almost always worth asking:

- Roughly how large can n be?
- Can the input be empty? Are there negative numbers, or duplicates?
- Do I need to preserve the input array?
- If several answers are valid, can I return any of them?

The first decides the complexity you have to aim for (see the [constraints table](cheatsheet.md)). The other three are where most edge-case bugs come from.

**3. State the brute force with its complexity (2–3 min).**
"The brute force checks every pair, so O(n²)." This buys three things: it shows you understood the problem, it gives you a baseline to improve on, and if you run out of time you still have a solution to talk about. Do not skip it out of fear of looking slow. The interviewer wants to see the distance you travel.

**4. State the optimisation and why, then pause (2–3 min).**
"The wasteful part is that I recompute the same sum repeatedly. If I remember the sums I've already seen in a hash map, it's one pass, O(n)." Then stop talking for a beat. The interviewer will either nod or push you elsewhere — far cheaper than coding for twenty minutes in the wrong direction.

**5. Code, narrating as you go (15–20 min).**
Use meaningful variable names. Narrate intent, not syntax: "now I walk the array, and for each element I check whether its complement has been seen" — not "for i in range len nums".

**6. Trace by hand, then state the complexity (3–5 min).**
Take the smallest **non-trivial** example, walk through line by line, and write the variable values beside it. Then think through three edge cases: empty, one element, all elements equal. Finally state time and space complexity. Never say "I'm done" before tracing — otherwise the interviewer finds the bug for you, which reads very differently from you finding it yourself.

## When you get stuck

Being stuck is normal and costs nothing. Going silent costs a lot.

When you do not know how to proceed, **say what you are stuck on**: "I'm thinking greedy, but I'm not convinced it's correct — let me try to find a counterexample." That keeps you talking, and it gives the interviewer somewhere to hint. They usually want to hint, and they cannot if they do not know where you are stuck.

Three things worth trying, in order:

1. Shrink the problem. Solve n = 3 by hand and look for the pattern.
2. Interrogate the statement: which constraint have I not used yet? If the problem says "sorted array" and you have not used sortedness, that is almost certainly the thing to exploit.
3. Go back to the brute force and ask what it recomputes. The recomputed part always points at the technique: remembering it means a hash map or DP; discarding half of it means binary search.

## What loses points

Roughly in order of how often it happens:

1. **Coding before asking.** Typing at second 30. Saves two minutes, costs twenty when you have misread the problem.
2. **Long silences.** Thinking for five minutes and then announcing a conclusion. The interviewer cannot grade what they cannot see.
3. **Not tracing.** Saying "done" and letting the interviewer find the off-by-one.
4. **Getting the complexity wrong.** Three usual places: forgetting the cost of a sort, calling a nested loop with a `break` O(n), and ignoring the memory used by the recursion stack.
5. **Ignoring edge cases.** Empty, single element, all elements equal, negative values.
6. **Defending a wrong direction.** When the interviewer suggests something else, that is nearly always a signal. Listen to it rather than arguing for your original plan.
7. **Reciting a memorised solution.** It shows the moment you are asked "why is this `<=` and not `<`?" — which is exactly why this course makes you learn templates instead of problems.

## Phrases worth memorising

If the interview is in English, do not spend attention on phrasing while you are also thinking about algorithms. Have the scaffolding ready:

- "Let me make sure I understand the problem correctly."
- "What's the maximum size of n?" / "Can the input be empty?" / "Are there duplicates?"
- "The brute force is O(n²) because I'd check every pair. Let me think about how to do better."
- "The wasteful part is that I recompute the same sum, so I'll remember what I've seen in a hash map."
- "Before I code this, does that approach sound reasonable to you?"
- "Let me trace through a small example."
- "This runs in O(n log n) time and O(n) extra space."
- "I'm stuck on whether this greedy rule is correct — let me try to find a counterexample."

## Two closing points

**An interview is not competitive programming.** Nobody is grading typing speed or line count. They are grading whether you reach a solution systematically, whether you can say why it works, and whether you find your own bugs.

**One correct problem with good process beats two correct problems in silence.** If you have to choose between squeezing out a further optimisation and tracing carefully, trace.
