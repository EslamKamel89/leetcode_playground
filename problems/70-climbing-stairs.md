# [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

You are climbing a staircase. It takes `n` steps to reach the top.

Each time you can either climb `1` or `2` steps. In how many distinct ways can you climb to the top?

## Example 1:

**Input:** n = 2

**Diagram** (0 is the starting position)

```text
0 -> 1 -> 2
0 ------> 2
```

**Output:** 2

**Explanation:** There are two ways to climb to the top.

1. 1 step + 1 step
2. 2 steps

## Example 2:

**Input:** n = 3

**Diagram** (0 is the starting position)

```text
0 -> 1 -> 2 -> 3
0 -> 1 ------> 3
0 ------> 2 -> 3
```

**Output:** 3

**Explanation:** There are three ways to climb to the top.

1. 1 step + 1 step + 1 step
2. 1 step + 2 steps
3. 2 steps + 1 step

## Constraints:

- `1 <= n <= 45`

## Solutions

### Python

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        if n <= 2:
            return n
        dp = [0] * n
        dp[0] = 1
        dp[1] = 2
        for i in range(2, n):
            dp[i] = dp[i - 1] + dp[i - 2]
        return dp[-1]
```

### PHP

```php
class Solution {
    public function climbStairs(int $n): int {
        if ($n <= 2) {
            return $n;
        }
        $dp = array_fill(0, $n, 0);
        $dp[0] = 1;
        $dp[1] = 2;
        for ($i = 2; $i < $n; $i++) {
            $dp[$i] = $dp[$i - 1] + $dp[$i - 2];
        }
        return $dp[$n - 1];
    }
}
```

### TypeScript

```typescript
function climbStairs(n: number): number {
    if (n <= 2) {
        return n;
    }
    const dp = new Array<number>(n).fill(0);
    dp[0] = 1;
    dp[1] = 2;
    for (let i = 2; i < n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n - 1];
}
```
