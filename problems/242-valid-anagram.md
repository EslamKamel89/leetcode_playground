# [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

## Example 1:

**Input:** s = "anagram", t = "nagaram"

**Output:** true

## Example 2:

**Input:** s = "rat", t = "car"

**Output:** false

## Constraints:

- `1 <= s.length, t.length <= 5 * 104`
- `s` and `t` consist of lowercase English letters.

**Follow up:** What if the inputs contain Unicode characters? How would you adapt your solution to such a case?

## Solutions

### Python

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        n = len(s)
        if n != len(t):
            return False
        s_hash = defaultdict(int)
        t_hash = defaultdict(int)
        for i in range(n) :
            s_hash[s[i]] += 1
            t_hash[t[i]] += 1
        return s_hash == t_hash
            
        
```

### PHP

```php
class Solution {
    public function isAnagram(string $s, string $t): bool {
        $n = strlen($s);
        if ($n !== strlen($t)) {
            return false;
        }

        $s_hash = [];
        $t_hash = [];
        for ($i = 0; $i < $n; $i++) {
            $s_hash[$s[$i]] = ($s_hash[$s[$i]] ?? 0) + 1;
            $t_hash[$t[$i]] = ($t_hash[$t[$i]] ?? 0) + 1;
        }

        return $s_hash == $t_hash;
    }
}
```

### TypeScript

```typescript
function isAnagram(s: string, t: string): boolean {
    const n = s.length;
    if (n !== t.length) {
        return false;
    }

    const s_hash = new Map<string, number>();
    const t_hash = new Map<string, number>();
    for (let i = 0; i < n; i++) {
        const sChar = s.charAt(i);
        const tChar = t.charAt(i);
        s_hash.set(sChar, (s_hash.get(sChar) ?? 0) + 1);
        t_hash.set(tChar, (t_hash.get(tChar) ?? 0) + 1);
    }

    for (const [char, count] of s_hash) {
        if (t_hash.get(char) !== count) {
            return false;
        }
    }
    return true;
}
```
