# [62. Unique Paths](https://leetcode.com/problems/unique-paths/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

There is a robot on an `m x n` grid. The robot is initially located at the **top-left corner** (i.e., `grid[0][0]`). The robot tries to move to the **bottom-right corner** (i.e., `grid[m - 1][n - 1]`). The robot can only move either down or right at any point in time.

Given the two integers `m` and `n`, return *the number of possible unique paths that the robot can take to reach the bottom-right corner*.

The test cases are generated so that the answer will be less than or equal to `2 * 109`.

## Example 1:

[image](https://assets.leetcode.com/uploads/2018/10/22/robot_maze.png)

**Input:** m = 3, n = 7

**Diagram** (each cell shows the number of paths from the top-left corner)

```text
1  1  1   1   1   1   1
1  2  3   4   5   6   7
1  3  6  10  15  21  28
```

**Output:** 28

## Example 2:

**Input:** m = 3, n = 2

**Diagram** (each cell shows the number of paths from the top-left corner)

```text
1  1
1  2
1  3
```

**Output:** 3

**Explanation:** From the top-left corner, there are a total of 3 ways to reach the bottom-right corner:

1. Right -> Down -> Down
2. Down -> Down -> Right
3. Down -> Right -> Down

## Constraints:

- `1 <= m, n <= 100`

## Solutions

### Python

```python
class Solution:
    def uniquePaths(
        self,
        m: int,
        n: int,
    ) -> int:
        grid = [[0 for __ in range(n)] for _ in range(m)]
        for i in range(m):
            for j in range(n):
                if 0 in [i, j]:
                    grid[i][j] = 1
                    continue
                grid[i][j] += grid[i - 1][j] + grid[i][j - 1]
        return grid[-1][-1]
```

### PHP

```php
class Solution {
    public function uniquePaths(int $m, int $n): int {
        $grid = array_fill(0, $m, array_fill(0, $n, 0));
        for ($i = 0; $i < $m; $i++) {
            for ($j = 0; $j < $n; $j++) {
                if ($i === 0 || $j === 0) {
                    $grid[$i][$j] = 1;
                    continue;
                }
                $grid[$i][$j] += $grid[$i - 1][$j] + $grid[$i][$j - 1];
            }
        }
        return $grid[$m - 1][$n - 1];
    }
}
```

### TypeScript

```typescript
function uniquePaths(m: number, n: number): number {
    const grid = Array.from({ length: m }, () => new Array<number>(n).fill(0));
    for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
            if (i === 0 || j === 0) {
                grid[i][j] = 1;
                continue;
            }
            grid[i][j] += grid[i - 1][j] + grid[i][j - 1];
        }
    }
    return grid[m - 1][n - 1];
}
```
