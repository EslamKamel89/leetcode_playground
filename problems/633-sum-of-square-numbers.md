# [633. Sum of Square Numbers](https://leetcode.com/problems/sum-of-square-numbers/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a non-negative integer `c`, decide whether there're two integers `a` and `b` such that `a2 + b2 = c`.

## Example 1:

**Input:** c = 5

**Output:** true

**Explanation:** 1 \* 1 + 2 \* 2 = 5

## Example 2:

**Input:** c = 3

**Output:** false

## Constraints:

- `0 <= c <= 231 - 1`

## Solutions

### Python

```python
class Solution:
    def judgeSquareSum(self, c: int) -> bool:
        left, right = 0, int(sqrt(c))
        while left <= right:
            m = left**2 + right**2
            if m == c:
                return True
            if m > c:
                right -= 1
            else:
                left += 1
        return False
```

### PHP

```php
class Solution {
    public function judgeSquareSum(int $c): bool {
        $left = 0;
        $right = (int) sqrt($c);
        while ($left <= $right) {
            $m = $left ** 2 + $right ** 2;
            if ($m === $c) {
                return true;
            }
            if ($m > $c) {
                $right--;
            } else {
                $left++;
            }
        }
        return false;
    }
}
```

### TypeScript

```typescript
function judgeSquareSum(c: number): boolean {
    let left = 0;
    let right = Math.floor(Math.sqrt(c));
    while (left <= right) {
        const m = left ** 2 + right ** 2;
        if (m === c) {
            return true;
        }
        if (m > c) {
            right--;
        } else {
            left++;
        }
    }
    return false;
}
```
