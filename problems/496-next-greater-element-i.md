# 496. Next Greater Element I

Solved  
Easy  
Topics  
conpanies icon  
Companies

The next greater element of some element `x` in an array is the first greater element that is to the right of `x` in the same array.

You are given two distinct 0-indexed integer arrays `nums1` and `nums2`, where `nums1` is a subset of `nums2`.

For each `0 <= i < nums1.length`, find the index `j` such that `nums1[i] == nums2[j]` and determine the next greater element of `nums2[j]` in `nums2`. If there is no next greater element, then the answer for this query is `-1`.

Return an array `ans` of length `nums1.length` such that `ans[i]` is the next greater element as described above.

## Example 1:

**Input:** nums1 = [4,1,2], nums2 = [1,3,4,2]

**Diagram** (next greater element for each query)

```text
Value in nums2   1   3   4   2
Query result     3   -  -1  -1

- means the value was not queried.
```

**Output:** [-1,3,-1]

**Explanation:** The next greater element for each value of nums1 is as follows:

- 4 is underlined in nums2 = [1,3,<u>4</u>,2]. There is no next greater element, so the answer is -1.
- 1 is underlined in nums2 = [<u>1</u>,3,4,2]. The next greater element is 3.
- 2 is underlined in nums2 = [1,3,4,<u>2</u>]. There is no next greater element, so the answer is -1.

## Example 2:

**Input:** nums1 = [2,4], nums2 = [1,2,3,4]

**Diagram** (next greater element for each query)

```text
Value in nums2   1   2   3   4
Query result     -   3   -  -1

- means the value was not queried.
```

**Output:** [3,-1]

**Explanation:** The next greater element for each value of nums1 is as follows:

- 2 is underlined in nums2 = [1,<u>2</u>,3,4]. The next greater element is 3.
- 4 is underlined in nums2 = [1,2,3,<u>4</u>]. There is no next greater element, so the answer is -1.

## Constraints:

- `1 <= nums1.length <= nums2.length <= 1000`
- `0 <= nums1[i], nums2[i] <= 104`
- All integers in nums1 and nums2 are unique.
- All the integers of nums1 also appear in nums2.

**Follow up:** Could you find an `O(nums1.length + nums2.length)` solution?

## Solutions

### Python

```python
class Solution:
    def nextGreaterElement(
        self,
        nums1: list[int],
        nums2: list[int],
    ) -> list[int]:
        nums1_hash = {num : i for i , num in enumerate(nums1)}
        stack = []
        res = [-1] * len(nums1)
        for num in nums2:
            while stack and stack[-1] < num :
                val = stack.pop()
                res[nums1_hash[val]] = num
            if num in nums1:
                stack.append(num)
        return res
```

### PHP

```php
class Solution {
    public function nextGreaterElement(array $nums1, array $nums2): array {
        $nums1_hash = array_flip($nums1);
        $stack = [];
        $res = array_fill(0, count($nums1), -1);
        foreach ($nums2 as $num) {
            while ($stack !== [] && $stack[count($stack) - 1] < $num) {
                $val = array_pop($stack);
                $res[$nums1_hash[$val]] = $num;
            }
            if (in_array($num, $nums1, true)) {
                $stack[] = $num;
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function nextGreaterElement(nums1: number[], nums2: number[]): number[] {
    const nums1_hash = new Map<number, number>();
    for (const [i, num] of nums1.entries()) {
        nums1_hash.set(num, i);
    }
    const stack: number[] = [];
    const res = new Array<number>(nums1.length).fill(-1);
    for (const num of nums2) {
        while (stack.length > 0 && stack[stack.length - 1] < num) {
            const val = stack.pop()!;
            res[nums1_hash.get(val)!] = num;
        }
        if (nums1.includes(num)) {
            stack.push(num);
        }
    }
    return res;
}
```
