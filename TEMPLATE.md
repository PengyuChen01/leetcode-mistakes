# 讲题模板

写代码前先写这五段注释。面试时也按这个顺序讲。

## 五段式

```python
'''
1. Problem:     用自己的话复述：输入是什么，要返回什么
2. Key words:   题目里的字面信号，让我想到什么算法
   Observation: 这题的什么性质让这个算法成立
3. Approach:    算法名 + 每个变量的含义 + 核心规则
4. Example:     一个小例子走一遍
5. Complexity:  Time / Space
'''
```

- 第 1、2、4、5 段每道题都一样，只有第 3 段随题型变。
- "变量的含义"那一行永远不要省。
- 简单题两三行就够，不用每次写全。

## 关键词和 observation 的区别

- 关键词：告诉我可能用什么算法。例如 contiguous subarray、at most k、binary。
- Observation：说明这个算法为什么在这题上成立。面试时这句更重要。

只有关键词不够。例如看到 contiguous subarray 想到滑动窗口，但数组有负数时单调性不成立，滑动窗口就是错的。

## 第 3 段按题型怎么写

要回答的始终是两件事：变量代表什么，每一步怎么更新。

| 题型 | 变量含义 | 核心规则 |
|---|---|---|
| DP | dp[i] 代表什么 | 递推式 + base case |
| 滑动窗口 | 窗口 [left, right]、窗口内维护的量 | 合法条件 + 什么时候缩 + 在哪里更新答案 |
| 双指针 | 两个指针各指向什么 | 什么条件下移动哪一个 |
| 二分 | lo、hi 的含义，区间开闭 | 判断条件 + 往哪边收缩 |
| DFS / BFS | 递归函数返回什么、参数带着什么 | 终止条件 + 怎么合并子问题的结果 |

## 例子：338 Counting Bits（DP）

```python
'''
Problem: given n, return an array ans of length n + 1,
  where ans[i] = number of 1 bits in the binary representation of i.

Key words: binary, need the answer for every number from 0 to n
Observation: i and i >> 1 differ only by the last bit.
  i >> 1 drops the last bit, and its answer is already computed (i >> 1 < i).
  i & 1 is the last bit itself (1 if odd, 0 if even).

Approach: DP
  dp[i] = number of 1 bits in i
  dp[i] = dp[i >> 1] + (i & 1)
  base case: dp[0] = 0

Example: 6 = 110, 6 >> 1 = 3 = 11, dp[3] = 2, last bit 0, so dp[6] = 2

Time O(n), Space O(n) for the output
'''
```

## 例子：1004 Max Consecutive Ones III（滑动窗口）

```python
'''
Problem: longest subarray of 1s after flipping at most k zeros.

Key words: contiguous subarray, at most k
Observation: equivalent to the longest window containing at most k zeros.
  Monotonic: when right moves right, left never needs to move back.

Approach: sliding window
  window [left, right], both ends inclusive
  zeros = number of 0s in the window
  valid: zeros <= k
  expand right each step; while zeros > k, shrink from left
  update ans after the while loop (the window is valid there)

Example: [1,1,0,0,1], k = 1 -> 3

Time O(n), Space O(1)
'''
```

## 口头讲的顺序

1. 复述题意。
2. 说暴力解和它的问题（为什么不够快）。
3. 说 observation 和核心规则（递推式或合法条件）。
4. 用一个小例子走一遍。
5. 说时间和空间复杂度。
## 空白填空版

做新题时复制到编辑器，先把 ___ 填完再写代码。

```python
'''
Problem: ___

Key words: ___
Observation: ___

Approach: ___
  ___ = ___               (what does each variable mean?)
  rule: ___               (how is it updated at each step?)
  initial value: ___      (why this value?)

Example: ___ -> ___

Time O(___), Space O(___)
'''
```

每一格要回答的问题：

- Problem：输入是什么，返回什么。
- Key words：题目里哪些词让我想到这个算法。
- Observation：什么性质让这个算法成立。
- Approach：算法名，然后是每个变量的含义、每一步怎么更新、初始值为什么是它。
- Example：拿一个小例子写出中间结果。
- Complexity：时间和空间。
