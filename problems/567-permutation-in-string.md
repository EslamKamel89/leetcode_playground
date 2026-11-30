# [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`, or `false` otherwise.

In other words, return `true` if one of `s1`'s permutations is the substring of `s2`.

## Example 1:

**Input:** s1 = "ab", s2 = "eidbaooo"

**Output:** true

**Explanation:** s2 contains one permutation of s1 ("ba").

## Example 2:

**Input:** s1 = "ab", s2 = "eidboaoo"

**Output:** false

## Constraints:

- `1 <= s1.length, s2.length <= 104`
- `s1` and `s2` consist of lowercase English letters.

## Solutions

### Python

```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        pattern = defaultdict(int)
        window = defaultdict(int)
        n1 = len(s1)
        n2 = len(s2)
        if n1 > n2 :
            return False 
        for c1, c2 in zip(s1, s2[:n1]):
            pattern[c1] += 1
            window[c2] += 1
        if pattern == window:
            return True
        for i in range(n1 , n2):
            entering = s2[i]
            leaving = s2[i-n1]
            window[entering] += 1
            window[leaving] -= 1
            if window[leaving] == 0 :
                del window[leaving]
            if window == pattern :
                return True 
        return False
```

### PHP

```php
class Solution {
    public function checkInclusion(string $s1, string $s2): bool {
        $pattern = [];
        $window = [];
        $n1 = strlen($s1);
        $n2 = strlen($s2);
        if ($n1 > $n2) {
            return false;
        }

        for ($i = 0; $i < $n1; $i++) {
            $c1 = $s1[$i];
            $c2 = $s2[$i];
            $pattern[$c1] = ($pattern[$c1] ?? 0) + 1;
            $window[$c2] = ($window[$c2] ?? 0) + 1;
        }
        if ($pattern == $window) {
            return true;
        }

        for ($i = $n1; $i < $n2; $i++) {
            $entering = $s2[$i];
            $leaving = $s2[$i - $n1];
            $window[$entering] = ($window[$entering] ?? 0) + 1;
            $window[$leaving]--;
            if ($window[$leaving] === 0) {
                unset($window[$leaving]);
            }
            if ($window == $pattern) {
                return true;
            }
        }
        return false;
    }
}
```

### TypeScript

```typescript
function checkInclusion(s1: string, s2: string): boolean {
    const pattern = new Map<string, number>();
    const window = new Map<string, number>();
    const n1 = s1.length;
    const n2 = s2.length;
    if (n1 > n2) {
        return false;
    }

    function matches(): boolean {
        if (pattern.size !== window.size) {
            return false;
        }
        for (const [char, count] of pattern) {
            if (window.get(char) !== count) {
                return false;
            }
        }
        return true;
    }

    for (let i = 0; i < n1; i++) {
        const c1 = s1.charAt(i);
        const c2 = s2.charAt(i);
        pattern.set(c1, (pattern.get(c1) ?? 0) + 1);
        window.set(c2, (window.get(c2) ?? 0) + 1);
    }
    if (matches()) {
        return true;
    }

    for (let i = n1; i < n2; i++) {
        const entering = s2.charAt(i);
        const leaving = s2.charAt(i - n1);
        window.set(entering, (window.get(entering) ?? 0) + 1);
        const count = window.get(leaving)! - 1;
        if (count === 0) {
            window.delete(leaving);
        } else {
            window.set(leaving, count);
        }
        if (matches()) {
            return true;
        }
    }
    return false;
}
```
