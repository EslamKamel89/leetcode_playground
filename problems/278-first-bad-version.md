# 278. First Bad Version

Solved  
Easy  
Topics  
conpanies icon  
Companies

You are a product manager and currently leading a team to develop a new product. Unfortunately, the latest version of your product fails the quality check. Since each version is developed based on the previous version, all the versions after a bad version are also bad.

Suppose you have `n` versions `[1, 2, ..., n]` and you want to find out the first bad one, which causes all the following ones to be bad.

You are given an API `bool isBadVersion(version)` which returns whether `version` is bad. Implement a function to find the first bad version. You should minimize the number of calls to the API.

## Example 1:

**Input:** n = 5, bad = 4

**Diagram**

```text
Version  1     2     3     4     5
Status   good  good  good  bad   bad
                           ^
                           first bad version
```

**Output:** 4

**Explanation:**

```text
call isBadVersion(3) -> false
call isBadVersion(5) -> true
call isBadVersion(4) -> true
```

Then 4 is the first bad version.

## Example 2:

**Input:** n = 1, bad = 1

**Output:** 1

## Constraints:

- `1 <= bad <= n <= 231 - 1`

---

Seen this question in a real interview before?

1/6  
Yes  
No

Accepted  
2,298,736/4.8M  
Acceptance Rate  
47.9%  
Topics  
icon  
Companies  
Similar Questions  
Discussion (322)

Choose a type

Copyright © 2026 LeetCode. All rights reserved.

## Solutions

### Python

```python
# The isBadVersion API is already defined for you.
# def isBadVersion(version: int) -> bool:


class Solution:
    def firstBadVersion(self, n: int) -> int:
        left, right = 1, n
        while left <= right:
            m = (left + right) // 2
            if isBadVersion(m):
                right = m - 1
            else:
                left = m + 1
        return left
```

### PHP

```php
class Solution {
    public function firstBadVersion(int $n): int {
        $left = 1;
        $right = $n;
        while ($left <= $right) {
            $m = $left + intdiv($right - $left, 2);
            if (isBadVersion($m)) {
                $right = $m - 1;
            } else {
                $left = $m + 1;
            }
        }
        return $left;
    }
}
```

### TypeScript

```typescript
function solution(isBadVersion: (version: number) => boolean): (n: number) => number {
    return function firstBadVersion(n: number): number {
        let left = 1;
        let right = n;
        while (left <= right) {
            const m = left + Math.floor((right - left) / 2);
            if (isBadVersion(m)) {
                right = m - 1;
            } else {
                left = m + 1;
            }
        }
        return left;
    };
}
```
