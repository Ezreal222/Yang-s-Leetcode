# 4154. Permutation Difference Between Two Strings II / 两个字符串的排列差 II

!!! info "Meta"
    - **Difficulty**: Medium
    - **Tags**: Greedy, String, Queue, Sorted Matching · 贪心, 字符串, 队列, 有序匹配
    - **Link**: [LeetCode](https://leetcode.com/problems/permutation-difference-between-two-strings-ii/)
    - **Status**: ✅ Solved
    - **Reviewed**: ☐ ☐ ☐

## TL;DR / 一句话

> **EN**: Characters only pair with the same character, so the problem splits into **26 independent matchings**. For one character, pair its **k-th occurrence in `s` with its k-th occurrence in `t`** — matching two sorted lists in order minimizes `Σ|i − j|`. A queue of `t`'s positions per letter does this in one pass.
>
> **中文**: 只有同字符能配对, 所以拆成 **26 个独立匹配**. 每个字符里, **s 中第 k 次出现配 t 中第 k 次出现** — 两个有序序列按顺序配对, `Σ|i − j|` 最小. 每个字母一个队列存 t 的位置, 一遍扫完.
>
> *Template / 模版*: **Sorted-order matching (no crossing)** — 两组点一一配对求距离和最小, 排序后对位配.

## Problem

**EN**: `s` and `t` are anagrams of the same length. Pair every index of `s` with exactly one index of `t` holding the same letter (each index of `t` used once). The cost is `Σ|i − j|` over all pairs. Return the minimum cost. Length up to 5×10⁵.

**中文**: s, t 互为字母异位词. 每个 s 的下标配一个字符相同的 t 下标, 一一对应. 代价 = 所有对的 `|i − j|` 之和, 求最小.

## Key Insights

1. **🔑 先拆: 26 个字母互不影响 / Split into 26 independent subproblems**

    `s[i]` 只能配 `t[j]` 且 `s[i] == t[j]`. 所以 'a' 的配法不影响 'b' 的配法, 总代价 = 每个字母各自最小代价之和.

    对字母 c: s 里它出现在 `a₁ < a₂ < … < a_k`, t 里出现在 `b₁ < b₂ < … < b_k`. 问题变成: **两组 k 个点一一配对, 距离和最小**.

2. **🔑 灵魂: 有序对有序, 不交叉最优 / Match sorted lists in order**

    结论: 配 `(a₁, b₁), (a₂, b₂), …, (a_k, b_k)` 最优.

    **交换论证**: 假设某个最优解里有"交叉"配对 `a_p < a_q` 但 `b_p > b_q` (a_p 配 b_p, a_q 配 b_q). 把它们换成 `(a_p, b_q), (a_q, b_p)` — 在数轴上画一下, 不交叉的两条线段总长**不会更长**. 反复消除交叉, 最终就是按顺序对位, 而代价没变大.

    > 同一个结论在 2037 Minimum Number of Moves to Seat Everyone (待补) 里直接用: 座位排序, 学生排序, 对位配.

3. **🔑 用队列实现"第 k 次配第 k 次" / Queue per letter**

    ```cpp
    vector<queue<int>> pos(26);
    for (int i = 0; i < t.size(); i++) pos[t[i] - 'a'].push(i);   // t 的位置按升序入队
    for (int i = 0; i < s.size(); i++) {
        int c = s[i] - 'a';
        int j = pos[c].front(); pos[c].pop();                       // 取该字母在 t 中下一个未用位置
        ans += abs(j - i);
    }
    ```

    - 从左扫 s, 每遇到字母 c, 它就是 c 在 s 里的"第 k 次出现"; 队首正好是 c 在 t 里的"第 k 次出现".
    - 不用真的排序 — 下标本来就是递增扫出来的.
    - t 是 s 的异位词 → 队列不会空, 不用判 `empty()`.

    > 也可以用 `vector<vector<int>>` + 每个字母一个游标 `ptr[c]++`, 比 `queue` 少一点常数.

4. **🔑 `long long` 必需 / Sum overflows int**

    n = 5×10⁵, 单对 `|i − j|` 最多 ~5×10⁵, 最坏总和量级 ~10¹¹ > INT_MAX.

    → `ans` 必须 `long long`. Yang 已用, ✅.

    > **易错点 top 1**: 返回类型给了 `long long` 但累加器写成 `int`, 中途溢出.

5. **🔑 为什么不需要匈牙利 / 最小费用流 / No assignment algorithm needed**

    一般的"最小代价完美匹配"要匈牙利算法 O(n³). 这里代价是**一维距离 `|i − j|`**, 有"不交叉最优"的结构, 所以退化成排序对位 O(n).

    > **易错点 top 2**: 看到"最优配对"就上二分图匹配. 先检查代价是不是一维距离 — 是的话排序就够.

6. **🔑 复杂度 / Complexity**

    - **Time**: O(n) — 两遍扫, 队列操作 O(1).
    - **Space**: O(n) — 存 t 的所有位置.

## Solution

=== "C++"
    ```cpp
    class Solution {
    public:
        long long findPermutationDifference(string s, string t) {
            vector<queue<int>> pos(26);
            for (int i = 0; i < (int)t.size(); i++)
                pos[t[i] - 'a'].push(i);                   // 每个字母在 t 中的位置, 升序

            long long ans = 0;                             // 最坏 ~1e11, 必须 long long
            for (int i = 0; i < (int)s.size(); i++) {
                int c = s[i] - 'a';
                int j = pos[c].front(); pos[c].pop();      // 第 k 次出现配第 k 次出现
                ans += abs(j - i);
            }
            return ans;
        }
    };
    ```

=== "Python"
    ```python
    from collections import defaultdict

    class Solution:
        def findPermutationDifference(self, s: str, t: str) -> int:
            # defaultdict(list): 访问不存在的 key 自动建空列表, 省掉 if key not in d
            # 相当于 C++ 的 vector<vector<int>>(26), 但按字符直接索引
            pos_s, pos_t = defaultdict(list), defaultdict(list)
            for i, ch in enumerate(s):
                pos_s[ch].append(i)
            for j, ch in enumerate(t):
                pos_t[ch].append(j)

            # 两个列表都是升序 (enumerate 从左往右), zip 按位配对 = 第 k 次配第 k 次
            # sum(生成器) 一次求和; 嵌套 for 在生成器里: 外层字母, 内层配对
            # Python int 无溢出
            return sum(abs(i - j)
                       for ch in pos_s
                       for i, j in zip(pos_s[ch], pos_t[ch]))
    ```

=== "JavaScript"
    ```javascript
    var findPermutationDifference = function(s, t) {
        // 每个字母一个位置数组 + 一个游标, 代替 C++ 的 queue (JS 的 shift 是 O(n))
        // Array.from({length: 26}, () => []): 生成 26 个独立的空数组
        // 不能写 new Array(26).fill([]) — 那样 26 个格子指向同一个数组
        const pos = Array.from({ length: 26 }, () => []);
        for (let j = 0; j < t.length; j++) pos[t.charCodeAt(j) - 97].push(j);

        const ptr = new Array(26).fill(0);
        let ans = 0;                                   // 最大 ~1e11 < 2^53, Number 够用
        for (let i = 0; i < s.length; i++) {
            const c = s.charCodeAt(i) - 97;            // 'a' 的 char code 是 97
            ans += Math.abs(pos[c][ptr[c]++] - i);
        }
        return ans;
    };
    ```

## Complexity

- **Time**: O(n).
- **Space**: O(n).

## 相关题目

- [0455. Assign Cookies](../0455-assign-cookies/README.md) — 排序后双指针配对的贪心入门
- [1029. Two City Scheduling](../1029-two-city-scheduling/README.md) — 配对类贪心, 按差值排序
- [0242. Valid Anagram](../../03-hash-table/0242-valid-anagram/README.md) — 异位词前提的计数判定
- 3146\. Permutation Difference between Two Strings (待补) — I 版, 每个字母只出现一次, 配法唯一
- 2037\. Minimum Number of Moves to Seat Everyone (待补) — 同一个"排序对位配"结论, 最直接
- 0462\. Minimum Moves to Equal Array Elements II (待补) — 一维距离和最小, 取中位数
