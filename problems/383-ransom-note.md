# [383. Ransom Note](https://leetcode.com/problems/ransom-note/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given two strings `ransomNote` and `magazine`, return `true` *if* `ransomNote` *can be constructed by using the letters from* `magazine` *and* `false` *otherwise*.

Each letter in `magazine` can only be used once in `ransomNote`.

## Example 1:

**Input:** ransomNote = "a", magazine = "b"

**Output:** false

## Example 2:

**Input:** ransomNote = "aa", magazine = "ab"

**Output:** false

## Example 3:

**Input:** ransomNote = "aa", magazine = "aab"

**Output:** true

## Constraints:

- `1 <= ransomNote.length, magazine.length <= 105`
- `ransomNote` and `magazine` consist of lowercase English letters.

## Solutions

### Python

```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        m = Counter(magazine)
        r = defaultdict(int)
        for char in ransomNote:
            r[char] += 1
            if char not in m or r[char] > m[char]:
                return False
        return True
```

### PHP

```php
class Solution {
    public function canConstruct(string $ransomNote, string $magazine): bool {
        $m = count_chars($magazine, 1);
        $r = [];
        $length = strlen($ransomNote);
        for ($i = 0; $i < $length; $i++) {
            $char = ord($ransomNote[$i]);
            $r[$char] = ($r[$char] ?? 0) + 1;
            if (!isset($m[$char]) || $r[$char] > $m[$char]) {
                return false;
            }
        }
        return true;
    }
}
```

### TypeScript

```typescript
function canConstruct(ransomNote: string, magazine: string): boolean {
    const m = new Map<string, number>();
    for (const char of magazine) {
        m.set(char, (m.get(char) ?? 0) + 1);
    }

    const r = new Map<string, number>();
    for (const char of ransomNote) {
        const count = (r.get(char) ?? 0) + 1;
        r.set(char, count);
        const available = m.get(char);
        if (available === undefined || count > available) {
            return false;
        }
    }
    return true;
}
```
