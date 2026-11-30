# [532. K-diff Pairs in an Array](https://leetcode.com/problems/k-diff-pairs-in-an-array/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of integers `nums` and an integer `k`, return *the number of **unique** k-diff pairs in the array*.

A **k-diff** pair is an integer pair `(nums[i], nums[j])`, where the following are true:

- `0 <= i, j < nums.length`
- `i != j`
- `|nums[i] - nums[j]| == k`

**Notice** that `|val|` denotes the absolute value of `val`.

## Example 1:

**Input:** nums = [3,1,4,1,5], k = 2

**Output:** 2

**Explanation:** There are two 2-diff pairs in the array, (1, 3) and (3, 5). Although we have two 1s in the input, we should only return the number of **unique** pairs.

## Example 2:

**Input:** nums = [1,2,3,4,5], k = 1

**Output:** 4

**Explanation:** There are four 1-diff pairs in the array, (1, 2), (2, 3), (3, 4) and (4, 5).

## Example 3:

**Input:** nums = [1,3,1,5,4], k = 0

**Output:** 1

**Explanation:** There is one 0-diff pair in the array, (1, 1).

## Constraints:

- `1 <= nums.length <= 104`
- `-107 <= nums[i] <= 107`
- `0 <= k <= 107`

## Solutions

### Python

```python
class Solution:
    def findPairs(self, nums: List[int], k: int) -> int:
        count = 0 
        if k == 0 :
            freq = Counter(nums)
            for _ , f in freq.items():
                if f > 1 :
                    count += 1
            return count 
        unique = set(nums)
        for num in unique :
            if num + k in unique :
                count += 1
        return count 
```

### PHP

```php
class Solution {
    public function findPairs(array $nums, int $k): int {
        $count = 0;
        if ($k === 0) {
            $freq = array_count_values($nums);
            foreach ($freq as $f) {
                if ($f > 1) {
                    $count++;
                }
            }
            return $count;
        }

        $unique = array_fill_keys($nums, true);
        foreach ($unique as $num => $present) {
            if (isset($unique[$num + $k])) {
                $count++;
            }
        }
        return $count;
    }
}
```

### TypeScript

```typescript
function findPairs(nums: number[], k: number): number {
    let count = 0;
    if (k === 0) {
        const freq = new Map<number, number>();
        for (const num of nums) {
            freq.set(num, (freq.get(num) ?? 0) + 1);
        }
        for (const f of freq.values()) {
            if (f > 1) {
                count++;
            }
        }
        return count;
    }

    const unique = new Set(nums);
    for (const num of unique) {
        if (unique.has(num + k)) {
            count++;
        }
    }
    return count;
}
```
