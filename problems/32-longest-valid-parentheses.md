# [32. Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/)

Solvedsvg

Hard

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string containing just the characters `'('` and `')'`, return *the length of the longest valid (well-formed) parentheses substring*.

## Example 1:

**Input:** s = "(()"

**Diagram** (brackets mark the longest valid substring)

```text
( [()]
```

**Output:** 2

**Explanation:** The longest valid parentheses substring is "()".

## Example 2:

**Input:** s = ")()())"

**Diagram** (brackets mark the longest valid substring)

```text
) [()()] )
```

**Output:** 4

**Explanation:** The longest valid parentheses substring is "()()".

## Example 3:

**Input:** s = ""

**Output:** 0

## Constraints:

- `0 <= s.length <= 3 * 104`
- `s[i]` is `'('`, or `')'`.

## Solutions

### Python

```python
class Solution:
    def longestValidParentheses(self, s: str) -> int:
        stack = [-1]
        maxx = 0 
        for i,char in enumerate(s):
            if char == '(':
                stack.append(i) 
            else :
                stack.pop() 
                if not stack :
                    stack.append(i)
                else :
                    maxx = max(maxx , i - stack[-1])
        return maxx
```

### PHP

```php
class Solution {
    public function longestValidParentheses(string $s): int {
        $stack = [-1];
        $maxx = 0;
        $n = strlen($s);
        for ($i = 0; $i < $n; $i++) {
            $char = $s[$i];
            if ($char === '(') {
                $stack[] = $i;
            } else {
                array_pop($stack);
                if ($stack === []) {
                    $stack[] = $i;
                } else {
                    $maxx = max($maxx, $i - $stack[count($stack) - 1]);
                }
            }
        }
        return $maxx;
    }
}
```

### TypeScript

```typescript
function longestValidParentheses(s: string): number {
    const stack = [-1];
    let maxx = 0;
    for (let i = 0; i < s.length; i++) {
        const char = s.charAt(i);
        if (char === "(") {
            stack.push(i);
        } else {
            stack.pop();
            if (stack.length === 0) {
                stack.push(i);
            } else {
                maxx = Math.max(maxx, i - stack[stack.length - 1]);
            }
        }
    }
    return maxx;
}
```
