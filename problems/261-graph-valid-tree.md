# 261. Graph Valid Tree

Solved  
Medium  
Topics  
conpanies icon  
Companies  
Hint

You have a graph of `n` nodes labeled from `0` to `n - 1`. You are given an integer `n` and a list of edges where `edges[i] = [ai, bi]` indicates that there is an undirected edge between nodes `ai` and `bi` in the graph.

Return `true` if the edges of the given graph make up a valid tree, and `false` otherwise.

## Example 1:

**Input:** n = 5, edges = [[0,1],[0,2],[0,3],[1,4]]

**Diagram**

```text
2 --- 0 --- 3
      |
      1 --- 4
```

**Output:** true

## Example 2:

**Input:** n = 5, edges = [[0,1],[1,2],[2,3],[1,3],[1,4]]

**Diagram** (cycle: 1 → 2 → 3 → 1)

```text
0 --- 1 --- 4
     / \
    2---3
```

**Output:** false

## Constraints:

- `1 <= n <= 2000`
- `0 <= edges.length <= 5000`
- `edges[i].length == 2`
- `0 <= ai, bi < n`
- `ai != bi`
- There are no self-loops or repeated edges.

## Solutions

### Python

```python
from typing import List


class Solution:
    def validTree(self, n: int, edges: List[List[int]]) -> bool:
        if not n:
            return True
        adj = {i: [] for i in range(n)}
        for n1, n2 in edges:
            adj[n1].append(n2)
            adj[n2].append(n1)
        visited = set()

        def dfs(i: int, prev: int) -> bool:
            if i in visited:
                return False
            visited.add(i)
            for nei in adj[i]:
                if nei == prev:
                    continue
                if not dfs(nei, i):
                    return False
            return True

        return dfs(0, -1) and len(visited) == n
```

### PHP

```php
class Solution {
    public function validTree(int $n, array $edges): bool {
        if ($n === 0) {
            return true;
        }
        $adj = array_fill(0, $n, []);
        foreach ($edges as [$n1, $n2]) {
            $adj[$n1][] = $n2;
            $adj[$n2][] = $n1;
        }
        $visited = [];

        return $this->dfs(0, -1, $adj, $visited) && count($visited) === $n;
    }

    private function dfs(int $i, int $prev, array $adj, array &$visited): bool {
        if (isset($visited[$i])) {
            return false;
        }
        $visited[$i] = true;
        foreach ($adj[$i] as $nei) {
            if ($nei === $prev) {
                continue;
            }
            if (!$this->dfs($nei, $i, $adj, $visited)) {
                return false;
            }
        }
        return true;
    }
}
```

### TypeScript

```typescript
function validTree(n: number, edges: number[][]): boolean {
    if (n === 0) {
        return true;
    }
    const adj = Array.from({ length: n }, (): number[] => []);
    for (const [n1, n2] of edges) {
        adj[n1].push(n2);
        adj[n2].push(n1);
    }
    const visited = new Set<number>();

    function dfs(i: number, prev: number): boolean {
        if (visited.has(i)) {
            return false;
        }
        visited.add(i);
        for (const nei of adj[i]) {
            if (nei === prev) {
                continue;
            }
            if (!dfs(nei, i)) {
                return false;
            }
        }
        return true;
    }

    return dfs(0, -1) && visited.size === n;
}
```
