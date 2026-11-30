# [402. Remove K Digits](https://leetcode.com/problems/remove-k-digits/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given string num representing a non-negative integer `num`, and an integer `k`, return *the smallest possible integer after removing* `k` *digits from* `num`.

## Example 1:

**Input:** num = "1432219", k = 3

**Diagram** (brackets mark the removed digits)

```text
1 [4] [3] 2 [2] 1 9 -> 1219
```

**Output:** "1219"

**Explanation:** Remove the three digits 4, 3, and 2 to form the new number 1219 which is the smallest.

## Example 2:

**Input:** num = "10200", k = 1

**Diagram** (brackets mark the removed digit)

```text
[1] 0 2 0 0 -> 0200 -> 200 (drop the leading zero)
```

**Output:** "200"

**Explanation:** Remove the leading 1 and the number is 200. Note that the output must not contain leading zeroes.

## Example 3:

**Input:** num = "10", k = 2

**Diagram** (brackets mark the removed digits)

```text
[1] [0] -> empty -> 0
```

**Output:** "0"

**Explanation:** Remove all the digits from the number and it is left with nothing which is 0.

## Constraints:

- `1 <= k <= num.length <= 105`
- `num` consists of only digits.
- `num` does not have any leading zeros except for the zero itself.

## Solutions

### Python

```python
class Solution:
    def removeKdigits(self, num: str, k: int) -> str:
        stack = []
        count = 0 
        for n in num :
            while stack and stack[-1] > n and count < k:
                count += 1
                stack.pop()
            stack.append(n)
        while count < k :
            stack.pop()
            count += 1
        while stack and stack[0] == '0':
            stack = stack[1:]
        res = ''.join(stack)
        return res if res else '0'
            
        
```

### PHP

```php
class Solution {
    public function removeKdigits(string $num, int $k): string {
        $stack = [];
        $count = 0;
        $length = strlen($num);
        for ($i = 0; $i < $length; $i++) {
            $n = $num[$i];
            while ($stack !== [] && $stack[count($stack) - 1] > $n && $count < $k) {
                $count++;
                array_pop($stack);
            }
            $stack[] = $n;
        }
        while ($count < $k) {
            array_pop($stack);
            $count++;
        }
        while ($stack !== [] && $stack[0] === '0') {
            $stack = array_slice($stack, 1);
        }
        $res = implode('', $stack);
        return $res !== '' ? $res : '0';
    }
}
```

### TypeScript

```typescript
function removeKdigits(num: string, k: number): string {
    let stack: string[] = [];
    let count = 0;
    for (const n of num) {
        while (stack.length > 0 && stack[stack.length - 1] > n && count < k) {
            count++;
            stack.pop();
        }
        stack.push(n);
    }
    while (count < k) {
        stack.pop();
        count++;
    }
    while (stack.length > 0 && stack[0] === "0") {
        stack = stack.slice(1);
    }
    const res = stack.join("");
    return res || "0";
}
```
