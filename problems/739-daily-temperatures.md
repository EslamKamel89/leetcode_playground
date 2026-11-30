# [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given an array of integers `temperatures` represents the daily temperatures, return *an array* `answer` *such that* `answer[i]` *is the number of days you have to wait after the* `ith` *day to get a warmer temperature*. If there is no future day for which this is possible, keep `answer[i] == 0` instead.

## Example 1:

**Input:** temperatures = [73,74,75,71,69,72,76,73]

**Diagram**

```text
Day index         0   1   2   3   4   5   6   7
Temperature      73  74  75  71  69  72  76  73
Next warmer day   1   2   6   5   5   6   -   -
Days to wait      1   1   4   2   1   1   0   0
```

**Output:** [1,1,4,2,1,1,0,0]

## Example 2:

**Input:** temperatures = [30,40,50,60]

**Output:** [1,1,1,0]

## Example 3:

**Input:** temperatures = [30,60,90]

**Output:** [1,1,0]

## Constraints:

- `1 <= temperatures.length <= 105`
- `30 <= temperatures[i] <= 100`

## Solutions

### Python

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        res = [0] * len(temperatures)
        stack = []  # [[temp , index]]

        for i, temp in enumerate(temperatures):
            while stack and stack[-1][0] < temp:
                _, n = stack.pop()
                res[n] = i - n
            stack.append([temp, i])

        return res
```

### PHP

```php
class Solution {
    public function dailyTemperatures(array $temperatures): array {
        $res = array_fill(0, count($temperatures), 0);
        $stack = []; // [temperature, index] pairs

        foreach ($temperatures as $i => $temp) {
            while ($stack !== [] && $stack[count($stack) - 1][0] < $temp) {
                [, $n] = array_pop($stack);
                $res[$n] = $i - $n;
            }
            $stack[] = [$temp, $i];
        }

        return $res;
    }
}
```

### TypeScript

```typescript
function dailyTemperatures(temperatures: number[]): number[] {
    const res = new Array<number>(temperatures.length).fill(0);
    const stack: [number, number][] = []; // [temperature, index] pairs

    for (const [i, temp] of temperatures.entries()) {
        while (stack.length > 0 && stack[stack.length - 1][0] < temp) {
            const [, n] = stack.pop()!;
            res[n] = i - n;
        }
        stack.push([temp, i]);
    }

    return res;
}
```
