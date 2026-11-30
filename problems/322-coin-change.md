# [322. Coin Change](https://leetcode.com/problems/coin-change/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the **fewest** number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

You may assume that you have an infinite number of each kind of coin.

## Example 1:

**Input:** coins = [1,2,5], amount = 11

**Diagram** (running amount)

```text
0 --(+5)--> 5 --(+5)--> 10 --(+1)--> 11
```

**Output:** 3

**Explanation:** 11 = 5 + 5 + 1

## Example 2:

**Input:** coins = [2], amount = 3

**Diagram** (running amount)

```text
0 --(+2)--> 2 --(+2)--> 4 (past the target of 3)
```

**Output:** -1

## Example 3:

**Input:** coins = [1], amount = 0

**Diagram** (running amount)

```text
0 (already at the target)
```

**Output:** 0

## Constraints:

- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 231 - 1`
- `0 <= amount <= 104`

## Solutions

### Python

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        coins.sort()
        dp = [0] * (amount + 1)
        for i in range(1 , amount + 1) : 
            minn = float('inf')
            for coin in coins :
                diff = i - coin
                if diff < 0 :
                    break 
                minn = min(minn , dp[diff] + 1)
            dp[i] = minn
        return dp[-1] if dp[-1] < float('inf') else -1
```

### PHP

```php
class Solution {
    public function coinChange(array $coins, int $amount): int {
        sort($coins, SORT_NUMERIC);
        $dp = array_fill(0, $amount + 1, 0);
        for ($i = 1; $i <= $amount; $i++) {
            $minn = INF;
            foreach ($coins as $coin) {
                $diff = $i - $coin;
                if ($diff < 0) {
                    break;
                }
                $minn = min($minn, $dp[$diff] + 1);
            }
            $dp[$i] = $minn;
        }
        return $dp[$amount] < INF ? $dp[$amount] : -1;
    }
}
```

### TypeScript

```typescript
function coinChange(coins: number[], amount: number): number {
    coins.sort((a, b) => a - b);
    const dp = new Array<number>(amount + 1).fill(0);
    for (let i = 1; i <= amount; i++) {
        let minn = Infinity;
        for (const coin of coins) {
            const diff = i - coin;
            if (diff < 0) {
                break;
            }
            minn = Math.min(minn, dp[diff] + 1);
        }
        dp[i] = minn;
    }
    return dp[amount] < Infinity ? dp[amount] : -1;
}
```
