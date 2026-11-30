# [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You must write an algorithm with `O(log n)` runtime complexity.

## Example 1:

**Input:** nums = [1,3,5,6], target = 5

**Search trace** (zero-based indices)

```text
Left  Right  Mid  Value  Action
0     3      1    3      Set left to 2
2     3      2    5      Return 2
```

**Output:** 2

## Example 2:

**Input:** nums = [1,3,5,6], target = 2

**Search trace** (zero-based indices)

```text
Left  Right  Mid  Value  Action
0     3      1    3      Set right to 0
0     0      0    1      Set left to 1
1     0      -    -      Return 1
```

**Output:** 1

## Example 3:

**Input:** nums = [1,3,5,6], target = 7

**Search trace** (zero-based indices)

```text
Left  Right  Mid  Value  Action
0     3      1    3      Set left to 2
2     3      2    5      Set left to 3
3     3      3    6      Set left to 4
4     3      -    -      Return 4
```

**Output:** 4

## Constraints:

- `1 <= nums.length <= 104`
- `-104 <= nums[i] <= 104`
- `nums` contains **distinct** values sorted in **ascending** order.
- `-104 <= target <= 104`

## Solutions

### Python

```python
class Solution:
    def searchInsert(self, nums: list[int], target: int) -> int:
        left , right = 0 , len(nums) - 1
        while left <= right :
            m = (left + right) // 2 
            mid = nums[m]
            if mid == target :
                return m 
            if mid < target :
                left = m + 1
            else :
                right = m - 1
        return left
        
```

### PHP

```php
class Solution {
    public function searchInsert(array $nums, int $target): int {
        $left = 0;
        $right = count($nums) - 1;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            $mid = $nums[$m];
            if ($mid === $target) {
                return $m;
            }
            if ($mid < $target) {
                $left = $m + 1;
            } else {
                $right = $m - 1;
            }
        }
        return $left;
    }
}
```

### TypeScript

```typescript
function searchInsert(nums: number[], target: number): number {
    let left = 0;
    let right = nums.length - 1;
    while (left <= right) {
        const m = Math.floor((left + right) / 2);
        const mid = nums[m];
        if (mid === target) {
            return m;
        }
        if (mid < target) {
            left = m + 1;
        } else {
            right = m - 1;
        }
    }
    return left;
}
```
