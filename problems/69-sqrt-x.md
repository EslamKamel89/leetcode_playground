# [69. Sqrt(x)](https://leetcode.com/problems/sqrtx/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given a non-negative integer `x`, return *the square root of* `x` *rounded down to the nearest integer*. The returned integer should be **non-negative** as well.

You **must not use** any built-in exponent function or operator.

- For example, do not use `pow(x, 0.5)` in c++ or `x ** 0.5` in python.

## Example 1:

**Input:** x = 4

**Search trace**

```text
Left  Right  Mid  Mid * Mid  Action
0     4      2    4          Set left to 3
3     4      3    9          Set right to 2
3     2      -    -          Return 2
```

**Output:** 2

**Explanation:** The square root of 4 is 2, so we return 2.

## Example 2:

**Input:** x = 8

**Search trace**

```text
Left  Right  Mid  Mid * Mid  Action
0     8      4    16         Set right to 3
0     3      1    1          Set left to 2
2     3      2    4          Set left to 3
3     3      3    9          Set right to 2
3     2      -    -          Return 2
```

**Output:** 2

**Explanation:** The square root of 8 is 2.82842..., and since we round it down to the nearest integer, 2 is returned.

## Constraints:

- `0 <= x <= 231 - 1`

## Solutions

### Python

```python
class Solution:
    def mySqrt(self, x: int) -> int:
        left, right = 0, x
        while left <= right:
            m = (left + right) // 2
            if m * m > x:
                right = m - 1
            else:
                left = m + 1
        return right
```

### PHP

```php
class Solution {
    public function mySqrt(int $x): int {
        $left = 0;
        $right = $x;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            if ($m * $m > $x) {
                $right = $m - 1;
            } else {
                $left = $m + 1;
            }
        }
        return $right;
    }
}
```

### TypeScript

```typescript
function mySqrt(x: number): number {
    let left = 0;
    let right = x;
    while (left <= right) {
        const m = Math.floor((left + right) / 2);
        if (m * m > x) {
            right = m - 1;
        } else {
            left = m + 1;
        }
    }
    return right;
}
```
