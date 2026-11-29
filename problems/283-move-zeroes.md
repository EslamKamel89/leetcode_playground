# [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Note** that you must do this in-place without making a copy of the array.

## Example 1:

**Input:** nums = [0,1,0,3,12]

**Output:** [1,3,12,0,0]

## Example 2:

**Input:** nums = [0]

**Output:** [0]

## Constraints:

- `1 <= nums.length <= 104`
- `-231 <= nums[i] <= 231 - 1`

## Solutions

### Python

```python
class Solution:
    def moveZeroes(self, nums: List[int]) -> None:
        """
        Do not return anything, modify nums in-place instead.
        """
        write = 0
        for read in range(len(nums)):
            if nums[read] != 0:
                nums[write] = nums[read]
                write += 1
        for i in range(write, len(nums)):
            nums[i] = 0
```

### PHP

```php
class Solution {
    public function moveZeroes(array &$nums): void {
        $write = 0;
        $n = count($nums);
        for ($read = 0; $read < $n; $read++) {
            if ($nums[$read] !== 0) {
                $nums[$write] = $nums[$read];
                $write++;
            }
        }
        for ($i = $write; $i < $n; $i++) {
            $nums[$i] = 0;
        }
    }
}
```

### TypeScript

```typescript
function moveZeroes(nums: number[]): void {
    let write = 0;
    for (let read = 0; read < nums.length; read++) {
        if (nums[read] !== 0) {
            nums[write] = nums[read];
            write++;
        }
    }
    for (let i = write; i < nums.length; i++) {
        nums[i] = 0;
    }
}
```
