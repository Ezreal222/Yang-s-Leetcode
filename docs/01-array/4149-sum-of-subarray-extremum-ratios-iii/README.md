# 4149. Sum of Subarray Extremum Ratios III / 子数组极值比之和 III

!!! info "Meta"
    - **Difficulty**: Medium
    - **Tags**: Array, Math, Counting · 数组, 数学, 计数
    - **Link**: [LeetCode](https://leetcode.com/problems/sum-of-subarray-extremum-ratios-iii/)
    - **Status**: ✅ Solved
    - **Reviewed**: ☐ ☐ ☐

## TL;DR / 一句话

> **EN**: All values are positive, so `floor(min / max)` is **1 if the subarray is constant, else 0**. The problem collapses to **counting constant subarrays**: walk once, keep the length of the current run of equal values, and add it at each index (each index ends exactly `run` constant subarrays).
>
> **中文**: 值全为正, 所以 `floor(最小 / 最大)` **只有子数组全等时是 1, 否则是 0**. 题目退化成**数全等子数组个数**: 一遍扫, 维护当前相等段长度 `run`, 每个位置加 `run` (以它结尾的全等子数组正好 `run` 个).
>
> *Template / 模版*: **Run-length counting** — "以 i 结尾的合法子数组个数" 累加.

## Problem

**EN**: For every subarray, take its minimum `mn` and maximum `mx` and compute `mn / mx` rounded down. Return the sum over all subarrays. `1 ≤ nums[i] ≤ 10⁹`, length up to 10⁵.

**中文**: 每个子数组的"极值比" = `最小值 / 最大值` 向下取整, 求所有子数组极值比之和.

## Key Insights

1. **🔑 灵魂: 向下取整把比值压成 0/1 / Floor turns the ratio into 0 or 1**

    - 总有 `mn ≤ mx`, 所以 `mn / mx ≤ 1`.
    - 值全为正 → 比值 > 0; 只有 `mn == mx` 时恰好 = 1, 其余都在 `(0, 1)` 之间, 向下取整 → **0**.
    - `mn == mx` ⇔ 子数组里**所有元素相等**.

    → 求和 = **全等子数组的个数**. 看起来要维护区间最值 (像 [0907](../../11-monotonic-stack/0907-sum-of-subarray-minimums/README.md) 那样上单调栈), 其实一个数学观察就把它变成了计数题.

    > **先看值域再选算法**. 题名 "Extremum Ratios" 是在引你走单调栈, 题目约束 (正数 + 向下取整) 才是真正的钥匙.

2. **🔑 以 i 结尾计数: 每个位置贡献 `run` / Count subarrays ending at i**

    设 `run` = 以 i 结尾的最长相等段长度:

    ```cpp
    run = (i > 0 && nums[i] == nums[i - 1]) ? run + 1 : 1;
    ans += run;
    ```

    - 以 i 结尾的全等子数组 = 这段里任选一个起点 → 正好 `run` 个.
    - 每个子数组只按它的**右端点**被数一次, 不重不漏.

    等价写法: 一段长 L 的相等段贡献 `L·(L+1)/2`. 逐位加 `run` 就是在**一边扫一边算这个三角数**, 不用找段的边界.

3. **🔑 `long long` 必需 / Answer can overflow int**

    最坏全等: n = 10⁵ → 答案 = n(n+1)/2 ≈ 5×10⁹ > INT_MAX (≈ 2.1×10⁹).

    → `ans` 必须 `long long`. Yang 已用, ✅. `run` 最多 10⁵, int 也够, 但跟 ans 同类型更省心.

    > **易错点 top 1**: "子数组个数" 量级是 n², n = 10⁵ 时必溢出 int.

4. **🔑 0 的情况为什么被排除 / Why zeros would break it**

    约束保证 `nums[i] ≥ 1`. 若允许 0 或负数:

    - `mx = 0` → 除零.
    - 有负数时 `mn / mx` 可能 > 1 或为负, 0/1 结论不成立.

    > **易错点 top 2**: 把这个技巧搬到别的题前, 先确认值域全正. 结论完全依赖约束.

5. **🔑 复杂度 / Complexity**

    - **Time**: O(n) — 一遍扫.
    - **Space**: O(1).

## Solution

=== "C++"
    ```cpp
    class Solution {
    public:
        long long extremumRatioSum(vector<int>& nums) {
            long long ans = 0, run = 0;                     // 最坏 ~5e9, 必须 long long
            for (int i = 0; i < (int)nums.size(); i++) {
                run = (i > 0 && nums[i] == nums[i - 1]) ? run + 1 : 1;
                ans += run;                                 // 以 i 结尾的全等子数组个数
            }
            return ans;
        }
    };
    ```

=== "Python"
    ```python
    from itertools import groupby

    class Solution:
        def extremumRatioSum(self, nums: list[int]) -> int:
            # groupby 把连续相等的元素分成一组 (只合并"相邻"的, 不是全局去重)
            # 每组长度 L 贡献 L*(L+1)//2 个全等子数组
            # sum(1 for _ in g): 数迭代器长度, groupby 的组是迭代器, 不能直接 len()
            # 相当于 C++ 逐位累加 run, 只是按段一次性算三角数
            # Python int 无溢出, 不用担心 long long
            total = 0
            for _, g in groupby(nums):
                L = sum(1 for _ in g)
                total += L * (L + 1) // 2
            return total
    ```

=== "JavaScript"
    ```javascript
    var extremumRatioSum = function(nums) {
        // 答案最大约 5e9, 仍在 Number 的安全整数范围 (2^53) 内, 不用 BigInt
        let ans = 0, run = 0;
        for (let i = 0; i < nums.length; i++) {
            run = (i > 0 && nums[i] === nums[i - 1]) ? run + 1 : 1;
            ans += run;
        }
        return ans;
    };
    ```

## Complexity

- **Time**: O(n).
- **Space**: O(1).

## 相关题目

- [0907. Sum of Subarray Minimums](../../11-monotonic-stack/0907-sum-of-subarray-minimums/README.md) — 真正需要单调栈求"所有子数组最值之和"的题, 对比本题
- 1759\. Count Number of Homogenous Substrings (待补) — 同款数全等子串, 只是要取模
- 2348\. Number of Zero-Filled Subarrays (待补) — 数全 0 子数组, 同一 run 技巧
- 0413\. Arithmetic Slices (待补) — "以 i 结尾的段长" 累加, 换成等差条件
- 2104\. Sum of Subarray Ranges (待补) — 所有子数组 max − min 之和, 单调栈
