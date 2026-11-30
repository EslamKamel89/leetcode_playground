# [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given two strings `s` and `p`, return an array of all the start indices of `p`'s anagrams in `s`. You may return the answer in **any order**.

## Example 1:

**Input:** s = "cbaebabacd", p = "abc"

**Output:** [0,6]

**Explanation:** The substring with start index = 0 is "cba", which is an anagram of "abc". The substring with start index = 6 is "bac", which is an anagram of "abc".

## Example 2:

**Input:** s = "abab", p = "ab"

**Output:** [0,1,2]

**Explanation:** The substring with start index = 0 is "ab", which is an anagram of "ab". The substring with start index = 1 is "ba", which is an anagram of "ab". The substring with start index = 2 is "ab", which is an anagram of "ab".

## Constraints:

- `1 <= s.length, p.length <= 3 * 104`
- `s` and `p` consist of lowercase English letters.

## Solutions

### Python

```python
from collections import Counter
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        pattern = Counter(p)
        n = len(p)
        res = []
        for i in range(len(s)-n + 1):
            if pattern == Counter(s[i:i+n]) :
                res.append(i)
        return res
        
```

### PHP

```php
class Solution {
    public function findAnagrams(string $s, string $p): array {
        $pattern = count_chars($p, 1);
        $n = strlen($p);
        $res = [];
        $last = strlen($s) - $n;
        for ($i = 0; $i <= $last; $i++) {
            if ($pattern === count_chars(substr($s, $i, $n), 1)) {
                $res[] = $i;
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function findAnagrams(s: string, p: string): number[] {
    function countChars(value: string): Map<string, number> {
        const counts = new Map<string, number>();
        for (const char of value) {
            counts.set(char, (counts.get(char) ?? 0) + 1);
        }
        return counts;
    }

    const pattern = countChars(p);
    const n = p.length;
    const res: number[] = [];
    for (let i = 0; i <= s.length - n; i++) {
        const window = countChars(s.slice(i, i + n));
        if (window.size !== pattern.size) {
            continue;
        }
        let matches = true;
        for (const [char, count] of pattern) {
            if (window.get(char) !== count) {
                matches = false;
                break;
            }
        }
        if (matches) {
            res.push(i);
        }
    }
    return res;
}
```
