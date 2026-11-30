# [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given a string `s` and an integer `k`. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most `k` times.

Return *the length of the longest substring containing the same letter you can get after performing the above operations*.

## Example 1:

**Input:** s = "ABAB", k = 2

**Output:** 4

**Explanation:** Replace the two 'A's with two 'B's or vice versa.

## Example 2:

**Input:** s = "AABABBA", k = 1

**Output:** 4

**Explanation:** Replace the one 'A' in the middle with 'B' and form "AABBBBA". The substring "BBBB" has the longest repeating letters, which is 4. There may exists other ways to achieve this answer too.

## Constraints:

- `1 <= s.length <= 105`
- `s` consists of only uppercase English letters.
- `0 <= k <= s.length`

## Solutions

### Python

```python
from collections import defaultdict


class Solution:
    def check_window(self, window, k):
        mx = max(window.values())
        return (sum(window.values()) - mx) <= k

    def characterReplacement(self, s: str, k: int) -> int:
        start, res = 0, 0
        window = defaultdict(int)
        for end, entering in enumerate(s):
            window[entering] += 1
            while not self.check_window(window, k):
                leaving = s[start]
                start += 1
                window[leaving] -= 1
                if window[leaving] == 0:
                    del window[leaving]
            res = max(res, end - start + 1)
        return res
```

### PHP

```php
class Solution {
    private function check_window(array $window, int $k): bool {
        $mx = max($window);
        return array_sum($window) - $mx <= $k;
    }

    public function characterReplacement(string $s, int $k): int {
        $start = 0;
        $res = 0;
        $window = [];
        $n = strlen($s);
        for ($end = 0; $end < $n; $end++) {
            $entering = $s[$end];
            $window[$entering] = ($window[$entering] ?? 0) + 1;
            while (!$this->check_window($window, $k)) {
                $leaving = $s[$start];
                $start++;
                $window[$leaving]--;
                if ($window[$leaving] === 0) {
                    unset($window[$leaving]);
                }
            }
            $res = max($res, $end - $start + 1);
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function characterReplacement(s: string, k: number): number {
    function check_window(window: Map<string, number>, k: number): boolean {
        let mx = 0;
        let total = 0;
        for (const count of window.values()) {
            mx = Math.max(mx, count);
            total += count;
        }
        return total - mx <= k;
    }

    let start = 0;
    let res = 0;
    const window = new Map<string, number>();
    for (let end = 0; end < s.length; end++) {
        const entering = s.charAt(end);
        window.set(entering, (window.get(entering) ?? 0) + 1);
        while (!check_window(window, k)) {
            const leaving = s.charAt(start);
            start++;
            const count = window.get(leaving)! - 1;
            if (count === 0) {
                window.delete(leaving);
            } else {
                window.set(leaving, count);
            }
        }
        res = Math.max(res, end - start + 1);
    }
    return res;
}
```
