# [340. Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/)

**svg**

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string `s` and an integer `k`, return *the length of the longest substring of* `s` *that contains at most* `k` ***distinct** characters*.

## Example 1:

**Input:** s = "eceba", k = 2

**Output:** 3

**Explanation:** The substring is "ece" with length 3.

## Example 2:

**Input:** s = "aa", k = 1

**Output:** 2

**Explanation:** The substring is "aa" with length 2.

## Constraints:

- `1 <= s.length <= 5 * 104`
- `0 <= k <= 50`

## Solutions

### Python

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(
        self,
        s: str,
        k: int,
    ) -> int:
        start, res, window = 0, 0, defaultdict(int)
        for end, entering in enumerate(s):
            window[entering] += 1
            while len(window) > k:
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
    public function lengthOfLongestSubstringKDistinct(string $s, int $k): int {
        $chars = preg_split('//u', $s, -1, PREG_SPLIT_NO_EMPTY);
        $start = 0;
        $res = 0;
        $window = [];
        foreach ($chars as $end => $entering) {
            $window[$entering] = ($window[$entering] ?? 0) + 1;
            while (count($window) > $k) {
                $leaving = $chars[$start];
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
function lengthOfLongestSubstringKDistinct(s: string, k: number): number {
    const chars = Array.from(s);
    let start = 0;
    let res = 0;
    const window = new Map<string, number>();
    for (const [end, entering] of chars.entries()) {
        window.set(entering, (window.get(entering) ?? 0) + 1);
        while (window.size > k) {
            const leaving = chars[start];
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
