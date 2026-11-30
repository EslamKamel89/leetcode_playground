# [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a `m x n` `grid` filled with non-negative numbers, find a path from top left to bottom right, which minimizes the sum of all numbers along its path.

**Note:** You can only move either down or right at any point in time.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/11/05/minpath.jpg)

**Input:** grid = [[1,3,1],[1,5,1],[4,2,1]]

**Diagram** (brackets mark an optimal path)

```text
[1] [3] [1]
 1   5  [1]
 4   2  [1]
```

**Output:** 7

**Explanation:** Because the path 1 → 3 → 1 → 1 → 1 minimizes the sum.

## Example 2:

**Input:** grid = [[1,2,3],[4,5,6]]

**Diagram** (brackets mark an optimal path)

```text
[1] [2] [3]
 4   5  [6]
```

**Output:** 12

## Constraints:

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 200`
- `0 <= grid[i][j] <= 200`

## Solutions

### Python

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        for r in range(len(grid)):
            for c in range(len(grid[0])):
                if r == 0 and c == 0:
                    continue
                elif r == 0:
                    grid[r][c] += grid[r][c - 1]
                elif c == 0:
                    grid[r][c] += grid[r - 1][c]
                else:
                    grid[r][c] += min(grid[r - 1][c], grid[r][c - 1])
        return grid[-1][-1]
```

### PHP

```php
class Solution {
    public function minPathSum(array $grid): int {
        $m = count($grid);
        $n = count($grid[0]);
        for ($r = 0; $r < $m; $r++) {
            for ($c = 0; $c < $n; $c++) {
                if ($r === 0 && $c === 0) {
                    continue;
                } elseif ($r === 0) {
                    $grid[$r][$c] += $grid[$r][$c - 1];
                } elseif ($c === 0) {
                    $grid[$r][$c] += $grid[$r - 1][$c];
                } else {
                    $grid[$r][$c] += min($grid[$r - 1][$c], $grid[$r][$c - 1]);
                }
            }
        }
        return $grid[$m - 1][$n - 1];
    }
}
```

### TypeScript

```typescript
function minPathSum(grid: number[][]): number {
    const m = grid.length;
    const n = grid[0].length;
    for (let r = 0; r < m; r++) {
        for (let c = 0; c < n; c++) {
            if (r === 0 && c === 0) {
                continue;
            } else if (r === 0) {
                grid[r][c] += grid[r][c - 1];
            } else if (c === 0) {
                grid[r][c] += grid[r - 1][c];
            } else {
                grid[r][c] += Math.min(grid[r - 1][c], grid[r][c - 1]);
            }
        }
    }
    return grid[m - 1][n - 1];
}
```
