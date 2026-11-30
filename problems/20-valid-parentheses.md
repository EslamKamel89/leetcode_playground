# 20. Valid Parentheses

Solved  
Easy  
Topics  
conpanies icon  
Companies  
Hint

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:

- Open brackets must be closed by the same type of brackets.
- Open brackets must be closed in the correct order.
- Every close bracket has a corresponding open bracket of the same type.

## Example 1:

**Input:** s = "()"

**Output:** true

## Example 2:

**Input:** s = "()[]{}"

**Output:** true

## Example 3:

**Input:** s = "(]"

**Output:** false

## Example 4:

**Input:** s = "([])"

**Diagram**

```text
( [ ] )
  +-+    inner pair: [ ]
+-----+  outer pair: ( )
```

**Output:** true

## Example 5:

**Input:** s = "([)]"

**Diagram**

```text
( [ ) ]
  ^ ^
  [ is still open when ) is encountered
```

**Output:** false

## Constraints:

- `1 <= s.length <= 104`
- `s` consists of parentheses only `'()[]{}'`.

## Solutions

### Python

```python
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        for char in s:
            if stack and stack[-1] == "[" and char == "]":
                stack.pop()
            elif stack and stack[-1] == "{" and char == "}":
                stack.pop()
            elif stack and stack[-1] == "(" and char == ")":
                stack.pop()
            else:
                if char in ["]", "}", ")"]:
                    return False
                stack.append(char)
        return not stack
```

### PHP

```php
class Solution {
    public function isValid(string $s): bool {
        $stack = [];
        $n = strlen($s);
        for ($i = 0; $i < $n; $i++) {
            $char = $s[$i];
            $top = $stack[count($stack) - 1] ?? null;
            if (
                ($top === '[' && $char === ']') ||
                ($top === '{' && $char === '}') ||
                ($top === '(' && $char === ')')
            ) {
                array_pop($stack);
            } else {
                if (in_array($char, [']', '}', ')'], true)) {
                    return false;
                }
                $stack[] = $char;
            }
        }
        return $stack === [];
    }
}
```

### TypeScript

```typescript
function isValid(s: string): boolean {
    const stack: string[] = [];
    for (const char of s) {
        const top = stack[stack.length - 1];
        if (
            (top === "[" && char === "]") ||
            (top === "{" && char === "}") ||
            (top === "(" && char === ")")
        ) {
            stack.pop();
        } else {
            if (["]", "}", ")"].includes(char)) {
                return false;
            }
            stack.push(char);
        }
    }
    return stack.length === 0;
}
```
