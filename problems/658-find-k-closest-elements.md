# [658. Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a **sorted** integer array `arr`, two integers `k` and `x`, return the `k` closest integers to `x` in the array. The result should also be sorted in ascending order.

An integer `a` is closer to `x` than an integer `b` if:

- `|a - x| < |b - x|`, or
- `|a - x| == |b - x|` and `a < b`

## Example 1:

**Input:** arr = [1,2,3,4,5], k = 4, x = 3

**Diagram** (brackets mark the retained range)

```text
Value          [1   2   3   4]   5
Distance to 3   2   1   0   1    2
```

**Output:** [1,2,3,4]

## Example 2:

**Input:** arr = [1,1,2,3,4,5], k = 4, x = -1

**Diagram** (brackets mark the retained range)

```text
Value           [1   1   2   3]   4   5
Distance to -1   2   2   3   4    5   6
```

**Output:** [1,1,2,3]

## Constraints:

- `1 <= k <= arr.length`
- `1 <= arr.length <= 104`
- `arr` is sorted in **ascending** order.
- `-104 <= arr[i], x <= 104`

## Solutions

### Python

```python
class Solution:
    def findClosestElements(self, arr: List[int], k: int, x: int) -> List[int]:
        left , right = 0 , len(arr) - 1 
        while right - left >= k :
            if abs(arr[left] - x) <= abs(arr[right] - x) :
                right -= 1 
            else :
                left += 1
        return arr[left:right+1]
        
```

### PHP

```php
class Solution {
    public function findClosestElements(array $arr, int $k, int $x): array {
        $left = 0;
        $right = count($arr) - 1;
        while ($right - $left >= $k) {
            if (abs($arr[$left] - $x) <= abs($arr[$right] - $x)) {
                $right--;
            } else {
                $left++;
            }
        }
        return array_slice($arr, $left, $right - $left + 1);
    }
}
```

### TypeScript

```typescript
function findClosestElements(arr: number[], k: number, x: number): number[] {
    let left = 0;
    let right = arr.length - 1;
    while (right - left >= k) {
        if (Math.abs(arr[left] - x) <= Math.abs(arr[right] - x)) {
            right--;
        } else {
            left++;
        }
    }
    return arr.slice(left, right + 1);
}
```
