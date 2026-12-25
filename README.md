# Python algorithms through worked examples

A useful question to ask of a loop is **what information must survive the next iteration?** In [Two Sum](1-100q/TwoSum.py), the answer is the index of each number already seen. In a [sliding window](1-100q/03.py), it is the earliest position where a valid substring can still begin.

This fork of [Garvit244/Leetcode](https://github.com/Garvit244/Leetcode) adds a step-by-step explanation to Two Sum. The index below links to the Python files in this snapshot, including the supporting string algorithms in [Extra](Extra/).

## Two Sum, one pass

```mermaid
flowchart TD
    A["Read the next value and index"] --> B["Subtract the value from the target"]
    B --> C{"Complement already seen?"}
    C -->|Yes| D["Return the current and earlier indices"]
    C -->|No| E["Remember this value and its index"]
    E --> A
```

With `[2, 7, 11, 15]` and a target of `9`, the first lookup asks for `7`. The dictionary is empty, so the loop stores the index of `2`. At the next iteration it finds `2` and returns **`[1, 0]`**. Checking before inserting also handles `[3, 3]` with a target of `6` because the two indices must be different.

To try both cases, open the file in a Python 3 session from the repository root.

```sh
python3 -i 1-100q/TwoSum.py
```

```python
assert Solution().twoSum([2, 7, 11, 15], 9) == [1, 0]
assert Solution().twoSum([3, 3], 6) == [1, 0]
```

For the single-solution problem, average constant-time dictionary operations give **O(n)** expected time with up to **O(n)** additional storage.

## Three ways to extend the idea

- [3Sum](1-100q/15.py) sorts the input, fixes one value and moves two pointers to find the other two. Check how the final set removes duplicate triplets.
- [Longest substring without repeats](1-100q/03.py) stores the position after each character. Trace `abba` to see why the left boundary can only move forward.
- [Suffix array](Extra/suffix_array.py) and [longest common prefix](Extra/lcp.py) work together. Ordering suffixes first makes it possible to compare neighboring strings.

## Browse by problem number

These are individual exercises. Some assume LeetCode’s node classes or older Python syntax. The index distinguishes prompt-only files and labels a few entries by their actual method when a filename and problem disagree.

<details>
<summary>1–99 · 70 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | [Python](1-100q/TwoSum.py) |
| 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [Python](1-100q/03.py) |
| 4 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | [Python](1-100q/4.py) |
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | [Python](1-100q/05.py) |
| 6 | [ZigZag Conversion](https://leetcode.com/problems/zigzag-conversion/) | [Python](1-100q/06.py) |
| 8 | String to Integer | [Python](1-100q/8.py) |
| 10 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | [Python](1-100q/10.py) |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | [Python](1-100q/11.py) |
| 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix) | [Python](1-100q/14.py) |
| 15 | [3Sum](https://leetcode.com/problems/3sum/) | [Python](1-100q/15.py) |
| 16 | [3Sum Closest](https://leetcode.com/problems/3sum-closest/) | [Python](1-100q/16.py) |
| 17 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | [Python](1-100q/17.py) |
| 18 | [4Sum](https://leetcode.com/problems/4sum/) | [Python](1-100q/18.py) |
| 19 | [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | [Python](1-100q/19.py) |
| 22 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | [Python](1-100q/22.py) |
| 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | [Python](1-100q/23.py) |
| 24 | [Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) | [Python](1-100q/24.py) |
| 25 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | [Python](1-100q/25.py) |
| 26 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | [Python](1-100q/26.py) |
| 30 | [Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) | [Python](1-100q/30.py) |
| 31 | [Next Permutation](https://leetcode.com/problems/next-permutation/) | [Python](1-100q/31.py) |
| 32 | [Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/) | [Python](1-100q/32.py) |
| 33 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | [Python](1-100q/33.py) |
| 34 | [Search for a Range](https://leetcode.com/problems/search-for-a-range/) | [Python](1-100q/34.py) |
| 36 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku) | [Python](1-100q/36.py) |
| 38 | [Count and Say](https://leetcode.com/problems/count-and-say/) | [Python](1-100q/38.py) |
| 39 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | [Python](1-100q/39.py) |
| 40 | [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | [Python](1-100q/40.py) |
| 41 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | [Python](1-100q/41.py) |
| 42 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | [Python](1-100q/42.py) |
| 44 | [Wildcard Matching](https://leetcode.com/problems/wildcard-matching/) | [Python](1-100q/44.py) |
| 45 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | [Python](1-100q/45.py) |
| 46 | [Permutations](https://leetcode.com/problems/permutations/) | [Python](1-100q/46.py) |
| 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | [Python](1-100q/48.py) |
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | [Python](1-100q/53.py) |
| 54 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | [Python](1-100q/54.py) |
| 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | [Python](1-100q/56.py) |
| 57 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | [Python](1-100q/57.py) |
| 60 | [Permutation Sequence](https://leetcode.com/problems/permutation-sequence/) | [Python](1-100q/60.py) |
| 61 | [Rotate List](https://leetcode.com/problems/rotate-list/) | [Python](1-100q/61.py) |
| 62 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | [Python](1-100q/62.py) |
| 63 | [Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) | [Python](1-100q/63.py) |
| 64 | [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | [Python](1-100q/64.py) |
| 65 | [Valid Number](https://leetcode.com/problems/valid-number/) | [Python](1-100q/65.py) |
| 66 | [Plus One](https://leetcode.com/problems/plus-one/) | [Python](1-100q/66.py) |
| 67 | [Add Binary](https://leetcode.com/problems/add-binary/) | [Python](1-100q/67.py) |
| 70 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | [Python](1-100q/70.py) |
| 71 | [Simplify Path](https://leetcode.com/problems/simplify-path/) | [Python](1-100q/71.py) |
| 72 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | [Python](1-100q/72.py) |
| 73 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | [Python](1-100q/73.py) |
| 74 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | [Python](1-100q/74.py) |
| 75 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | [Python](1-100q/75.py) |
| 78 | [Subsets](https://leetcode.com/problems/subsets/) | [Python](1-100q/78.py) |
| 79 | [Word Search](https://leetcode.com/problems/word-search/) | [Python](1-100q/79.py) |
| 80 | [Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) | [Python](1-100q/80.py) |
| 81 | [Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) | [Python](1-100q/81.py) |
| 82 | [Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) | [Python](1-100q/82.py) |
| 83 | [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | [Python](1-100q/83.py) |
| 85 | [Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) | [Python](1-100q/85.py) |
| 86 | [Partition List](https://leetcode.com/problems/partition-list/) | [Python](1-100q/86.py) |
| 87 | [Scramble String](https://leetcode.com/problems/scramble-string/) | [Python](1-100q/87.py) |
| 90 | [Subsets II](https://leetcode.com/problems/subsets-ii/) | [Python](1-100q/90.py) |
| 91 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | [Python](1-100q/91.py) |
| 92 | [Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | [Python](1-100q/92.py) |
| 93 | [Restore IP Addresses](https://leetcode.com/problems/restore-ip-addresses/) | [Python](1-100q/93.py) |
| 94 | [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal) | [Python](1-100q/94.py) |
| 95 | [Unique Binary Search Trees II](https://leetcode.com/problems/unique-binary-search-trees-ii/) | [Python](1-100q/95.py) |
| 97 | [Interleaving String](https://leetcode.com/problems/interleaving-string/) | [Python](1-100q/97.py) |
| 98 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | [Python](1-100q/98.py) |
| 99 | [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree) | [Python](1-100q/99.py) |

</details>

<details>
<summary>100–199 · 51 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 100 | [Same Tree](https://leetcode.com/problems/same-tree/) | [Python](100-200q/100.py) |
| 101 | [Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) | [Python](100-200q/101.py) |
| 102 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | [Python](100-200q/102.py) |
| 103 | [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | [Python](100-200q/103.py) |
| 105 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | [Python](100-200q/105.py) |
| 106 | [Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) | [Python](100-200q/106.py) |
| 107 | [Binary Tree Level Order Traversal II](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/) | [Python](100-200q/107.py) |
| 108 | [Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | [Python](100-200q/108.py) |
| 111 | [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | [Python](100-200q/111.py) |
| 112 | [Path Sum](https://leetcode.com/problems/path-sum/) | [Python](100-200q/112.py) |
| 113 | [Path Sum II](https://leetcode.com/problems/path-sum-ii/) | [Python](100-200q/113.py) |
| 115 | [Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) | [Python](100-200q/115.py) |
| 116 | [Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/) | [Python](100-200q/116.py) |
| 117 | [Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/) | [Python](100-200q/117.py) |
| 118 | [Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/) | [Python](100-200q/118.py) |
| 119 | [Pascal's Triangle II](https://leetcode.com/problems/pascals-triangle-ii/) | [Python](100-200q/119.py) |
| 120 | [Triangle](https://leetcode.com/problems/triangle/) | [Python](100-200q/120.py) |
| 123 | [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | [Python](100-200q/123.py) |
| 124 | Binary Tree Maximum Path Sum | [Python](100-200q/124.py) |
| 125 | Distinct subsequences (`numDistinct`) | [Python](100-200q/125.py) |
| 127 | [Word Ladder](https://leetcode.com/problems/word-ladder/) | [Python](100-200q/127.py) |
| 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | [Python](100-200q/128.py) |
| 129 | [Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers/) | [Python](100-200q/129.py) |
| 130 | [Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | [Python](100-200q/130.py) |
| 131 | [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | [Python](100-200q/131.py) |
| 132 | [Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/) | [Python](100-200q/132.py) |
| 134 | [Gas Station](https://leetcode.com/problems/gas-station/) | [Python](100-200q/134.py) |
| 139 | [Word Break](https://leetcode.com/problems/word-break/) | [Python](100-200q/139.py) |
| 140 | Word Break II | [Python](100-200q/140.py) |
| 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | [Python](100-200q/141.py) |
| 142 | [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | [Python](100-200q/142.py) |
| 143 | [Reorder List](https://leetcode.com/problems/reorder-list/) | [Python](100-200q/143.py) |
| 144 | [Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) | [Python](100-200q/144.py) |
| 145 | [Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/) | [Python](100-200q/145.py) |
| 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/description/) | [Python](100-200q/146.py) |
| 147 | [Insertion Sort List](https://leetcode.com/problems/insertion-sort-list/) | [Python](100-200q/147.py) |
| 148 | [Sort List](https://leetcode.com/problems/sort-list/) | [Python](100-200q/148.py) |
| 150 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | [Python](100-200q/150.py) |
| 152 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | [Python](100-200q/152.py) |
| 153 | Find Minimum in Rotated Sorted Array | [Python](100-200q/153.py) |
| 155 | [Min Stack](https://leetcode.com/problems/min-stack/) | [Python](100-200q/155.py) |
| 159 | [Longest Substring Which Contains 2 Unique Characters](https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters) | [Python](100-200q/159.py) |
| 160 | [Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) | [Python](100-200q/160.py) |
| 162 | [Find Peak Element](https://leetcode.com/problems/find-peak-element/) | [Python](100-200q/162.py) |
| 163 | [Missing Ranges](https://leetcode.com/problems/missing-ranges) | [Python](100-200q/163.py) |
| 170 | [Two Sum III - Data structure design](https://leetcode.com/problems/two-sum-iii-data-structure-design) | [Python](100-200q/170.py) |
| 173 | [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator) | [Python](100-200q/173.py) |
| 179 | [Largest Number](https://leetcode.com/problems/largest-number/) | [Python](100-200q/179.py) |
| 190 | Reverse Bits | [Python](100-200q/190.py) |
| 191 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | [Python](100-200q/191.py) |
| 199 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view) | [Python](100-200q/199.py) |

</details>

<details>
<summary>200–299 · 29 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | [Python](200-300q/200.py) |
| 203 | Count primes (`countPrimes`) | [Python](200-300q/203.py) |
| 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | [Python](200-300q/206.py) |
| 207 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | [Python](200-300q/207.py) |
| 208 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | [Python](200-300q/208.py) |
| 210 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | [Python](200-300q/210.py) |
| 212 | Word Search II | [Python](200-300q/212.py) |
| 215 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | [Python](200-300q/215.py) |
| 218 | The Skyline Problem | [Python](200-300q/218.py) |
| 226 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree) | [Python](200-300q/226.py) |
| 230 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | [Python](200-300q/230.py) |
| 234 | [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | [Python](200-300q/234.py) |
| 235 | [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | [Python](200-300q/235.py) |
| 236 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | [Python](200-300q/236.py) |
| 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | [Python](200-300q/238.py) |
| 239 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | [Python](200-300q/239.py) |
| 240 | [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) | [Python](200-300q/240.py) |
| 253 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii) | [Python](200-300q/253.py) |
| 257 | [Binary Tree Paths](https://leetcode.com/problems/binary-tree-paths) | [Python](200-300q/257.py) |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number) | [Python](200-300q/268.py) |
| 279 | [Perfect Squares](https://leetcode.com/problems/perfect-squares/) | [Python](200-300q/279.py) |
| 281 | [Zigzag Iterator](https://leetcode.com/problems/zigzag-iterator) | [Python](200-300q/281.py) |
| 283 | [Move Zeros](https://leetcode.com/problems/move-zeroes) | [Python](200-300q/283.py) |
| 285 | [Inorder Successor in BST](https://leetcode.com/problems/inorder-successor-in-bst) | [Python](200-300q/285.py) |
| 287 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) | [Python](200-300q/287.py) |
| 289 | [Game of Life](https://leetcode.com/problems/game-of-life) | [Python](200-300q/289.py) |
| 295 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | [Python](200-300q/295.py) |
| 297 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | [Python](200-300q/297.py) |
| 298 | [Binary Tree Longest Consecutive Sequence ](https://leetcode.com/problems/binary-tree-longest-consecutive-sequence) | [Python](200-300q/298.py) |

</details>

<details>
<summary>300–399 · 23 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 300 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | [Python](200-300q/300.py) |
| 301 | [Remove Invalid Parentheses](https://leetcode.com/problems/remove-invalid-parentheses) | [Python](300-400q/301.py) |
| 307 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable) | [Python](300-400q/307.py) |
| 315 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | [Python](300-400q/315.py) |
| 317 | Shortest Distance from All Buildings | [Python](300-400q/317.py) |
| 322 | [Coin Change](https://leetcode.com/problems/coin-change/) | [Python](300-400q/322.py) |
| 326 | [Power of Three](https://leetcode.com/problems/power-of-three/) | [Python](300-400q/326.py) |
| 328 | [Odd Even Linked List](https://leetcode.com/problems/odd-even-linked-list/) | [Python](300-400q/328.py) |
| 329 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | [Python](300-400q/329.py) |
| 332 | [Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/) | [Python](300-400q/332.py) |
| 334 | [Increasing Triplet Subsequence](https://leetcode.com/problems/increasing-triplet-subsequence/) | [Python](300-400q/334.py) |
| 340 | [Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters) | [Python](300-400q/340.py) |
| 346 | [Moving Average from Data Stream](https://leetcode.com/problems/moving-average-from-data-stream) | [Python](300-400q/346.py) |
| 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | [Python](300-400q/347.py) |
| 350 | [Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | [Python](300-400q/350.py) |
| 351 | Android Unlock Patterns | [Python](300-400q/351.py) |
| 361 | [Bomb Enemy](https://leetcode.com/problems/bomb-enemy) | [Python](300-400q/361.py) |
| 378 | [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix) | [Python](300-400q/378.py) |
| 380 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | [Python](300-400q/380.py) |
| 387 | [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) | [Python](300-400q/387.py) |
| 388 | [Longest Absolute File Path](https://leetcode.com/problems/longest-absolute-file-path) | [Python](300-400q/388.py) |
| 393 | [UTF-8 Validation](https://leetcode.com/problems/utf-8-validation/) | [Python](300-400q/393.py) |
| 395 | Longest Substring with At Least K Repeating Characters | [Python](300-400q/395.py) |

</details>

<details>
<summary>400–699 · 9 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 410 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | [Python](400-500Q/410.py) |
| 418 | [Sentence Screen Fitting](https://leetcode.com/problems/sentence-screen-fitting) | [Python](400-500Q/418.py) |
| 442 | [Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array) | [Python](400-500Q/442.py) |
| 448 | [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array) | [Python](400-500Q/448.py) |
| 454 | [4Sum II](https://leetcode.com/problems/4sum-ii/) | [Python](400-500Q/454.py) |
| 482 | [License Key Formatting](https://leetcode.com/problems/license-key-formatting) | [Python](400-500Q/482.py) |
| 673 | [Number of Longest Increasing Subsequence](https://leetcode.com/problems/number-of-longest-increasing-subsequence) | [Python](600-700q/673.py) |
| 674 | [Longest Continuous Increasing Subsequence](https://leetcode.com/problems/longest-continuous-increasing-subsequence) | [Python](600-700q/674.py) |
| 681 | [Next Closest Time ](https://leetcode.com/problems/next-closest-time) | [Python](600-700q/681.py) |

</details>

<details>
<summary>800–999 · 18 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 830 | Positions of Large Groups | [Python](800-900q/830.py) |
| 831 | Masking Personal Information | [Python](800-900q/831.py) |
| 926 | [Flip String to Monotone Increasing](https://leetcode.com/problems/flip-string-to-monotone-increasing) | [Python](900-1000q/926.py) |
| 977 | [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) | [Python](900-1000q/977.py) |
| 981 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | [Python](900-1000q/981.py) |
| 983 | [Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/) | [Python](900-1000q/983.py) |
| 984 | [String Without AAA or BBB](https://leetcode.com/problems/string-without-aaa-or-bbb/) | [Python](900-1000q/984.py) |
| 985 | [Sum of Even Numbers After Queries](https://leetcode.com/problems/sum-of-even-numbers-after-queries/) | [Python](900-1000q/985.py) |
| 988 | [Smallest String Starting From Leaf](https://leetcode.com/problems/smallest-string-starting-from-leaf/) | [Python](900-1000q/988.py) |
| 989 | [Add to Array-Form of Integer](https://leetcode.com/problems/add-to-array-form-of-integer/) | [Python](900-1000q/989.py) |
| 990 | [Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) | [Python](900-1000q/990.py) |
| 991 | [Broken Calculator](https://leetcode.com/problems/broken-calculator/) | [Python](900-1000q/991.py) |
| 993 | [Cousins in Binary Tree](https://leetcode.com/problems/cousins-in-binary-tree/) | [Python](900-1000q/993.py) |
| 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | [Python](900-1000q/994.py) |
| 995 | [Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/) | [Python](900-1000q/995.py) |
| 997 | [Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/) | [Python](900-1000q/997.py) |
| 998 | [Maximum Binary Tree II](https://leetcode.com/problems/maximum-binary-tree-ii) | [Python](900-1000q/998.py) |
| 999 | [Available Captures for Rook](https://leetcode.com/problems/available-captures-for-rook/) | [Python](900-1000q/999.py) |

</details>

<details>
<summary>1000–1099 · 64 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 1002 | [Find Common Characters](https://leetcode.com/problems/find-common-characters) | [Python](1000-1100q/1002.py) |
| 1003 | [Check If Word Is Valid After Substitutions](https://leetcode.com/problems/check-if-word-is-valid-after-substitutions) | [Python](1000-1100q/1003.py) |
| 1004 | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii) | [Python](1000-1100q/1004.py) |
| 1005 | [Maximize Sum Of Array After K Negations](https://leetcode.com/problems/maximize-sum-of-array-after-k-negations) | [Python](1000-1100q/1005.py) |
| 1006 | [Clumsy Factorial](https://leetcode.com/problems/clumsy-factorial) | [Python](1000-1100q/1006.py) |
| 1007 | [Minimum Domino Rotations For Equal Row](https://leetcode.com/problems/minimum-domino-rotations-for-equal-row) | [Python](1000-1100q/1007.py) |
| 1008 | [Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal) | [Python](1000-1100q/1008.py) |
| 1009 | [Complement of Base 10 Integer](https://leetcode.com/problems/complement-of-base-10-integer/) | [Python](1000-1100q/1009.py) |
| 1010 | [Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/) | [Python](1000-1100q/1010.py) |
| 1011 | [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | [Python](1000-1100q/1011.py) |
| 1013 | [Partition Array Into Three Parts With Equal Sum ](https://leetcode.com/problems/partition-array-into-three-parts-with-equal-sum) | [Python](1000-1100q/1013.py) |
| 1014 | [Best Sightseeing Pair](https://leetcode.com/problems/best-sightseeing-pair) | [Python](1000-1100q/1014.py) |
| 1015 | [Smallest Integer Divisible by K](https://leetcode.com/problems/smallest-integer-divisible-by-k) | [Python](1000-1100q/1015.py) |
| 1016 | [Binary String With Substrings Representing 1 To N](https://leetcode.com/problems/binary-string-with-substrings-representing-1-to-n) | [Python](1000-1100q/1016.py) |
| 1017 | [Convert to Base -2](https://leetcode.com/problems/convert-to-base-2) | [Python](1000-1100q/1017.py) |
| 1018 | [Binary Prefix Divisible By 5](https://leetcode.com/problems/binary-prefix-divisible-by-5) | [Python](1000-1100q/1018.py) |
| 1019 | [Next Greater Node In Linked List](https://leetcode.com/problems/next-greater-node-in-linked-list) | [Python](1000-1100q/1019.py) |
| 1020 | [Number of Enclaves](https://leetcode.com/problems/number-of-enclaves) | [Python](1000-1100q/1020.py) |
| 1021 | [Remove Outermost Parentheses](https://leetcode.com/problems/remove-outermost-parentheses) | [Python](1000-1100q/1021.py) |
| 1022 | [Sum of Root To Leaf Binary Numbers](https://leetcode.com/problems/sum-of-root-to-leaf-binary-numbers) | [Python](1000-1100q/1022.py) |
| 1023 | [Camelcase Matching](https://leetcode.com/problems/camelcase-matching) | [Python](1000-1100q/1023.py) |
| 1025 | [Divisor Game](https://leetcode.com/problems/divisor-game/) | [Python](1000-1100q/1025.py) |
| 1026 | [Maximum Difference Between Node and Ancestor](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor) | [Python](1000-1100q/1026.py) |
| 1027 | [Longest Arithmetic Sequence](https://leetcode.com/problems/longest-arithmetic-sequence) | [Python](1000-1100q/1027.py) |
| 1028 | Arithmetic subsequence (`longestArithSeqLength`) | [Python](1000-1100q/1028.py) |
| 1029 | [Two City Scheduling](https://leetcode.com/problems/two-city-scheduling) | [Python](1000-1100q/1029.py) |
| 1030 | [Matrix Cells in Distance Order](https://leetcode.com/problems/matrix-cells-in-distance-order) | [Python](1000-1100q/1030.py) |
| 1031 | [Maximum Sum of Two Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-two-non-overlapping-subarrays) | [Python](1000-1100q/1031.py) |
| 1032 | [Stream of Characters](https://leetcode.com/problems/stream-of-characters) | [Python](1000-1100q/1032.py) |
| 1033 | [Moving Stones Until Consecutive](https://leetcode.com/problems/moving-stones-until-consecutive) | [Python](1000-1100q/1033.py) |
| 1034 | [Coloring A Border](https://leetcode.com/problems/coloring-a-border/) | [Python](1000-1100q/1034.py) |
| 1035 | [Uncrossed Lines](https://leetcode.com/problems/uncrossed-lines/) | [Python](1000-1100q/1035.py) |
| 1037 | [Valid Boomerang](https://leetcode.com/problems/valid-boomerang/) | [Python](1000-1100q/1037.py) |
| 1038 | [Binary Search Tree to Greater Sum Tree](https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/) | [Python](1000-1100q/1038.py) |
| 1039 | [Minimum Score Triangulation of Polygon](https://leetcode.com/problems/minimum-score-triangulation-of-polygon) | [Python](1000-1100q/1039.py) |
| 1041 | [Robot Bounded In Circle](https://leetcode.com/problems/robot-bounded-in-circle) | [Python](1000-1100q/1041.py) |
| 1042 | [Flower Planting With No Adjacent](https://leetcode.com/problems/flower-planting-with-no-adjacent) | [Python](1000-1100q/1042.py) |
| 1043 | [Partition Array for Maximum Sum](https://leetcode.com/problems/partition-array-for-maximum-sum/) | [Python](1000-1100q/1043.py) |
| 1044 | [Longest Duplicate Substring](https://leetcode.com/problems/longest-duplicate-substring) | [Python](1000-1100q/1044.py) |
| 1046 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight) | [Python](1000-1100q/1046.py) |
| 1047 | [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string) | [Python](1000-1100q/1047.py) |
| 1048 | [Longest String Chain](https://leetcode.com/problems/longest-string-chain) | [Python](1000-1100q/1048.py) |
| 1051 | [Height Checker](https://leetcode.com/problems/height-checker) | [Python](1000-1100q/1051.py) |
| 1052 | [Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner) | [Python](1000-1100q/1052.py) |
| 1053 | [Previous Permutation With One Swap](https://leetcode.com/problems/previous-permutation-with-one-swap) | [Python](1000-1100q/1053.py) |
| 1054 | [Distant Barcodes](https://leetcode.com/problems/distant-barcodes) | [Python](1000-1100q/1054.py) |
| 1064 | [Fixed Point](https://leetcode.com/problems/fixed-point) | [Python](1000-1100q/1064.py) |
| 1065 | [Index Pairs of a String](https://leetcode.com/problems/index-pairs-of-a-string) | [Python](1000-1100q/1065.py) |
| 1071 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings) | [Python](1000-1100q/1071.py) |
| 1072 | [Flip Columns For Maximum Number of Equal Rows](https://leetcode.com/problems/flip-columns-for-maximum-number-of-equal-rows) | [Prompt only](1000-1100q/1072.py) |
| 1073 | [Adding Two Negabinary Numbers](https://leetcode.com/problems/adding-two-negabinary-numbers) | [Prompt only](1000-1100q/1073.py) |
| 1074 | [Number of Submatrices That Sum to Target](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/) | [Prompt only](1000-1100q/1074.py) |
| 1078 | [Occurrences After Bigram](https://leetcode.com/problems/occurrences-after-bigram) | [Python](1000-1100q/1078.py) |
| 1079 | [Letter Tile Possibilities](https://leetcode.com/problems/letter-tile-possibilities) | [Python](1000-1100q/1079.py) |
| 1080 | [Insufficient Nodes in Root to Leaf Paths](https://leetcode.com/problems/insufficient-nodes-in-root-to-leaf-paths) | [Python](1000-1100q/1080.py) |
| 1081 | [Smallest Subsequence of Distinct Characters](https://leetcode.com/problems/smallest-subsequence-of-distinct-characters) | [Python](1000-1100q/1081.py) |
| 1085 | [Sum of Digits in the Minimum Number](https://leetcode.com/problems/sum-of-digits-in-the-minimum-number) | [Python](1000-1100q/1085.py) |
| 1086 | [High Five](https://leetcode.com/problems/high-five) | [Python](1000-1100q/1086.py) |
| 1087 | [Brace Expansion](https://leetcode.com/problems/brace-expansion) | [Python](1000-1100q/1087.py) |
| 1088 | [Confusing Number II](https://leetcode.com/problems/confusing-number-ii) | [Python](1000-1100q/1088.py) |
| 1089 | [Duplicate Zeros](https://leetcode.com/problems/duplicate-zeros) | [Python](1000-1100q/1089.py) |
| 1090 | [Largest Values From Labels ](https://leetcode.com/problems/largest-values-from-labels) | [Python](1000-1100q/1090.py) |
| 1091 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix) | [Python](1091.py) |
| 1092 | [Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence) | [Python](1000-1100q/1092.py) |

</details>

<details>
<summary>1100–1299 · 20 files</summary>

| File number | Topic | Source |
| --- | --- | --- |
| 1184 | [Distance Between Bus Stops](https://leetcode.com/problems/distance-between-bus-stops/) | [Python](1100-1200q/1184.py) |
| 1185 | [Day of the Week](https://leetcode.com/problems/day-of-the-week/) | [Python](1100-1200q/1185.py) |
| 1186 | [Maximum Subarray Sum with One Deletion](https://leetcode.com/problems/maximum-subarray-sum-with-one-deletion/) | [Python](1100-1200q/1186.py) |
| 1189 | [ Maximum Number of Balloons](https://leetcode.com/problems/maximum-number-of-balloons/) | [Python](1100-1200q/1189.py) |
| 1190 | [Reverse Substrings Between Each Pair of Parentheses](https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/) | [Python](1100-1200q/1190.py) |
| 1191 | [K-Concatenation Maximum Sum](https://leetcode.com/problems/k-concatenation-maximum-sum/) | [Python](1100-1200q/1191.py) |
| 1200 | [Minimum Absolute Difference](https://leetcode.com/problems/minimum-absolute-difference/) | [Python](1200-1300q/1200.py) |
| 1266 | [Minimum Time Visiting All Points](https://leetcode.com/problems/minimum-time-visiting-all-points/) | [Python](1200-1300q/1266.py) |
| 1267 | [Count Servers that Communicate](https://leetcode.com/problems/count-servers-that-communicate/) | [Python](1200-1300q/1267.py) |
| 1268 | [Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) | [Python](1200-1300q/1268.py) |
| 1275 | [Find Winner on a Tic Tac Toe Game](https://leetcode.com/problems/find-winner-on-a-tic-tac-toe-game/) | [Python](1200-1300q/1275.py) |
| 1276 | [Number of Burgers with No Waste of Ingredients](https://leetcode.com/problems/number-of-burgers-with-no-waste-of-ingredients/) | [Python](1200-1300q/1276.py) |
| 1277 | [Count Square Submatrices with All Ones](https://leetcode.com/problems/count-square-submatrices-with-all-ones/) | [Python](1200-1300q/1277.py) |
| 1281 | [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) | [Python](1200-1300q/1281.py) |
| 1282 | [Group the People Given the Group Size They Belong To](https://leetcode.com/problems/group-the-people-given-the-group-size-they-belong-to/) | [Python](1200-1300q/1282.py) |
| 1283 | [Find the Smallest Divisor Given a Threshold](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/) | [Python](1200-1300q/1283.py) |
| 1290 | [Convert Binary Number in a Linked List to Integer](https://leetcode.com/problems/convert-binary-number-in-a-linked-list-to-integer/) | [Python](1200-1300q/1290.py) |
| 1291 | [Sequential Digits](https://leetcode.com/problems/sequential-digits/) | [Python](1200-1300q/1291.py) |
| 1295 | [Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/) | [Python](1200-1300q/1295.py) |
| 1296 | [Divide Array in Sets of K Consecutive Numbers](https://leetcode.com/problems/divide-array-in-sets-of-k-consecutive-numbers/) | [Python](1200-1300q/1296.py) |

</details>
