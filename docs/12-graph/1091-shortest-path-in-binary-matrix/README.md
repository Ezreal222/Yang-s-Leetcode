# 1091. Shortest Path in Binary Matrix / 二进制矩阵中的最短路径

!!! info "Meta"
    - **Difficulty**: Medium
    - **Tags**: BFS, Grid, Shortest Path, Matrix · 广度优先, 网格, 最短路, 矩阵
    - **Link**: [LeetCode](https://leetcode.com/problems/shortest-path-in-binary-matrix/)
    - **Status**: ✅ Solved
    - **Reviewed**: ☐ ☐ ☐

## TL;DR / 一句话

> **EN**: **Shortest path on an unweighted grid → BFS**, here with **8 directions** (diagonals allowed). Start at `(0,0)`, mark cells visited **when enqueued** by overwriting them with 1, expand level by level. Path length counts **cells**, so `dist` starts at 1.
>
> **中文**: **无权网格最短路 → BFS**, 本题**8 方向** (含对角). 从 `(0,0)` 出发, **入队时**把格子改成 1 作已访问, 按层扩. 路径长度按**格子数**算, 所以 `dist` 从 1 开始.
>
> *Template / 模版*: **Single-source grid BFS, level = distance** — 网格最短路标准模板, 方向集换成 8 个.

## Problem

**EN**: In an n×n grid of 0s and 1s, find the length of the shortest clear path (all cells 0) from top-left to bottom-right, moving in any of 8 directions. Length = number of cells visited. Return -1 if none exists.

**中文**: n×n 的 01 网格, 只能走 0, 可 8 方向移动. 求左上到右下最短路径的**格子数**, 不存在返 -1.

## Key Insights

1. **🔑 灵魂: 无权图最短路 = BFS, 首次到达即最短 / Unweighted shortest path = BFS**

    每一步代价都是 1 (对角也算 1 步), 所以 BFS 按层扩散, **第一次到达终点时的层号就是最短路**. 不需要 Dijkstra.

    > 跟 [0542](../0542-01-matrix/README.md) 同一个 BFS 骨架; 区别是 0542 多源 (所有 0 同时出发), 本题单源.

2. **🔑 8 方向: 双层 `dr, dc ∈ {-1, 0, 1}` 跳过 (0,0) / 8 directions via nested loop**

    ```cpp
    for (int dr = -1; dr <= 1; dr++)
        for (int dc = -1; dc <= 1; dc++) {
            if (dr == 0 && dc == 0) continue;     // 跳过自己
            ...
        }
    ```

    - 比手写 8 行方向数组短, 不容易漏方向.
    - 4 方向题 (0542 / 0994) 用方向数组; 8 方向用双层循环更顺手.

3. **🔑 dist 从 1 开始 — 数的是格子, 不是边 / Count cells, not edges**

    题目定义路径长度 = **经过的格子数**. 起点自己就算 1 格.

    - `dist = 1` 初始, 起点出队时就判终点 → **n = 1 时直接返 1**, 不用特判.
    - 若题目改成"步数" (边数), 初始 `dist = 0`.

    > **易错点 top 1**: 把格子数当步数, 答案少 1. 先看清题目怎么定义"长度".

4. **🔑 起点或终点被堵 → 直接 -1 / Blocked endpoints**

    ```cpp
    if (grid[0][0] || grid[n-1][n-1]) return -1;
    ```

    - 起点是 1: BFS 根本不能开始.
    - 终点是 1: 永远到不了, 提前返省一次完整 BFS.

    > **易错点 top 2**: 忘判 `grid[0][0] == 1`. 不判的话起点照样入队, 会从一个墙格子出发, 答案错.

5. **🔑 入队时标记, 不是出队时 / Mark on enqueue**

    ```cpp
    grid[nr][nc] = 1;      // 入队前就改
    q.push({nr, nc});
    ```

    - 若出队才标记, 同一格可能被同层多个邻居重复入队 — 8 方向下尤其多, 队列膨胀.
    - 直接改原网格当 visited (0 → 1), 省一个 `visited` 数组. 同 0542 的 `-1` 招.

6. **🔑 出队时判终点 vs 入队时判终点 / Check on dequeue vs generation**

    Yang 在**出队**时判 `(r, c) == (n-1, n-1)`:

    - 好处: 起点 = 终点 (n = 1) 自然覆盖.
    - 代价: 比"生成时判"多处理一层. 本题规模小, 无所谓.

    对比 [0752](../0752-open-the-lock/README.md) / [0773](../0773-sliding-puzzle/README.md) 在生成时判 + 开头特判 0 步 — 两种写法都对, 选一种保持一致即可.

7. **🔑 进阶: A\* 搜索 / A\* with Chebyshev heuristic**

    8 方向且每步代价 1 → 两点间下界距离 = **Chebyshev 距离** `max(|Δr|, |Δc|)`. 用它当 A\* 的启发函数 (admissible), 优先队列按 `g + h` 排, 往终点方向的格子先扩.

    - 本题 n ≤ 100, BFS 已足够.
    - 面试追问"大网格怎么加速" → 提 A\* + Chebyshev, 或双向 BFS.

8. **🔑 复杂度 / Complexity**

    - **Time**: O(n²) — 每格最多入队一次, 每次查 8 个邻居.
    - **Space**: O(n²) — 队列最坏装下一整层对角线带; 原地标记无额外 visited.

## Solution

=== "C++"
    ```cpp
    class Solution {
    public:
        int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
            int n = grid.size();
            if (grid[0][0] || grid[n-1][n-1]) return -1;           // 起点/终点被堵

            queue<pair<int, int>> q;
            q.push({0, 0});
            grid[0][0] = 1;                                        // 原地标记已访问
            int dist = 1;                                          // 按格子数算

            while (!q.empty()) {
                int sz = q.size();
                for (int k = 0; k < sz; k++) {
                    auto [r, c] = q.front(); q.pop();
                    if (r == n - 1 && c == n - 1) return dist;     // n == 1 也覆盖

                    for (int dr = -1; dr <= 1; dr++) {
                        for (int dc = -1; dc <= 1; dc++) {
                            if (dr == 0 && dc == 0) continue;
                            int nr = r + dr, nc = c + dc;
                            if (nr < 0 || nr >= n || nc < 0 || nc >= n || grid[nr][nc] != 0) continue;
                            grid[nr][nc] = 1;                      // 入队时标记
                            q.push({nr, nc});
                        }
                    }
                }
                dist++;
            }
            return -1;
        }
    };
    ```

=== "Python"
    ```python
    from collections import deque

    class Solution:
        def shortestPathBinaryMatrix(self, grid: list[list[int]]) -> int:
            n = len(grid)
            if grid[0][0] or grid[n - 1][n - 1]:
                return -1

            # 8 方向一次性生成: 列表推导式 + 条件过滤掉 (0, 0)
            # 相当于 C++ 的双层 for + continue, 但只算一次, 循环里直接用
            dirs = [(dr, dc) for dr in (-1, 0, 1) for dc in (-1, 0, 1) if dr or dc]

            # deque 存 (r, c, dist) 三元组 — 距离跟着节点走, 不用按层计数
            q = deque([(0, 0, 1)])
            grid[0][0] = 1

            while q:
                r, c, d = q.popleft()
                if r == n - 1 and c == n - 1:
                    return d
                for dr, dc in dirs:
                    nr, nc = r + dr, c + dc
                    # 链式比较 0 <= nr < n: Python 特有, 等价 nr >= 0 and nr < n
                    if 0 <= nr < n and 0 <= nc < n and grid[nr][nc] == 0:
                        grid[nr][nc] = 1
                        q.append((nr, nc, d + 1))
            return -1
    ```

=== "JavaScript"
    ```javascript
    var shortestPathBinaryMatrix = function(grid) {
        const n = grid.length;
        if (grid[0][0] || grid[n - 1][n - 1]) return -1;

        // flatMap: 外层每个 dr 映射成一组 [dr, dc], 再摊平一层
        // filter 去掉 [0, 0]; 相当于 C++ 双层 for + continue
        const dirs = [-1, 0, 1]
            .flatMap(dr => [-1, 0, 1].map(dc => [dr, dc]))
            .filter(([dr, dc]) => dr || dc);

        // 游标 head 代替 shift(), 出队 O(1)
        const q = [[0, 0, 1]];
        grid[0][0] = 1;
        let head = 0;

        while (head < q.length) {
            const [r, c, d] = q[head++];
            if (r === n - 1 && c === n - 1) return d;
            for (const [dr, dc] of dirs) {
                const nr = r + dr, nc = c + dc;
                if (nr < 0 || nr >= n || nc < 0 || nc >= n || grid[nr][nc] !== 0) continue;
                grid[nr][nc] = 1;
                q.push([nr, nc, d + 1]);
            }
        }
        return -1;
    };
    ```

## Complexity

- **Time**: O(n²).
- **Space**: O(n²).

## 相关题目

- [0542. 01 Matrix](../0542-01-matrix/README.md) — 多源网格 BFS, 4 方向
- [0994. Rotting Oranges](../0994-rotting-oranges/README.md) — 多源网格 BFS, 按层计时间
- [0752. Open the Lock](../0752-open-the-lock/README.md) — 状态空间 BFS, 对比"格子节点"
- [0773. Sliding Puzzle](../0773-sliding-puzzle/README.md) — 状态空间 BFS
- [0200. Number of Islands](../0200-number-of-islands/README.md) — 网格遍历基础
- 1293\. Shortest Path in a Grid with Obstacles Elimination (待补) — BFS 状态加一维 (剩余可消障碍数)
- 0934\. Shortest Bridge (待补) — DFS 标岛 + 多源 BFS
- 1197\. Minimum Knight Moves (待补) — 骑士 8 方向 BFS
