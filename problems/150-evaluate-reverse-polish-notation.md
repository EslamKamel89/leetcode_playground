# [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given an array of strings `tokens` that represents an arithmetic expression in a [Reverse Polish Notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation).

Evaluate the expression. Return *an integer that represents the value of the expression*.

**Note** that:

- The valid operators are `'+'`, `'-'`, `'*'`, and `'/'`.
- Each operand may be an integer or another expression.
- The division between two integers always **truncates toward zero**.
- There will not be any division by zero.
- The input represents a valid arithmetic expression in a reverse polish notation.
- The answer and all the intermediate calculations can be represented in a **32-bit** integer.

## Example 1:

**Input:** tokens = ["2","1","+","3","*"]

**Stack trace** (top on the right)

```text
Token  Stack
2      [2]
1      [2,1]
+      [3]
3      [3,3]
*      [9]
```

**Output:** 9

**Explanation:** ((2 + 1) \* 3) = 9

## Example 2:

**Input:** tokens = ["4","13","5","/","+"]

**Stack trace** (top on the right)

```text
Token  Stack
4      [4]
13     [4,13]
5      [4,13,5]
/      [4,2]
+      [6]
```

**Output:** 6

**Explanation:** (4 + (13 / 5)) = 6

## Example 3:

**Input:** tokens = ["10","6","9","3","+","-11","*","/","*","17","+","5","+"]

**Stack trace** (top on the right)

```text
Token  Stack
10     [10]
6      [10,6]
9      [10,6,9]
3      [10,6,9,3]
+      [10,6,12]
-11    [10,6,12,-11]
*      [10,6,-132]
/      [10,0]
*      [0]
17     [0,17]
+      [17]
5      [17,5]
+      [22]
```

**Output:** 22

**Explanation:** ((10 \* (6 / ((9 + 3) \* -11))) + 17) + 5 = ((10 \* (6 / (12 \* -11))) + 17) + 5 = ((10 \* (6 / -132)) + 17) + 5 = ((10 \* 0) + 17) + 5 = (0 + 17) + 5 = 17 + 5 = 22

## Constraints:

- `1 <= tokens.length <= 104`
- `tokens[i]` is either an operator: `"+"`, `"-"`, `"*"`, or `"/"`, or an integer in the range `[-200, 200]`.

## Solutions

### Python

```python
class Solution:
    def evalRPN(self, tokens: List[str]) -> int:
        stack = []
        for token in tokens:
            if token == "+":
                stack.append(stack.pop() + stack.pop())
            elif token == "*":
                stack.append(stack.pop() * stack.pop())
            elif token == "-":
                num2 = stack.pop()
                num1 = stack.pop()
                stack.append(num1 - num2)
            elif token == "/":
                num2 = stack.pop()
                num1 = stack.pop()
                stack.append(int(num1 / num2))
            else:
                stack.append(int(token))
        return stack[0]
```

### PHP

```php
class Solution {
    public function evalRPN(array $tokens): int {
        $stack = [];
        foreach ($tokens as $token) {
            if ($token === '+') {
                $stack[] = array_pop($stack) + array_pop($stack);
            } elseif ($token === '*') {
                $stack[] = array_pop($stack) * array_pop($stack);
            } elseif ($token === '-') {
                $num2 = array_pop($stack);
                $num1 = array_pop($stack);
                $stack[] = $num1 - $num2;
            } elseif ($token === '/') {
                $num2 = array_pop($stack);
                $num1 = array_pop($stack);
                $stack[] = intdiv($num1, $num2);
            } else {
                $stack[] = (int) $token;
            }
        }
        return $stack[0];
    }
}
```

### TypeScript

```typescript
function evalRPN(tokens: string[]): number {
    const stack: number[] = [];
    for (const token of tokens) {
        if (token === "+") {
            stack.push(stack.pop()! + stack.pop()!);
        } else if (token === "*") {
            stack.push(stack.pop()! * stack.pop()!);
        } else if (token === "-") {
            const num2 = stack.pop()!;
            const num1 = stack.pop()!;
            stack.push(num1 - num2);
        } else if (token === "/") {
            const num2 = stack.pop()!;
            const num1 = stack.pop()!;
            stack.push(Math.trunc(num1 / num2));
        } else {
            stack.push(Number(token));
        }
    }
    return stack[0];
}
```
