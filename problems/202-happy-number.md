# [202. Happy Number](https://leetcode.com/problems/happy-number/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Write an algorithm to determine if a number `n` is happy.

A **happy number** is a number defined by the following process:

- Starting with any positive integer, replace the number by the sum of the squares of its digits.
- Repeat the process until the number equals 1 (where it will stay), or it **loops endlessly in a cycle** which does not include 1.
- Those numbers for which this process **ends in 1** are happy.

Return `true` *if* `n` *is a happy number, and* `false` *if not*.

## Example 1:

**Input:** n = 19

**Output:** true

**Explanation:**

```text
12 + 92 = 82
82 + 22 = 68
62 + 82 = 100
12 + 02 + 02 = 1
```

## Example 2:

**Input:** n = 2

**Output:** false

## Constraints:

- `1 <= n <= 231 - 1`

## Solutions

### Python

```python
class Solution:
    def next(self, n: int) -> int:
        return sum(int(num) ** 2 for num in list(str(n)))

    def isHappy(self, n: int) -> bool:
        slow, fast = n, n
        while True:
            slow = self.next(slow)
            fast = self.next(self.next(fast))
            if 1 in [slow, fast]:
                return True
            if slow == fast:
                return False
```

### PHP

```php
class Solution {
    private function next(int $n): int {
        $sum = 0;
        foreach (str_split((string) $n) as $num) {
            $sum += (int) $num ** 2;
        }
        return $sum;
    }

    public function isHappy(int $n): bool {
        $slow = $n;
        $fast = $n;
        while (true) {
            $slow = $this->next($slow);
            $fast = $this->next($this->next($fast));
            if ($slow === 1 || $fast === 1) {
                return true;
            }
            if ($slow === $fast) {
                return false;
            }
        }
    }
}
```

### TypeScript

```typescript
function isHappy(n: number): boolean {
    function next(n: number): number {
        let sum = 0;
        for (const num of String(n)) {
            sum += Number(num) ** 2;
        }
        return sum;
    }

    let slow = n;
    let fast = n;
    while (true) {
        slow = next(slow);
        fast = next(next(fast));
        if (slow === 1 || fast === 1) {
            return true;
        }
        if (slow === fast) {
            return false;
        }
    }
}
```
