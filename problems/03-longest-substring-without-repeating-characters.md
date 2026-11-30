# [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given a string `s`, find the length of the **longest** **substring** without duplicate characters.

## Example 1:

**Input:** s = "abcabcbb"

**Output:** 3

**Explanation:** The answer is "abc", with the length of 3. Note that "bca" and "cab" are also correct answers.

## Example 2:

**Input:** s = "bbbbb"

**Output:** 1

**Explanation:** The answer is "b", with the length of 1.

## Example 3:

**Input:** s = "pwwkew"

**Output:** 3

**Explanation:** The answer is "wke", with the length of 3. Notice that the answer must be a substring, "pwke" is a subsequence and not a substring.

## Constraints:

- `0 <= s.length <= 105`
- `s` consists of English letters, digits, symbols and spaces.

## Solutions

### Python

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        window = set()
        start , mx = 0 , 0
        for end in range(len(s)) :
            entering = s[end]
            while entering in window:
                window.remove(s[start])
                start += 1
            window.add(entering)
            mx = max(mx , end - start + 1)
        return mx

        
```

### PHP

```php
class Solution {
    public function lengthOfLongestSubstring(string $s): int {
        $window = [];
        $start = 0;
        $mx = 0;
        $n = strlen($s);
        for ($end = 0; $end < $n; $end++) {
            $entering = $s[$end];
            while (isset($window[$entering])) {
                unset($window[$s[$start]]);
                $start++;
            }
            $window[$entering] = true;
            $mx = max($mx, $end - $start + 1);
        }
        return $mx;
    }
}
```

### TypeScript

```typescript
function lengthOfLongestSubstring(s: string): number {
    const window = new Set<string>();
    let start = 0;
    let mx = 0;
    for (let end = 0; end < s.length; end++) {
        const entering = s.charAt(end);
        while (window.has(entering)) {
            window.delete(s.charAt(start));
            start++;
        }
        window.add(entering);
        mx = Math.max(mx, end - start + 1);
    }
    return mx;
}
```
