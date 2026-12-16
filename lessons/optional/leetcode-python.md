# Optional Track 1: Python LeetCode-Style Interview Drills

**Outside the 65 core hours.** One 30-minute timed drill a week to build Python interview fluency using the standard library. In a bad week, skip it without guilt.

> **Framing:** These are **timed interview drills using idiomatic Python stdlib** (`heapq`, `collections.Counter`, `collections.deque`, `bisect`, `functools.cache`), **not** from-scratch CS data structure reimplementations. In a 2027 FDE coding screen, interviewers expect you to reach for Python's built-in primitives cleanly and spend your time on problem decomposition, invariants, and edge cases — not writing a binary heap class by hand.

## 30-minute drill protocol

1. **0–5 min — Plan on paper (no AI, no autocomplete):** State the brute-force complexity, identify the pattern and Python stdlib primitive, and walk through one small example plus two edge cases.
2. **5–20 min — Code in Python:** Write a clean, typed solution in a local script or editor. Run against the example and edge cases.
3. **20–25 min — Complexity & invariants:** State time/space complexity aloud and verify off-by-one boundaries (empty input, single element, duplicates, negative numbers).
4. **25–30 min — Idiomatic Python pass:** Compare against a clean Pythonic solution (e.g., list/dict comprehensions, `enumerate`, `zip`, `heapq.nlargest`, `Counter.most_common`, `deque.popleft`). Note one Python idiom you missed.

## Java / Scala → Python stdlib quick reference

| Java / Scala | Idiomatic Python stdlib | Reference |
|---|---|---|
| `PriorityQueue<T>` | `heapq` (min-heap functions on a `list`; negate values or use `(key, item)` tuples for max-heap) | 📖 [heapq](https://docs.python.org/3/library/heapq.html) |
| `Map<K, Long>` frequency count | `collections.Counter` (`most_common(k)`, `+`, `-` multiset ops) | 📖 [Counter](https://docs.python.org/3/library/collections.html#collections.Counter) |
| `ArrayDeque<T>` | `collections.deque` (`append`, `popleft`, `maxlen`) | 📖 [deque](https://docs.python.org/3/library/collections.html#collections.deque) |
| `computeIfAbsent` | `collections.defaultdict(list)` / `defaultdict(int)` | 📖 [defaultdict](https://docs.python.org/3/library/collections.html#collections.defaultdict) |
| `Arrays.binarySearch` / `Collections.binarySearch` | `bisect.bisect_left` / `bisect_right` | 📖 [bisect](https://docs.python.org/3/library/bisect.html) |
| Memoization map | `@functools.cache` (unbounded) or `@functools.lru_cache` | 📖 [functools.cache](https://docs.python.org/3/library/functools.html#functools.cache) |
| `Stream` combinators | `itertools` (`accumulate`, `groupby`, `islice`, `product`) | 📖 [itertools](https://docs.python.org/3/library/itertools.html) |

## 13-week rotation (1 drill / week, 30 min each)

| Week | Pattern | Python stdlib focus | Primary drill | Stretch drill (if fast) |
|---|---|---|---|---|
| 1 | Hash maps & `Counter` | `Counter`, `defaultdict(list)` | ⌨️ [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | ⌨️ [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) |
| 2 | Heaps (`heapq`) | `heapq.heappush`, `heappop`, `heapify` | ⌨️ [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | ⌨️ [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) |
| 3 | Two pointers | Index manipulation, tuple unpacking | ⌨️ [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | ⌨️ [3Sum](https://leetcode.com/problems/3sum/) |
| 4 | Sliding window | `Counter` / `dict` window state | ⌨️ [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | ⌨️ [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) |
| 5 | Binary search | `bisect_left`, search on answer space | ⌨️ [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | ⌨️ [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) |
| 6 | Stacks (monotonic & parsing) | `list` as stack (`append`/`pop`), `enumerate` | ⌨️ [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | ⌨️ [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) |
| 7 | Queues & `collections.deque` | `deque` monotonic queue, `popleft` | ⌨️ [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | ⌨️ [LRU Cache](https://leetcode.com/problems/lru-cache/) |
| 8 | Linked lists | Dummy sentinel node, fast/slow pointers | ⌨️ [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | ⌨️ [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) |
| 9 | Trees (DFS & BST) | Recursion, `deque` level-order traversal | ⌨️ [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | ⌨️ [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) |
| 10 | Graphs — DFS / BFS | `defaultdict(list)`, `deque`, `set` visited | ⌨️ [Number of Islands](https://leetcode.com/problems/number-of-islands/) | ⌨️ [Course Schedule](https://leetcode.com/problems/course-schedule/) |
| 11 | Intervals | `list.sort(key=lambda x: x[0])`, `heapq` | ⌨️ [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | ⌨️ [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) |
| 12 | Backtracking | Path list push/pop, slicing copies | ⌨️ [Combination Sum](https://leetcode.com/problems/combination-sum/) | ⌨️ [Word Search](https://leetcode.com/problems/word-search/) |
| 13 | Dynamic programming | `@functools.cache` top-down → bottom-up | ⌨️ [Coin Change](https://leetcode.com/problems/coin-change/) | ⌨️ [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) |

## Python interview gotchas for Java/Scala devs

- **No mutable default arguments:** Write `def f(seen: set[int] | None = None):` — never `seen=set()`.
- **Integer division with negatives:** `-3 // 2` is `-2` (floor division), whereas Java's `-3 / 2` is `-1` (truncate toward zero). Use `int(a / b)` when truncating toward zero (e.g., Reverse Polish Notation).
- **Recursion depth:** Python's default recursion limit is 1,000 (`sys.getrecursionlimit()`). Prefer iterative DFS/BFS on deep graphs or set `sys.setrecursionlimit(...)` explicitly if needed.
- **Heap tuple tie-breaking:** `heapq` compares tuple elements left to right. If the second element is a non-comparable object (like a `ListNode`), insert a monotonic counter `(priority, idx, node)` so Python never compares two `ListNode` instances.
- **Strings are immutable:** Accumulate characters in a `list[str]` and finish with `"".join(parts)` rather than `+=` in a loop.
