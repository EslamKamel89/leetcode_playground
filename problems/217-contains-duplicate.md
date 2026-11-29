# [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an integer array `nums`, return `true` if any value appears **at least twice** in the array, and return `false` if every element is distinct.

## Example 1:

**Input:** nums = [1,2,3,1]

**Output:** true

**Explanation:**

The element 1 occurs at the indices 0 and 3.

## Example 2:

**Input:** nums = [1,2,3,4]

**Output:** false

**Explanation:**

All elements are distinct.

## Example 3:

**Input:** nums = [1,1,1,3,3,4,3,2,4,2]

**Output:** true

## Constraints:

- `1 <= nums.length <= 105`
- `-109 <= nums[i] <= 109`

---

Seen this question in a real interview before?

**1/6**

## Solutions

### Python

```python
class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        freq = defaultdict(int)
        for num in nums :
            if num in freq :
                return True 
            freq[num] += 1
        return False
        
```

### PHP

```php
class Solution {
    public function containsDuplicate(array $nums): bool {
        $freq = [];
        foreach ($nums as $num) {
            if (isset($freq[$num])) {
                return true;
            }
            $freq[$num] = ($freq[$num] ?? 0) + 1;
        }
        return false;
    }
}
```

### TypeScript

```typescript
function containsDuplicate(nums: number[]): boolean {
    const freq = new Map<number, number>();
    for (const num of nums) {
        if (freq.has(num)) {
            return true;
        }
        freq.set(num, (freq.get(num) ?? 0) + 1);
    }
    return false;
}
```
