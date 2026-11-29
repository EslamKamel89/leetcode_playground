# [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an integer array `nums` and an integer `k`, return *the* `k` *most frequent elements*. You may return the answer in **any order**.

## Example 1:

**Input:** nums = [1,1,1,2,2,3], k = 2

**Output:** [1,2]

## Example 2:

**Input:** nums = [1], k = 1

**Output:** [1]

## Example 3:

**Input:** nums = [1,2,1,2,1,2,3,1,3,2], k = 2

**Output:** [1,2]

## Constraints:

- `1 <= nums.length <= 105`
- `-104 <= nums[i] <= 104`
- `k` is in the range `[1, the number of unique elements in the array]`.
- It is **guaranteed** that the answer is **unique**.

**Follow up:** Your algorithm's time complexity must be better than `O(n log n)`, where n is the array's size.

## Solutions

### Python

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        freq = Counter(nums)
        freq = list(freq.items())
        freq.sort(key=lambda x: x[1], reverse=True)
        return [e[0] for e in freq[:k]]
```

### PHP

```php
class Solution {
    public function topKFrequent(array $nums, int $k): array {
        $freq = array_count_values($nums);
        arsort($freq, SORT_NUMERIC);
        return array_slice(array_keys($freq), 0, $k);
    }
}
```

### TypeScript

```typescript
function topKFrequent(nums: number[], k: number): number[] {
    const counts = new Map<number, number>();
    for (const num of nums) {
        counts.set(num, (counts.get(num) ?? 0) + 1);
    }

    const freq = Array.from(counts.entries());
    freq.sort((a, b) => b[1] - a[1]);
    return freq.slice(0, k).map(([num]) => num);
}
```
