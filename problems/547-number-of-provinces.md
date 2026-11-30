# [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

There are `n` cities. Some of them are connected, while some are not. If city `a` is connected directly with city `b`, and city `b` is connected directly with city `c`, then city `a` is connected indirectly with city `c`.

A **province** is a group of directly or indirectly connected cities and no other cities outside of the group.

You are given an `n x n` matrix `isConnected` where `isConnected[i][j] = 1` if the `ith` city and the `jth` city are directly connected, and `isConnected[i][j] = 0` otherwise.

Return *the total number of **provinces***.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/12/24/graph1.jpg)

**Input:** isConnected = [[1,1,0],[1,1,0],[0,0,1]]

**Diagram** (zero-based city indices, one province per line)

```text
0 --- 1
2
```

**Output:** 2

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/12/24/graph2.jpg)

**Input:** isConnected = [[1,0,0],[0,1,0],[0,0,1]]

**Diagram** (zero-based city indices, one province per line)

```text
0
1
2
```

**Output:** 3

## Constraints:

- `1 <= n <= 200`
- `n == isConnected.length`
- `n == isConnected[i].length`
- `isConnected[i][j]` is `1` or `0`.
- `isConnected[i][i] == 1`
- `isConnected[i][j] == isConnected[j][i]`

## Solutions

### Python

```python
class Solution:
    def findCircleNum(self, isConnected: List[List[int]]) -> int:
        n = len(isConnected)
        visited = set()

        def dfs(i: int):
            visited.add(i)
            for j in range(n):
                if j not in visited and isConnected[i][j] == 1:
                    dfs(j)

        provinces = 0
        for i in range(n):
            if i not in visited:
                provinces += 1
                dfs(i)
        return provinces
```

### PHP

```php
class Solution {
    public function findCircleNum(array $isConnected): int {
        $n = count($isConnected);
        $visited = [];
        $provinces = 0;
        for ($i = 0; $i < $n; $i++) {
            if (!isset($visited[$i])) {
                $provinces++;
                $this->dfs($i, $isConnected, $n, $visited);
            }
        }
        return $provinces;
    }

    private function dfs(int $i, array $isConnected, int $n, array &$visited): void {
        $visited[$i] = true;
        for ($j = 0; $j < $n; $j++) {
            if (!isset($visited[$j]) && $isConnected[$i][$j] === 1) {
                $this->dfs($j, $isConnected, $n, $visited);
            }
        }
    }
}
```

### TypeScript

```typescript
function findCircleNum(isConnected: number[][]): number {
    const n = isConnected.length;
    const visited = new Set<number>();

    function dfs(i: number): void {
        visited.add(i);
        for (let j = 0; j < n; j++) {
            if (!visited.has(j) && isConnected[i][j] === 1) {
                dfs(j);
            }
        }
    }

    let provinces = 0;
    for (let i = 0; i < n; i++) {
        if (!visited.has(i)) {
            provinces++;
            dfs(i);
        }
    }
    return provinces;
}
```
