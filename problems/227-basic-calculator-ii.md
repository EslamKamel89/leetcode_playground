# [227. Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a string `s` which represents an expression, *evaluate this expression and return its value*.

The integer division should truncate toward zero.

You may assume that the given expression is always valid. All intermediate results will be in the range of `[-231, 231 - 1]`.

**Note:** You are not allowed to use any built-in function which evaluates strings as mathematical expressions, such as `eval()`.

## Example 1:

**Input:** s = "3+2\*2"

**Stack trace** (top on the right)

```text
Term  Stack
+3    [3]
+2    [3,2]
*2    [3,4]
```

**Output:** 7

## Example 2:

**Input:** s = " 3/2 "

**Stack trace** (top on the right)

```text
Term  Stack
+3    [3]
/2    [1]
```

**Output:** 1

## Example 3:

**Input:** s = " 3+5 / 2 "

**Stack trace** (top on the right)

```text
Term  Stack
+3    [3]
+5    [3,5]
/2    [3,2]
```

**Output:** 5

## Constraints:

- `1 <= s.length <= 3 * 105`
- `s` consists of integers and operators `('+', '-', '*', '/')` separated by some number of spaces.
- `s` represents a valid expression.
- All the integers in the expression are non-negative integers in the range `[0, 231 - 1]`.
- The answer is **guaranteed** to fit in a **32-bit integer**.

## Solutions

### Python

```python
class Solution:
    def calculate(self, s: str) -> int:
        s = s.replace(" ", "")
        stack = []
        operation = "+"
        i = 0
        while i < len(s):
            if s[i].isnumeric():
                num = int(s[i])
                while i < len(s) - 1 and s[i].isnumeric() and s[i + 1].isnumeric():
                    num = (num * 10) + int(s[i + 1])
                    i += 1
                if operation == "+":
                    stack.append(num)
                elif operation == "-":
                    stack.append(-1 * num)
                elif operation == "*":
                    stack.append(stack.pop() * num)
                elif operation == "/":
                    stack.append(int(stack.pop() / num))
            else:
                operation = s[i]
            i += 1
        return sum(stack)
```

### PHP

```php
class Solution {
    public function calculate(string $s): int {
        $s = str_replace(' ', '', $s);
        $stack = [];
        $operation = '+';
        $i = 0;
        $n = strlen($s);
        while ($i < $n) {
            if (ctype_digit($s[$i])) {
                $num = (int) $s[$i];
                while ($i + 1 < $n && ctype_digit($s[$i + 1])) {
                    $num = $num * 10 + (int) $s[$i + 1];
                    $i++;
                }
                if ($operation === '+') {
                    $stack[] = $num;
                } elseif ($operation === '-') {
                    $stack[] = -$num;
                } elseif ($operation === '*') {
                    $stack[] = array_pop($stack) * $num;
                } elseif ($operation === '/') {
                    $stack[] = intdiv(array_pop($stack), $num);
                }
            } else {
                $operation = $s[$i];
            }
            $i++;
        }
        return array_sum($stack);
    }
}
```

### TypeScript

```typescript
function calculate(s: string): number {
    s = s.replace(/ /g, "");
    const stack: number[] = [];
    const digit = /^[0-9]$/;
    let operation = "+";
    let i = 0;
    while (i < s.length) {
        if (digit.test(s.charAt(i))) {
            let num = Number(s.charAt(i));
            while (i + 1 < s.length && digit.test(s.charAt(i + 1))) {
                num = num * 10 + Number(s.charAt(i + 1));
                i++;
            }
            if (operation === "+") {
                stack.push(num);
            } else if (operation === "-") {
                stack.push(-num);
            } else if (operation === "*") {
                stack.push(stack.pop()! * num);
            } else if (operation === "/") {
                stack.push(Math.trunc(stack.pop()! / num));
            }
        } else {
            operation = s.charAt(i);
        }
        i++;
    }
    return stack.reduce((sum, num) => sum + num, 0);
}
```
