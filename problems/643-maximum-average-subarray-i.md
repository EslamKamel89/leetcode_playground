# [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given an integer array `nums` consisting of `n` elements, and an integer `k`.

Find a contiguous subarray whose **length is equal to** `k` that has the maximum average value and return *this value*. Any answer with a calculation error less than `10-5` will be accepted.

## Example 1:

**Input:** nums = [1,12,-5,-6,50,3], k = 4

**Output:** 12.75000

**Explanation:** Maximum average is (12 - 5 - 6 + 50) / 4 = 51 / 4 = 12.75

## Example 2:

**Input:** nums = [5], k = 1

**Output:** 5.00000

## Constraints:

- `n == nums.length`
- `1 <= k <= n <= 105`
- `-104 <= nums[i] <= 104`

## Solutions

### Python

```python
class Solution:
    def findMaxAverage(self, nums: List[int], k: int) -> float:
        curr_sum = sum(nums[:k])
        max_sum = curr_sum
        for i in range(k, len(nums)):
            curr_sum += nums[i]
            curr_sum -= nums[i - k]
            max_sum = max(max_sum, curr_sum)
        return max_sum / k
```

### PHP

```php
class Solution {
    public function findMaxAverage(array $nums, int $k): float {
        $curr_sum = array_sum(array_slice($nums, 0, $k));
        $max_sum = $curr_sum;
        $n = count($nums);
        for ($i = $k; $i < $n; $i++) {
            $curr_sum += $nums[$i];
            $curr_sum -= $nums[$i - $k];
            $max_sum = max($max_sum, $curr_sum);
        }
        return $max_sum / $k;
    }
}
```

### TypeScript

```typescript
function findMaxAverage(nums: number[], k: number): number {
    let curr_sum = nums.slice(0, k).reduce((sum, num) => sum + num, 0);
    let max_sum = curr_sum;
    for (let i = k; i < nums.length; i++) {
        curr_sum += nums[i];
        curr_sum -= nums[i - k];
        max_sum = Math.max(max_sum, curr_sum);
    }
    return max_sum / k;
}
```
