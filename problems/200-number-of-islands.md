# [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return *the number of islands*.

An **island** is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.

## Example 1:

**Input:** grid =

```text
[
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
```

**Diagram** (letters label islands, dots are water)

```text
A A A A .
A A . A .
A A . . .
. . . . .
```

**Output:** 1

## Example 2:

**Input:** grid =

```text
[
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
```

**Diagram** (letters label islands, dots are water)

```text
A A . . .
A A . . .
. . B . .
. . . C C
```

**Output:** 3

## Constraints:

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`.

## Solutions

### Python

```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        m, n = len(grid), len(grid[0])

        def dfs(r: int, c: int):
            if not (0 <= r < m and 0 <= c < n and grid[r][c] == "1"):
                return
            grid[r][c] = "0"
            dfs(r, c - 1)
            dfs(r, c + 1)
            dfs(r - 1, c)
            dfs(r + 1, c)

        num_of_islands = 0
        for r in range(m):
            for c in range(n):
                if grid[r][c] == "1":
                    num_of_islands += 1
                    dfs(r, c)
        return num_of_islands
```

### PHP

```php
class Solution {
    public function numIslands(array $grid): int {
        $m = count($grid);
        $n = count($grid[0]);
        $num_of_islands = 0;
        for ($r = 0; $r < $m; $r++) {
            for ($c = 0; $c < $n; $c++) {
                if ($grid[$r][$c] === '1') {
                    $num_of_islands++;
                    $this->dfs($grid, $r, $c, $m, $n);
                }
            }
        }
        return $num_of_islands;
    }

    private function dfs(array &$grid, int $r, int $c, int $m, int $n): void {
        $stack = [[$r, $c]];
        $grid[$r][$c] = '0';

        while ($stack !== []) {
            [$row, $col] = array_pop($stack);
            foreach ([[$row + 1, $col], [$row - 1, $col], [$row, $col + 1], [$row, $col - 1]] as [$nr, $nc]) {
                if ($nr >= 0 && $nr < $m && $nc >= 0 && $nc < $n && $grid[$nr][$nc] === '1') {
                    $grid[$nr][$nc] = '0';
                    $stack[] = [$nr, $nc];
                }
            }
        }
    }
}
```

### TypeScript

```typescript
function numIslands(grid: string[][]): number {
    const m = grid.length;
    const n = grid[0].length;

    function dfs(r: number, c: number): void {
        const stack: [number, number][] = [[r, c]];
        grid[r][c] = "0";

        while (stack.length > 0) {
            const [row, col] = stack.pop()!;
            const neighbors = [[row + 1, col], [row - 1, col], [row, col + 1], [row, col - 1]];
            for (const [nr, nc] of neighbors) {
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] === "1") {
                    grid[nr][nc] = "0";
                    stack.push([nr, nc]);
                }
            }
        }
    }

    let num_of_islands = 0;
    for (let r = 0; r < m; r++) {
        for (let c = 0; c < n; c++) {
            if (grid[r][c] === "1") {
                num_of_islands++;
                dfs(r, c);
            }
        }
    }
    return num_of_islands;
}
```
