# [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given an `m x n` integer matrix `matrix` with the following two properties:

- Each row is sorted in non-decreasing order.
- The first integer of each row is greater than the last integer of the previous row.

Given an integer `target`, return `true` *if* `target` *is in* `matrix` *or* `false` *otherwise*.

You must write a solution in `O(log(m * n))` time complexity.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/10/05/mat.jpg)

**Input:** matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3

**Matrix diagram** (brackets mark the target)

```text
 1  [3]   5   7
10   11  16  20
23   30  34  60
```

**Output:** true

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/10/05/mat2.jpg)

**Input:** matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13

**Matrix diagram** (row 1 spans 10 through 20, with 13 between 11 and 16)

```text
 1   3   5   7
10  11  16  20  <- candidate row
23  30  34  60
```

**Output:** false

## Constraints:

- `m == matrix.length`
- `n == matrix[i].length`
- `1 <= m, n <= 100`
- `-104 <= matrix[i][j], target <= 104`

## Solutions

### Python

```python
class Solution:
    def searchMatrix(self, matrix: list[list[int]], target: int) -> bool:
        rows = len(matrix)
        cols = len(matrix[0])
        top, bottom = 0 , rows - 1 
        row = - 1
        while  top <= bottom :
            m = (top + bottom) // 2 
            if matrix[m][0] <= target  <= matrix[m][-1] :
                row = m 
                break
            if target > matrix[m][-1]:
                top = m + 1 
            else :
                bottom = m - 1
        if row == -1 :
            return False 
        left , right = 0 , cols - 1 
        while left <= right :
            m = (left +  right ) // 2 
            if matrix[row][m] == target :
                return True 
            if matrix[row][m] > target:
                right = m - 1
            else :
                left = m + 1
        return False
```

### PHP

```php
class Solution {
    public function searchMatrix(array $matrix, int $target): bool {
        $rows = count($matrix);
        $cols = count($matrix[0]);
        $top = 0;
        $bottom = $rows - 1;
        $row = -1;
        while ($top <= $bottom) {
            $m = intdiv($top + $bottom, 2);
            if ($matrix[$m][0] <= $target && $target <= $matrix[$m][$cols - 1]) {
                $row = $m;
                break;
            }
            if ($target > $matrix[$m][$cols - 1]) {
                $top = $m + 1;
            } else {
                $bottom = $m - 1;
            }
        }
        if ($row === -1) {
            return false;
        }

        $left = 0;
        $right = $cols - 1;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            if ($matrix[$row][$m] === $target) {
                return true;
            }
            if ($matrix[$row][$m] > $target) {
                $right = $m - 1;
            } else {
                $left = $m + 1;
            }
        }
        return false;
    }
}
```

### TypeScript

```typescript
function searchMatrix(matrix: number[][], target: number): boolean {
    const rows = matrix.length;
    const cols = matrix[0].length;
    let top = 0;
    let bottom = rows - 1;
    let row = -1;
    while (top <= bottom) {
        const m = Math.floor((top + bottom) / 2);
        if (matrix[m][0] <= target && target <= matrix[m][cols - 1]) {
            row = m;
            break;
        }
        if (target > matrix[m][cols - 1]) {
            top = m + 1;
        } else {
            bottom = m - 1;
        }
    }
    if (row === -1) {
        return false;
    }

    let left = 0;
    let right = cols - 1;
    while (left <= right) {
        const m = Math.floor((left + right) / 2);
        if (matrix[row][m] === target) {
            return true;
        }
        if (matrix[row][m] > target) {
            right = m - 1;
        } else {
            left = m + 1;
        }
    }
    return false;
}
```
