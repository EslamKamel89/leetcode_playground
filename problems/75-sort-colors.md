# 75. Sort Colors

Code  
Testcase  
Testcase  
Test Result  
Leet

Solved  
Medium  
Topics  
conpanies icon  
Companies  
Hint

You are given an array `nums` with `n` objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers `0`, `1`, and `2` to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.

## Example 1:

**Input:** nums = [2,0,2,1,1,0]

**Output:** [0,0,1,1,2,2]

**Explanation:**

The array has two 0s, two 1s, and two 2s. Sorting them in-place places all 0s first, then all 1s, then all 2s.

## Example 2:

**Input:** nums = [2,0,1]

**Output:** [0,1,2]

**Explanation:**

The array has one each of 0, 1, and 2, arranged in-place in the order 0, 1, 2.

## Constraints:

- `n == nums.length`
- `1 <= n <= 300`
- `nums[i]` is either `0`, `1`, or `2`.

**Follow up:** Could you come up with a one-pass algorithm using only constant extra space?

## Solutions

### Python

```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        """
        Do not return anything, modify nums in-place instead.
        """
        n = len(nums)
        if n in [1, 0]:
            return
        write = 0
        for read in range(n):
            if nums[read] == 0:
                nums[read], nums[write] = nums[write], nums[read]
                write += 1
        for read in range(write, n):
            if nums[read] == 1:
                nums[read], nums[write] = nums[write], nums[read]
                write += 1
```

### PHP

```php
class Solution {
    public function sortColors(array &$nums): void {
        $n = count($nums);
        if ($n < 2) {
            return;
        }

        $write = 0;
        for ($read = 0; $read < $n; $read++) {
            if ($nums[$read] === 0) {
                [$nums[$read], $nums[$write]] = [$nums[$write], $nums[$read]];
                $write++;
            }
        }
        for ($read = $write; $read < $n; $read++) {
            if ($nums[$read] === 1) {
                [$nums[$read], $nums[$write]] = [$nums[$write], $nums[$read]];
                $write++;
            }
        }
    }
}
```

### TypeScript

```typescript
function sortColors(nums: number[]): void {
    const n = nums.length;
    if (n < 2) {
        return;
    }

    let write = 0;
    for (let read = 0; read < n; read++) {
        if (nums[read] === 0) {
            [nums[read], nums[write]] = [nums[write], nums[read]];
            write++;
        }
    }
    for (let read = write; read < n; read++) {
        if (nums[read] === 1) {
            [nums[read], nums[write]] = [nums[write], nums[read]];
            write++;
        }
    }
}
```
