# [704. Binary Search](https://leetcode.com/problems/binary-search/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, then return its index. Otherwise, return `-1`.

You must write an algorithm with `O(log n)` runtime complexity.

## Example 1:

**Input:** nums = [-1,0,3,5,9,12], target = 9

**Search trace** (zero-based indices)

```text
Left  Right  Mid  Value  Action
0     5      2    3      Move left to 3
3     5      4    9      Return 4
```

**Output:** 4

**Explanation:** 9 exists in nums and its index is 4

## Example 2:

**Input:** nums = [-1,0,3,5,9,12], target = 2

**Search trace** (zero-based indices)

```text
Left  Right  Mid  Value  Action
0     5      2    3      Move right to 1
0     1      0   -1      Move left to 1
1     1      1    0      Move left to 2
2     1      -    -      Return -1
```

**Output:** -1

**Explanation:** 2 does not exist in nums so return -1

## Constraints:

- `1 <= nums.length <= 104`
- `-104 < nums[i], target < 104`
- All the integers in `nums` are **unique**.
- `nums` is sorted in ascending order.

## Solutions

### Python

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left, right = 0, len(nums) - 1
        while left <= right:
            m = (left + right) // 2
            mid = nums[m]
            if mid == target:
                return m
            elif mid > target:
                right = m - 1
            else:
                left = m + 1
        return -1
```

### PHP

```php
class Solution {
    public function search(array $nums, int $target): int {
        $left = 0;
        $right = count($nums) - 1;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            $mid = $nums[$m];
            if ($mid === $target) {
                return $m;
            } elseif ($mid > $target) {
                $right = $m - 1;
            } else {
                $left = $m + 1;
            }
        }
        return -1;
    }
}
```

### TypeScript

```typescript
function search(nums: number[], target: number): number {
    let left = 0;
    let right = nums.length - 1;
    while (left <= right) {
        const m = Math.floor((left + right) / 2);
        const mid = nums[m];
        if (mid === target) {
            return m;
        } else if (mid > target) {
            right = m - 1;
        } else {
            left = m + 1;
        }
    }
    return -1;
}
```
