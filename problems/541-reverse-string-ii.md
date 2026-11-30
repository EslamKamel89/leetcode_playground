# [541. Reverse String II](https://leetcode.com/problems/reverse-string-ii/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string `s` and an integer `k`, reverse the first `k` characters for every `2k` characters counting from the start of the string.

If there are fewer than `k` characters left, reverse all of them. If there are less than `2k` but greater than or equal to `k` characters, then reverse the first `k` characters and leave the other as original.

## Example 1:

**Input:** s = "abcdefg", k = 2

**Output:** "bacdfeg"

## Example 2:

**Input:** s = "abcd", k = 2

**Output:** "bacd"

## Constraints:

- `1 <= s.length <= 104`
- `s` consists of only lowercase English letters.
- `1 <= k <= 104`

## Solutions

### Python

```python
class Solution:
    def reverseStr(self, s: str, k: int) -> str:
        s = list(s)
        for i in range(0, len(s), 2 * k):
            left = i
            right = i + k - 1
            right = right if right < len(s) else len(s) - 1
            while left <= right:
                s[left], s[right] = s[right], s[left]
                left += 1
                right -= 1

        return "".join(s)
```

### PHP

```php
class Solution {
    public function reverseStr(string $s, int $k): string {
        $chars = str_split($s);
        $n = count($chars);
        for ($i = 0; $i < $n; $i += 2 * $k) {
            $left = $i;
            $right = min($i + $k - 1, $n - 1);
            while ($left <= $right) {
                [$chars[$left], $chars[$right]] = [$chars[$right], $chars[$left]];
                $left++;
                $right--;
            }
        }

        return implode('', $chars);
    }
}
```

### TypeScript

```typescript
function reverseStr(s: string, k: number): string {
    const chars = s.split("");
    const n = chars.length;
    for (let i = 0; i < n; i += 2 * k) {
        let left = i;
        let right = Math.min(i + k - 1, n - 1);
        while (left <= right) {
            [chars[left], chars[right]] = [chars[right], chars[left]];
            left++;
            right--;
        }
    }

    return chars.join("");
}
```
