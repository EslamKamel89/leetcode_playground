# [680. Valid Palindrome II](https://leetcode.com/problems/valid-palindrome-ii/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string `s`, return `true` *if the* `s` *can be palindrome after deleting **at most one** character from it*.

## Example 1:

**Input:** s = "aba"

**Output:** true

## Example 2:

**Input:** s = "abca"

**Output:** true

**Explanation:** You could delete the character 'c'.

## Example 3:

**Input:** s = "abc"

**Output:** false

## Constraints:

- `1 <= s.length <= 105`
- `s` consists of lowercase English letters.

## Solutions

### Python

```python
class Solution:
    def is_palindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left <= right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    def validPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left <= right:
            if s[left] != s[right]:
                return self.is_palindrome(
                    s[left:right],
                ) or self.is_palindrome(
                    s[left + 1 : right + 1],
                )
            left += 1
            right -= 1
        return True
```

### PHP

```php
class Solution {
    private function is_palindrome(string $s): bool {
        $left = 0;
        $right = strlen($s) - 1;
        while ($left <= $right) {
            if ($s[$left] !== $s[$right]) {
                return false;
            }
            $left++;
            $right--;
        }
        return true;
    }

    public function validPalindrome(string $s): bool {
        $left = 0;
        $right = strlen($s) - 1;
        while ($left <= $right) {
            if ($s[$left] !== $s[$right]) {
                return $this->is_palindrome(substr($s, $left, $right - $left))
                    || $this->is_palindrome(substr($s, $left + 1, $right - $left));
            }
            $left++;
            $right--;
        }
        return true;
    }
}
```

### TypeScript

```typescript
function validPalindrome(s: string): boolean {
    function is_palindrome(s: string): boolean {
        let left = 0;
        let right = s.length - 1;
        while (left <= right) {
            if (s[left] !== s[right]) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    let left = 0;
    let right = s.length - 1;
    while (left <= right) {
        if (s[left] !== s[right]) {
            return is_palindrome(s.slice(left, right))
                || is_palindrome(s.slice(left + 1, right + 1));
        }
        left++;
        right--;
    }
    return true;
}
```
