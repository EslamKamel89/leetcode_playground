# [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

If `target` is not found in the array, return `[-1, -1]`.

You must write an algorithm with `O(log n)` runtime complexity.

## Example 1:

**Input:** nums = [5,7,7,8,8,10], target = 8

**Diagram** (matching values are in brackets)

```text
Index   0   1   2   3   4   5
Value   5   7   7  [8] [8] 10
```

**Output:** [3,4]

## Example 2:

**Input:** nums = [5,7,7,8,8,10], target = 6

**Output:** [-1,-1]

## Example 3:

**Input:** nums = [], target = 0

**Output:** [-1,-1]

## Constraints:

- `0 <= nums.length <= 105`
- `-109 <= nums[i] <= 109`
- `nums` is a non-decreasing array.
- `-109 <= target <= 109`

## Solutions

### Python

```python
class Solution:
    def binary_search(self, nums: list[int], target: int, left_biased: bool):
        left, right = 0, len(nums) - 1
        res = -1
        while left <= right:
            m = (left + right) // 2
            mid = nums[m]
            if mid > target:
                right = m - 1
            elif mid < target:
                left = m + 1
            else:
                res = m
                if left_biased:
                    right = m - 1
                else:
                    left = m + 1
        return res

    def searchRange(self, nums: list[int], target: int) -> list[int]:
        return [
            self.binary_search(nums, target, True),
            self.binary_search(nums, target, False),
        ]
```

### PHP

```php
class Solution {
    private function binary_search(array $nums, int $target, bool $left_biased): int {
        $left = 0;
        $right = count($nums) - 1;
        $res = -1;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            $mid = $nums[$m];
            if ($mid > $target) {
                $right = $m - 1;
            } elseif ($mid < $target) {
                $left = $m + 1;
            } else {
                $res = $m;
                if ($left_biased) {
                    $right = $m - 1;
                } else {
                    $left = $m + 1;
                }
            }
        }
        return $res;
    }

    public function searchRange(array $nums, int $target): array {
        return [
            $this->binary_search($nums, $target, true),
            $this->binary_search($nums, $target, false),
        ];
    }
}
```

### TypeScript

```typescript
function searchRange(nums: number[], target: number): number[] {
    function binary_search(nums: number[], target: number, left_biased: boolean): number {
        let left = 0;
        let right = nums.length - 1;
        let res = -1;
        while (left <= right) {
            const m = Math.floor((left + right) / 2);
            const mid = nums[m];
            if (mid > target) {
                right = m - 1;
            } else if (mid < target) {
                left = m + 1;
            } else {
                res = m;
                if (left_biased) {
                    right = m - 1;
                } else {
                    left = m + 1;
                }
            }
        }
        return res;
    }

    return [binary_search(nums, target, true), binary_search(nums, target, false)];
}
```
