# Coding Interview Cheat Sheet: 15 Patterns, a Decision Tree, and Complexity Budgets to Review Before Your Interview (Plus When a Free Cheat Sheet Isn't Enough)

If your interview is days away, the highest-value thing to review is a coding interview cheat sheet organized by pattern: 15 patterns cover the vast majority of problems at big tech companies, and each one comes with a recognition trigger, a template, and a time complexity target. This article condenses exactly that, plus a decision tree for "I see a new problem, which method do I pick," the complexity budgets interviewers actually expect, and a live-interview checklist. At the end, I'll compare whether a free cheat sheet is enough for you, with AlgoMonster's current plans (Free, Pro Yearly $99, Pro Lifetime $189 as of the October 2026 pricing page) laid out in a table.

> **Quick pick:** if you already know the core patterns and just need a pre-interview refresher, work through this page and skip paying for anything. If you're earlier in prep and still freeze when a new problem doesn't match a template, a pattern-first course like AlgoMonster is the structured option. 👉 [Check AlgoMonster's current Pro plans and prices](https://algo.monster/subscribe?fpr=li69)

## 15 Patterns: The Core of Any Coding Interview Cheat Sheet

The pattern list below follows the breakdown published on techinterview.org, which claims these 15 patterns cover 90%+ of coding interview problems at top tech companies. That's their own figure, not an independent measurement, but the list overlaps heavily with what other sites and courses teach. Each row tells you how to recognize the pattern, the template, and the complexity you should aim for.

| Pattern | Recognize it by | Approach | Complexity | Classic problems |
| --- | --- | --- | --- | --- |
| Two Pointers (opposite ends) | Sorted array, find a pair or triplet | Move ends inward based on comparison | O(N) | Two Sum II, 3Sum, Container With Most Water |
| Fast/Slow Pointers | Linked list cycle, find middle, in-place edits | Slow moves 1, fast moves 2 | O(N) | Linked List Cycle, Move Zeroes |
| Sliding Window (fixed) | Compute over every size-K subarray | Maintain window state, slide right | O(N) | Max Sum Subarray of Size K |
| Sliding Window (variable) | Longest/shortest subarray meeting a condition | Expand right, shrink left | O(N) | Longest Substring Without Repeating, Min Window Substring |
| Prefix Sum | Range sum queries, subarray sum = K | prefix[r+1] – prefix[l] | O(N) | Subarray Sum Equals K |
| Binary Search | Sorted input, or "minimize the maximum" | Binary search on index or answer space | O(log N) | Search in Rotated Array, Koko Eating Bananas |
| Heap | Top-K, merge K sorted lists, running median | Maintain a size-K heap | O(N log K) | Kth Largest Element, Merge K Lists |
| Monotonic Stack | Next greater/smaller element | Push, pop when order breaks | O(N) | Daily Temperatures, Largest Rectangle in Histogram |
| Hash Map | Counting, finding complements, grouping | One pass with a map | O(N) | Two Sum, Group Anagrams |
| Trie | Prefix matching, autocomplete, word grids | Insert words, walk prefixes | O(L) per operation | Implement Trie, Word Search II |
| BFS | Unweighted shortest path, level order, multi-source spread | Queue + visited set | O(V+E) | Rotting Oranges, Word Ladder |
| DFS / Backtracking | "Find all" permutations, combinations, constraints | Choose, explore, unchoose | O(branch^depth) | Permutations, N-Queens |
| Dynamic Programming | Optimal substructure + overlapping subproblems | Define state, transition, base cases | Varies | Coin Change, Edit Distance |
| Union-Find | Incremental connectivity, undirected cycle detection | Union by rank + path compression | ~O(1) | Accounts Merge, Redundant Connection |
| Greedy | Local optimal equals global optimal, interval scheduling | Sort by a criterion, then act | O(N log N) | Merge Intervals, Jump Game |

One practice rule worth copying from the same source: do 3–5 problems per pattern until recognition is automatic. Their exact line on limits applies here too: "The pattern tells you the template; adapting the template to the specific problem is where your skill shows."

## A Decision Tree: What to Ask When You See a New Problem

Recognition is the bottleneck for most people, so run these questions in order before writing any code:

1. Arrays or strings? Try hash map for complements and grouping, two pointers if sorted, sliding window for subarrays, prefix sum for range queries.
2. Trees? DFS for traversal, validation, and paths; BFS for level order or shortest path.
3. Graphs? BFS for shortest path, DFS for cycles and traversal, Union-Find for connectivity, Dijkstra for weighted, topological sort for dependencies.
4. "Minimize the maximum" or "maximize the minimum"? Binary search on the answer.
5. "Find all possible"? Backtracking.
6. "Find top-K" or "merge sorted lists"? Heap. (If order doesn't matter, QuickSelect averages O(n).)
7. "Next greater/smaller element"? Monotonic stack.
8. Scheduling or intervals? Greedy, usually after sorting by end time.
9. Prefix matching? Trie.
10. "Max/min subarray" or counting ways? DP. Identify the state first.

Two fallbacks from the same cheat-sheet tradition: when nothing looks obvious, reach for a map or set for O(1) lookups, or sort the input first to unlock two pointers and grouping. And if recursion isn't allowed, simulate it with an explicit stack.

## Complexity Budgets: How Big Can N Be?

This is the part most cheat sheets skip, and it changes how you judge your own solution. A rule of thumb that circulates widely: O(log n) solutions can handle inputs around 10⁹, O(n) around 10⁸, and O(n log n) around 10⁶. Put concretely: **if your solution is O(N²) and the input is 10⁵, you need to optimize; if it's O(N log N) and the input is 10⁶, you're fine.**

Targets for interviews: O(N) or O(N log N) for array and string problems, O(V+E) for graphs, O(N·M) for two-string DP. A compact reference:

- O(1): hash map lookup, heap peek, array access
- O(log N): binary search, heap push/pop
- O(N log N): sorting
- O(N²): nested loops, naive LIS, all pairs
- O(2^N): subsets and bitmask DP; O(N!) for permutations
- O(N·2^N): TSP-style bitmask DP

And state the time and space complexity of your solution out loud. Candidates who don't get marked down for their code sometimes get marked down for never mentioning it.

## The Live Interview Checklist

Interviewers grade communication as much as code. These behaviors come straight from interview prep documents maintained by working engineers:

1. Clarify the problem before touching the keyboard. Don't jump into code; think and discuss.
2. Don't go silent. If you need a moment, say "Can I think for a second?" and keep thinking out loud.
3. Multiply the examples and list corner cases (empty input, duplicates, large input).
4. Get agreement before coding: "Does this strategy seem good? Should I start coding?"
5. Walk through at least two examples, state the brute force first, and estimate worst-case time and space before writing.
6. When optimizing, either swap the data structure (hash map, stack, queue, heap) or change the approach (recursion, greedy, DP, divide and conquer).
7. Run your code against every example, then check corner cases.

For optimization hunts, use the B.U.D. scan: look for **Bottlenecks**, **Unnecessary work**, and **Duplicated work** in your best idea. And remember the common space/time tradeoffs: a hash table or frequency array often buys O(n) time for O(n) space.

## What a Free Cheat Sheet Can't Fix

Here's the honest limit of every coding interview cheat sheet, including this one. Recognition gets you halfway; the other half is adapting a template to a problem that's slightly off-template, and that skill only comes from doing problems. An author with 15+ years as a FAANG engineer and interviewer put the failure mode plainly: candidates who struggle tend to focus too much on learning the "tricks" instead of the fundamentals underneath them. If you already know two pointers, sliding windows, and BFS cold, more cheat sheets add almost nothing. If reading a pattern list and recognizing it in the wild are still two different things for you, that gap is what structured pattern training targets.

## AlgoMonster Pricing: All Three Plans

AlgoMonster (algo.monster) sells a pattern-based interview course: text lessons organized by pattern, reusable code templates, a decision flowchart, an in-browser IDE with an AI assistant that explains selected code and debugs submissions, plus LeetCode editorials, company interview guides, and bundled courses (Foundation, Low-Level Design, LLM Fundamentals, Agentic Workflows). Its own subscribe page describes Pro access as including Core Patterns, Company Question Banks, AI Coding Interviews, and free updates to that content.

Here's the full pricing as listed on its site in October 2026:

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Flowchart and a sample of content; templates, company OAs and most lessons stay locked | $0 | Free forever | [Start with the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | Full library: patterns, templates, speedrun drills, AI IDE, company guides, bundled courses | $99 (listed at 50% off) | Per year | [Open Pro Yearly at $99](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same full access, no renewals ever | $189 (listed at 50% off) | One-time | [Open Pro Lifetime at $189](https://algo.monster/subscribe?fpr=li69) |

Several caveats matter before you click buy:

- **There is no monthly plan.** Paid access means committing to at least a year, or going Lifetime.
- **The 50%-off banner has no stated end date**, and AlgoMonster's own pages have disagreed with each other: one of its comparison posts lists the annual price as $119 while the pricing page shows $99. A March 2026 third-party breakdown listed Pro Yearly between $119 and $299 and Lifetime at $459, noting prices swing with seasonal sales; a 2024 Reddit thread reported the yearly plan discounted to $89 from $297. Treat any price here as that day's price and confirm at checkout.
- **Not everything is in the membership.** Partner courses like Quant Interview Prep are sold separately, and live bootcamps only get a member discount.
- **I could not verify a refund policy** on the pages reviewed. If a money-back guarantee matters to you, check the terms at checkout before paying rather than assuming one exists.

On whether it works: an October 2026 third-party review concludes it's worth paying for if you still need to learn the core DSA patterns, and not worth it if you already know them and mainly want recent company questions. Reddit users in the LeetCode community consistently praise the templates and flowchart for making recursion, BFS, DFS, and memoization click, with several describing it as a textbook they pair with LeetCode practice. The skeptical comments exist too, including one user flagging an example problem they found incorrect. AlgoMonster's own page features longer success stories, like a 42-year-old returner who credits it with landing a role at Amazon Alexa, but that's the company's own site, so weigh it accordingly. 👉 [See AlgoMonster's full Pro content list](https://algo.monster/subscribe?fpr=li69)

## FAQ

**Is a cheat sheet enough to pass a coding interview?**
A cheat sheet solves recognition, which is genuinely half the problem. It can't solve adaptation, and interviewers watch how you communicate, estimate complexity, and handle hints. Use the cheat sheet for recognition, then do 3–5 problems per pattern until picking a method feels automatic.

**Which language should I use for interview prep?**
Python is the most common choice because its core operations are fast to write and have predictable costs: list append/pop are O(1), sorting is O(n log n), dictionary lookups average O(1), and heapq push/pop are O(log n). Whatever you pick, know those costs, since you'll be asked to state complexity.

**Is AlgoMonster worth the money?**
If you're still building pattern fundamentals and prefer text and diagrams over video walkthroughs, the $99 yearly or $189 lifetime price is reasonable for what's bundled. If you already know the patterns and need company-specific recent questions, most of your money would go toward features you don't need; free pattern lists plus a grind on a practice platform will serve you better.

## Which One Should You Pick

Interview within a week and the patterns above look familiar? Don't buy anything; print this page, do a few problems per pattern, and rehearse the live-interview checklist. Still learning the patterns, or you freeze on unfamiliar problems? Pro Yearly at $99 covers a full prep cycle; choose Pro Lifetime at $189 if you want to avoid renewals entirely or expect a longer job search. Before paying, confirm two things on the checkout page: today's actual price (AlgoMonster's listings have moved between sales) and the refund terms, since I couldn't verify a policy either way. 👉 [Check AlgoMonster's current pricing and plans](https://algo.monster/subscribe?fpr=li69)
