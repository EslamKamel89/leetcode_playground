# [198. House Robber](https://leetcode.com/problems/house-robber/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and **it will automatically contact the police if two adjacent houses were broken into on the same night**.

Given an integer array `nums` representing the amount of money of each house, return *the maximum amount of money you can rob tonight **without alerting the police***.

## Example 1:

**Input:** nums = [1,2,3,1]

**Diagram** (brackets mark the selected houses)

```text
House    1   2   3   4
Money   [1]  2  [3]  1
```

**Output:** 4

**Explanation:** Rob house 1 (money = 1) and then rob house 3 (money = 3). Total amount you can rob = 1 + 3 = 4.

## Example 2:

**Input:** nums = [2,7,9,3,1]

**Diagram** (brackets mark the selected houses)

```text
House    1   2   3   4   5
Money   [2]  7  [9]  3  [1]
```

**Output:** 12

**Explanation:** Rob house 1 (money = 2), rob house 3 (money = 9) and rob house 5 (money = 1). Total amount you can rob = 2 + 9 + 1 = 12.

## Constraints:

- `1 <= nums.length <= 100`
- `0 <= nums[i] <= 400`

## Solutions

### Python

```python
class Solution:
    def rob(self, nums: List[int]) -> int:
        dp = [0] * len(nums)
        for i in range(len(nums)):
            if i == 0:
                dp[i] = nums[i]
            elif i == 1:
                dp[i] = max(dp[0], nums[i])
            else:
                dp[i] = max(nums[i] + dp[i - 2], dp[i - 1])
        return dp[-1]
```

### PHP

```php
class Solution {
    public function rob(array $nums): int {
        $n = count($nums);
        $dp = array_fill(0, $n, 0);
        for ($i = 0; $i < $n; $i++) {
            if ($i === 0) {
                $dp[$i] = $nums[$i];
            } elseif ($i === 1) {
                $dp[$i] = max($dp[0], $nums[$i]);
            } else {
                $dp[$i] = max($nums[$i] + $dp[$i - 2], $dp[$i - 1]);
            }
        }
        return $dp[$n - 1];
    }
}
```

### TypeScript

```typescript
function rob(nums: number[]): number {
    const dp = new Array<number>(nums.length).fill(0);
    for (let i = 0; i < nums.length; i++) {
        if (i === 0) {
            dp[i] = nums[i];
        } else if (i === 1) {
            dp[i] = Math.max(dp[0], nums[i]);
        } else {
            dp[i] = Math.max(nums[i] + dp[i - 2], dp[i - 1]);
        }
    }
    return dp[nums.length - 1];
}
```
