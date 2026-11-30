# [345. Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string `s`, reverse only all the vowels in the string and return it.

The vowels are `'a'`, `'e'`, `'i'`, `'o'`, and `'u'`, and they can appear in both lower and upper cases, more than once.

## Example 1:

**Input:** s = "IceCreAm"

**Output:** "AceCreIm"

**Explanation:**

The vowels in `s` are `['I', 'e', 'e', 'A']`. On reversing the vowels, s becomes `"AceCreIm"`.

## Example 2:

**Input:** s = "leetcode"

**Output:** "leotcede"

## Constraints:

- `1 <= s.length <= 3 * 105`
- `s` consist of **printable ASCII** characters.

## Solutions

### Python

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
        VOEWLS = ["a", "e", "i", "o", "u"]
        s = list(s)
        left, right = 0, len(s) - 1
        while left <= right:
            if s[right].lower() in VOEWLS and s[left].lower() in VOEWLS:
                s[left], s[right] = s[right], s[left]
                left += 1
                right -= 1
                continue
            if s[left].lower() not in VOEWLS:
                left += 1
            if s[right].lower() not in VOEWLS:
                right -= 1
        return "".join(s)
```

### PHP

```php
class Solution {
    public function reverseVowels(string $s): string {
        $vowels = ['a', 'e', 'i', 'o', 'u'];
        $chars = str_split($s);
        $left = 0;
        $right = count($chars) - 1;
        while ($left <= $right) {
            $rightIsVowel = in_array(strtolower($chars[$right]), $vowels, true);
            $leftIsVowel = in_array(strtolower($chars[$left]), $vowels, true);
            if ($rightIsVowel && $leftIsVowel) {
                [$chars[$left], $chars[$right]] = [$chars[$right], $chars[$left]];
                $left++;
                $right--;
                continue;
            }
            if (!$leftIsVowel) {
                $left++;
            }
            if (!$rightIsVowel) {
                $right--;
            }
        }
        return implode('', $chars);
    }
}
```

### TypeScript

```typescript
function reverseVowels(s: string): string {
    const vowels = ["a", "e", "i", "o", "u"];
    const chars = s.split("");
    let left = 0;
    let right = chars.length - 1;
    while (left <= right) {
        const rightIsVowel = vowels.includes(chars[right].toLowerCase());
        const leftIsVowel = vowels.includes(chars[left].toLowerCase());
        if (rightIsVowel && leftIsVowel) {
            [chars[left], chars[right]] = [chars[right], chars[left]];
            left++;
            right--;
            continue;
        }
        if (!leftIsVowel) {
            left++;
        }
        if (!rightIsVowel) {
            right--;
        }
    }
    return chars.join("");
}
```
