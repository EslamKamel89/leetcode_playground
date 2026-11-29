# [259. 3Sum Smaller](https://leetcode.com/problems/3sum-smaller/)

**svg**

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of `n` integers `nums` and an integer `target`, find the number of index triplets `i`, `j`, `k` with `0 <= i < j < k < n` that satisfy the condition `nums[i] + nums[j] + nums[k] < target`.

## Example 1:

**Input:** nums = [-2,0,1,3], target = 2

**Output:** 2

**Explanation:** Because there are two triplets which sums are less than 2:

- [-2,0,1]
- [-2,0,3]

## Example 2:

**Input:** nums = [], target = 0

**Output:** 0

## Example 3:

**Input:** nums = [0], target = 0

**Output:** 0

## Constraints:

- `n == nums.length`
- `0 <= n <= 3500`
- `-100 <= nums[i] <= 100`
- `-100 <= target <= 100`
- The input is generated such that the answer is less than or equal to 109.

## Solutions

### Python

```python
class Solution:
    def threeSumSmaller(self, nums: List[int], target: int) -> int:
        res = 0
        nums.sort()
        for i in range(len(nums)):
            left , right = i + 1 , len(nums) - 1
            while left < right :
                total = nums[i] + nums[left] + nums[right]
                if total < target :
                    res += (right - left)
                    left += 1 
                else :
                    right -= 1 
        return res
```

### PHP

```php
class Solution {
    public function threeSumSmaller(array $nums, int $target): int {
        $res = 0;
        sort($nums, SORT_NUMERIC);
        $n = count($nums);
        for ($i = 0; $i < $n; $i++) {
            $left = $i + 1;
            $right = $n - 1;
            while ($left < $right) {
                $total = $nums[$i] + $nums[$left] + $nums[$right];
                if ($total < $target) {
                    $res += $right - $left;
                    $left++;
                } else {
                    $right--;
                }
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function threeSumSmaller(nums: number[], target: number): number {
    let res = 0;
    nums.sort((a, b) => a - b);
    for (let i = 0; i < nums.length; i++) {
        let left = i + 1;
        let right = nums.length - 1;
        while (left < right) {
            const total = nums[i] + nums[left] + nums[right];
            if (total < target) {
                res += right - left;
                left++;
            } else {
                right--;
            }
        }
    }
    return res;
}
```
