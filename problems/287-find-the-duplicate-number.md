# [287. Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]` inclusive.

There is only **one repeated number** in `nums`, return *this repeated number*.

You must solve the problem **without** modifying the array `nums` and using only constant extra space.

## Example 1:

**Input:** nums = [1,3,4,2,2]

**Diagram following `i → nums[i]` from index 0**

```text
0 -> 1 -> 3 -> 2 -> 4 -> 2 (repeat)
```

**Output:** 2

## Example 2:

**Input:** nums = [3,1,3,4,2]

**Diagram following `i → nums[i]` from index 0**

```text
0 -> 3 -> 4 -> 2 -> 3 (repeat)
```

**Output:** 3

## Example 3:

**Input:** nums = [3,3,3,3,3]

**Diagram following `i → nums[i]` from index 0**

```text
0 -> 3 -> 3 (repeat)
```

**Output:** 3

## Constraints:

- `1 <= n <= 105`
- `nums.length == n + 1`
- `1 <= nums[i] <= n`
- All the integers in `nums` appear only **once** except for **precisely one integer** which appears **two or more** times.

## Follow up:

- How can we prove that at least one duplicate number must exist in `nums`?
- Can you solve the problem in linear runtime complexity?

## Solutions

### Python

```python
class Solution:
    def meeting_point(self , nums:list[int])->int :
        slow , fast = 0 , 0 
        while True :
            slow = nums[slow]
            fast = nums[nums[fast]]
            if slow == fast :
                return slow 
    def findDuplicate(self, nums: list[int]) -> int:
        curr , meeting = 0 , self.meeting_point(nums)
        while curr != meeting :
            curr = nums[curr]
            meeting = nums[meeting]
        return curr

        
```

### PHP

```php
class Solution {
    private function meeting_point(array $nums): int {
        $slow = 0;
        $fast = 0;
        while (true) {
            $slow = $nums[$slow];
            $fast = $nums[$nums[$fast]];
            if ($slow === $fast) {
                return $slow;
            }
        }
    }

    public function findDuplicate(array $nums): int {
        $curr = 0;
        $meeting = $this->meeting_point($nums);
        while ($curr !== $meeting) {
            $curr = $nums[$curr];
            $meeting = $nums[$meeting];
        }
        return $curr;
    }
}
```

### TypeScript

```typescript
function meeting_point(nums: number[]): number {
    let slow = 0;
    let fast = 0;
    while (true) {
        slow = nums[slow];
        fast = nums[nums[fast]];
        if (slow === fast) {
            return slow;
        }
    }
}

function findDuplicate(nums: number[]): number {
    let curr = 0;
    let meeting = meeting_point(nums);
    while (curr !== meeting) {
        curr = nums[curr];
        meeting = nums[meeting];
    }
    return curr;
}
```
