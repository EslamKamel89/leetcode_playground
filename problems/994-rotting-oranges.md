# [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given an `m x n` `grid` where each cell can have one of three values:

- `0` representing an empty cell,
- `1` representing a fresh orange, or
- `2` representing a rotten orange.

Every minute, any fresh orange that is **4-directionally adjacent** to a rotten orange becomes rotten.

Return *the minimum number of minutes that must elapse until no cell has a fresh orange*. If *this is impossible, return* `-1`.

## Example 1:

[image](https://assets.leetcode.com/uploads/2019/02/16/oranges.png)

**Input:** grid = [[2,1,1],[1,1,0],[0,1,1]]

**Diagram** (numbers show the minute an orange is first rotten, and dots mark empty cells)

```text
0 1 2
1 2 .
. 3 4
```

**Output:** 4

## Example 2:

**Input:** grid = [[2,1,1],[0,1,1],[1,0,1]]

**Diagram** (numbers show the minute an orange is first rotten, dots mark empty cells, and X marks an orange that stays fresh)

```text
0 1 2
. 2 3
X . 4
```

**Output:** -1

**Explanation:** The orange in the bottom left corner (row 2, column 0) is never rotten, because rotting only happens 4-directionally.

## Example 3:

**Input:** grid = [[0,2]]

**Diagram** (dot marks an empty cell, and 0 marks an orange that is already rotten at minute 0)

```text
. 0
```

**Output:** 0

**Explanation:** Since there are already no fresh oranges at minute 0, the answer is just 0.

## Constraints:

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 10`
- `grid[i][j]` is `0`, `1`, or `2`.

## Solutions

### Python

```python
class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        EMPTY, FRESH, ROTTEN = 0, 1, 2
        m, n = len(grid), len(grid[0])
        fresh_count, minutes = 0, 0
        queue = deque()
        for i in range(m):
            for j in range(n):
                if grid[i][j] == ROTTEN:
                    queue.append((i, j))
                elif grid[i][j] == FRESH:
                    fresh_count += 1

        if fresh_count == 0:
            return 0

        while queue:
            minutes += 1
            for _ in range(len(queue)):
                i, j = queue.popleft()
                for r, c in [(i - 1, j), (i + 1, j), (i, j - 1), (i, j + 1)]:
                    if 0 <= r < m and 0 <= c < n and grid[r][c] == FRESH:
                        grid[r][c] = ROTTEN
                        fresh_count -= 1
                        queue.append((r, c))
        return minutes - 1 if fresh_count == 0 else -1
```

### PHP

```php
class Solution {
    public function orangesRotting(array $grid): int {
        $fresh = 1;
        $rotten = 2;
        $m = count($grid);
        $n = count($grid[0]);
        $fresh_count = 0;
        $minutes = 0;
        $queue = new SplQueue();
        for ($i = 0; $i < $m; $i++) {
            for ($j = 0; $j < $n; $j++) {
                if ($grid[$i][$j] === $rotten) {
                    $queue->enqueue([$i, $j]);
                } elseif ($grid[$i][$j] === $fresh) {
                    $fresh_count++;
                }
            }
        }

        if ($fresh_count === 0) {
            return 0;
        }

        while (!$queue->isEmpty()) {
            $minutes++;
            $size = $queue->count();
            for ($index = 0; $index < $size; $index++) {
                [$i, $j] = $queue->dequeue();
                foreach ([[$i - 1, $j], [$i + 1, $j], [$i, $j - 1], [$i, $j + 1]] as [$r, $c]) {
                    if (0 <= $r && $r < $m && 0 <= $c && $c < $n && $grid[$r][$c] === $fresh) {
                        $grid[$r][$c] = $rotten;
                        $fresh_count--;
                        $queue->enqueue([$r, $c]);
                    }
                }
            }
        }
        return $fresh_count === 0 ? $minutes - 1 : -1;
    }
}
```

### TypeScript

```typescript
function orangesRotting(grid: number[][]): number {
    const FRESH = 1;
    const ROTTEN = 2;
    const m = grid.length;
    const n = grid[0].length;
    let fresh_count = 0;
    let minutes = 0;
    let queue: [number, number][] = [];
    for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
            if (grid[i][j] === ROTTEN) {
                queue.push([i, j]);
            } else if (grid[i][j] === FRESH) {
                fresh_count++;
            }
        }
    }

    if (fresh_count === 0) {
        return 0;
    }

    while (queue.length > 0) {
        minutes++;
        const nextQueue: [number, number][] = [];
        for (const [i, j] of queue) {
            for (const [r, c] of [[i - 1, j], [i + 1, j], [i, j - 1], [i, j + 1]]) {
                if (0 <= r && r < m && 0 <= c && c < n && grid[r][c] === FRESH) {
                    grid[r][c] = ROTTEN;
                    fresh_count--;
                    nextQueue.push([r, c]);
                }
            }
        }
        queue = nextQueue;
    }
    return fresh_count === 0 ? minutes - 1 : -1;
}
```
