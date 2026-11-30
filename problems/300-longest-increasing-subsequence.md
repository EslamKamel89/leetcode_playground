# [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an integer array `nums`, return *the length of the longest **strictly increasing subsequence***.

## Example 1:

**Input:** nums = [10,9,2,5,3,7,101,18]

**Diagram** (brackets mark one longest increasing subsequence)

```text
10  9  [2]  5  [3]  [7]  [101]  18
```

**Output:** 4

**Explanation:** The longest increasing subsequence is [2,3,7,101], therefore the length is 4.

## Example 2:

**Input:** nums = [0,1,0,3,2,3]

**Diagram** (brackets mark one longest increasing subsequence)

```text
[0]  [1]  0  3  [2]  [3]
```

**Output:** 4

## Example 3:

**Input:** nums = [7,7,7,7,7,7,7]

**Diagram** (brackets mark one longest increasing subsequence)

```text
[7]  7  7  7  7  7  7
```

**Output:** 1

## Constraints:

- `1 <= nums.length <= 2500`
- `-104 <= nums[i] <= 104`

**Follow up:** Can you come up with an algorithm that runs in `O(n log(n))` time complexity?

## Solutions

### Python

```python
class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        n = len(nums)
        dp = [1] * n
        for i in range(1, n):
            for j in range(i):
                if nums[i] > nums[j]:
                    dp[i] = max(dp[i], 1 + dp[j])
        return max(dp)
```

### PHP

```php
class Solution {
    public function lengthOfLIS(array $nums): int {
        $n = count($nums);
        $dp = array_fill(0, $n, 1);
        for ($i = 1; $i < $n; $i++) {
            for ($j = 0; $j < $i; $j++) {
                if ($nums[$i] > $nums[$j]) {
                    $dp[$i] = max($dp[$i], 1 + $dp[$j]);
                }
            }
        }
        return max($dp);
    }
}
```

### TypeScript

```typescript
function lengthOfLIS(nums: number[]): number {
    const n = nums.length;
    const dp = new Array<number>(n).fill(1);
    for (let i = 1; i < n; i++) {
        for (let j = 0; j < i; j++) {
            if (nums[i] > nums[j]) {
                dp[i] = Math.max(dp[i], 1 + dp[j]);
            }
        }
    }
    return Math.max(...dp);
}
```
