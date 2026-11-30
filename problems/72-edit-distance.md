# [72. Edit Distance](https://leetcode.com/problems/edit-distance/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given two strings `word1` and `word2`, return *the minimum number of operations required to convert `word1` to `word2`*.

You have the following three operations permitted on a word:

- Insert a character
- Delete a character
- Replace a character

## Example 1:

**Input:** word1 = "horse", word2 = "ros"

**Diagram**

```text
horse -> rorse -> rose -> ros
```

**Output:** 3

**Explanation:**

```text
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')
```

## Example 2:

**Input:** word1 = "intention", word2 = "execution"

**Diagram**

```text
intention -> inention -> enention -> exention -> exection -> execution
```

**Output:** 5

**Explanation:**

```text
intention -> inention (remove 't')
inention -> enention (replace 'i' with 'e')
enention -> exention (replace 'n' with 'x')
exention -> exection (replace 'n' with 'c')
exection -> execution (insert 'u')
```

## Constraints:

- `0 <= word1.length, word2.length <= 500`
- `word1` and `word2` consist of lowercase English letters.

## Solutions

### Python

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        grid = [[0 for _ in range(len(word1) + 1)] for _ in range(len(word2) + 1)]
        for r in range(len(grid)) :
            grid[r][0] = r
        for c in range(len(grid[0])):
            grid[0][c] = c
        for r in range(1,len(grid)):
            for c in range(1,len(grid[0])):
                if word1[c-1] == word2[r-1]:
                    grid[r][c] = grid[r-1][c-1]
                else :
                    grid[r][c] = min(
                        grid[r][c-1] ,
                        grid[r-1][c] ,
                        grid[r-1][c-1] ,
                    ) + 1
        return grid[-1][-1]
```

### PHP

```php
class Solution {
    public function minDistance(string $word1, string $word2): int {
        $cols = strlen($word1) + 1;
        $rows = strlen($word2) + 1;
        $grid = array_fill(0, $rows, array_fill(0, $cols, 0));
        for ($r = 0; $r < $rows; $r++) {
            $grid[$r][0] = $r;
        }
        for ($c = 0; $c < $cols; $c++) {
            $grid[0][$c] = $c;
        }
        for ($r = 1; $r < $rows; $r++) {
            for ($c = 1; $c < $cols; $c++) {
                if ($word1[$c - 1] === $word2[$r - 1]) {
                    $grid[$r][$c] = $grid[$r - 1][$c - 1];
                } else {
                    $grid[$r][$c] = min(
                        $grid[$r][$c - 1],
                        $grid[$r - 1][$c],
                        $grid[$r - 1][$c - 1]
                    ) + 1;
                }
            }
        }
        return $grid[$rows - 1][$cols - 1];
    }
}
```

### TypeScript

```typescript
function minDistance(word1: string, word2: string): number {
    const cols = word1.length + 1;
    const rows = word2.length + 1;
    const grid = Array.from({ length: rows }, () => new Array<number>(cols).fill(0));
    for (let r = 0; r < rows; r++) {
        grid[r][0] = r;
    }
    for (let c = 0; c < cols; c++) {
        grid[0][c] = c;
    }
    for (let r = 1; r < rows; r++) {
        for (let c = 1; c < cols; c++) {
            if (word1[c - 1] === word2[r - 1]) {
                grid[r][c] = grid[r - 1][c - 1];
            } else {
                grid[r][c] = Math.min(
                    grid[r][c - 1],
                    grid[r - 1][c],
                    grid[r - 1][c - 1],
                ) + 1;
            }
        }
    }
    return grid[rows - 1][cols - 1];
}
```
