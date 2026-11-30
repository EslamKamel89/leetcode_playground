# [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of positive integers `nums` and a positive integer `target`, return *the **minimal length** of a subarray whose sum is greater than or equal to* `target`. If there is no such subarray, return `0` instead.

## Example 1:

**Input:** target = 7, nums = [2,3,1,2,4,3]

**Output:** 2

**Explanation:** The subarray [4,3] has the minimal length under the problem constraint.

## Example 2:

**Input:** target = 4, nums = [1,4,4]

**Output:** 1

## Example 3:

**Input:** target = 11, nums = [1,1,1,1,1,1,1,1]

**Output:** 0

## Constraints:

- `1 <= target <= 109`
- `1 <= nums.length <= 105`
- `1 <= nums[i] <= 104`

**Follow up:** If you have figured out the `O(n)` solution, try coding another solution of which the time complexity is `O(n log(n))`.

## Solutions

### Python

```python
class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        start, res = 0, float("inf")
        total = 0
        for end, entering in enumerate(nums):
            total += entering
            while total >= target:
                leaving = nums[start]
                start += 1
                total -= leaving
                res = min(res, end - start + 1)
        return res + 1 if res != float("inf") else 0
```

### PHP

```php
class Solution {
    public function minSubArrayLen(int $target, array $nums): int {
        $start = 0;
        $res = INF;
        $total = 0;
        foreach ($nums as $end => $entering) {
            $total += $entering;
            while ($total >= $target) {
                $leaving = $nums[$start];
                $start++;
                $total -= $leaving;
                $res = min($res, $end - $start + 1);
            }
        }
        return $res !== INF ? $res + 1 : 0;
    }
}
```

### TypeScript

```typescript
function minSubArrayLen(target: number, nums: number[]): number {
    let start = 0;
    let res = Infinity;
    let total = 0;
    for (const [end, entering] of nums.entries()) {
        total += entering;
        while (total >= target) {
            const leaving = nums[start];
            start++;
            total -= leaving;
            res = Math.min(res, end - start + 1);
        }
    }
    return res !== Infinity ? res + 1 : 0;
}
```
