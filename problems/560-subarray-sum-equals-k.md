# [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given an array of integers `nums` and an integer `k`, return *the total number of subarrays whose sum equals to* `k`.

A subarray is a contiguous **non-empty** sequence of elements within an array.

## Example 1:

**Input:** nums = [1,1,1], k = 2

**Output:** 2

## Example 2:

**Input:** nums = [1,2,3], k = 3

**Output:** 2

## Constraints:

- `1 <= nums.length <= 2 * 104`
- `-1000 <= nums[i] <= 1000`
- `-107 <= k <= 107`

---

Seen this question in a real interview before?

**1/6**

Yes

No

## Solutions

### Python

```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        prefixes = {0:1}
        prefix , res = 0 , 0
        for num in nums :
            prefix += num
            rem  = prefix - k 
            if rem in prefixes:
                res += prefixes[rem]
            prefixes[prefix] = prefixes.get(prefix , 0) + 1
        return res
            

        
```

### PHP

```php
class Solution {
    public function subarraySum(array $nums, int $k): int {
        $prefixes = [0 => 1];
        $prefix = 0;
        $res = 0;
        foreach ($nums as $num) {
            $prefix += $num;
            $rem = $prefix - $k;
            if (isset($prefixes[$rem])) {
                $res += $prefixes[$rem];
            }
            $prefixes[$prefix] = ($prefixes[$prefix] ?? 0) + 1;
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function subarraySum(nums: number[], k: number): number {
    const prefixes = new Map<number, number>([[0, 1]]);
    let prefix = 0;
    let res = 0;
    for (const num of nums) {
        prefix += num;
        const rem = prefix - k;
        const count = prefixes.get(rem);
        if (count !== undefined) {
            res += count;
        }
        prefixes.set(prefix, (prefixes.get(prefix) ?? 0) + 1);
    }
    return res;
}
```
