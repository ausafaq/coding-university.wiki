| Problem  | Pattern  |
|-----------|----------|
|  [Combination Sum](https://leetcode.com/problems/combination-sum/) | Reuse of candidate allowed so use `i`, instead of `i + 1`  |
|  [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | Reuse of candidate not allowed so skip duplicates, use `i + 1`  |
|  [Subsets](https://leetcode.com/problems/subsets/) | Check for distinctness, No length check for temp list, and use `i + 1`  |
|  [Subsets II](https://leetcode.com/problems/subsets-ii/) | No duplicates, sort, No length check for temp list, and use `i + 1`  |
|  [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | Similar backtracking pattern with `isPalindrome` helper |
|  [Word Search](https://leetcode.com/problems/word-search/) | Backtrack, four directions, mark `visited`, `O(N*4^L)` |

