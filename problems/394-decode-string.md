# [394. Decode String](https://leetcode.com/problems/decode-string/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an encoded string, return its decoded string.

The encoding rule is: `k[encoded_string]`, where the `encoded_string` inside the square brackets is being repeated exactly `k` times. Note that `k` is guaranteed to be a positive integer.

You may assume that the input string is always valid; there are no extra white spaces, square brackets are well-formed, etc. Furthermore, you may assume that the original data does not contain any digits and that digits are only for those repeat numbers, `k`. For example, there will not be input like `3a` or `2[4]`.

The test cases are generated so that the length of the output will never exceed `105`.

## Example 1:

**Input:** s = "3[a]2[bc]"

**Expansion trace**

```text
3[a]2[bc] -> aaa2[bc] -> aaabcbc
```

**Output:** "aaabcbc"

## Example 2:

**Input:** s = "3[a2[c]]"

**Expansion trace**

```text
3[a2[c]] -> 3[acc] -> accaccacc
```

**Output:** "accaccacc"

## Example 3:

**Input:** s = "2[abc]3[cd]ef"

**Expansion trace**

```text
2[abc]3[cd]ef -> abcabc3[cd]ef -> abcabccdcdcdef
```

**Output:** "abcabccdcdcdef"

## Constraints:

- `1 <= s.length <= 30`
- `s` consists of lowercase English letters, digits, and square brackets `'[]'`.
- `s` is guaranteed to be **a valid** input.
- All the integers in `s` are in the range `[1, 300]`.

## Solutions

### Python

```python
class Solution:
    def decodeString(self, s: str) -> str:
        stack = []
        for char in s:
            if char != "]":
                stack.append(char)
            else:
                temp = ""
                while stack and stack[-1] != "[":
                    temp = stack.pop() + temp
                stack.pop()
                mult = ""
                while stack and stack[-1].isnumeric():
                    mult = stack.pop() + mult
                stack.append(int(mult) * temp)
        return "".join(stack)
```

### PHP

```php
class Solution {
    public function decodeString(string $s): string {
        $stack = [];
        $n = strlen($s);
        for ($i = 0; $i < $n; $i++) {
            $char = $s[$i];
            if ($char !== ']') {
                $stack[] = $char;
            } else {
                $temp = '';
                while ($stack !== [] && $stack[count($stack) - 1] !== '[') {
                    $temp = array_pop($stack) . $temp;
                }
                array_pop($stack);
                $mult = '';
                while ($stack !== [] && ctype_digit($stack[count($stack) - 1])) {
                    $mult = array_pop($stack) . $mult;
                }
                $stack[] = str_repeat($temp, (int) $mult);
            }
        }
        return implode('', $stack);
    }
}
```

### TypeScript

```typescript
function decodeString(s: string): string {
    const stack: string[] = [];
    for (const char of s) {
        if (char !== "]") {
            stack.push(char);
        } else {
            let temp = "";
            while (stack.length > 0 && stack[stack.length - 1] !== "[") {
                temp = stack.pop()! + temp;
            }
            stack.pop();
            let mult = "";
            while (stack.length > 0 && /^[0-9]+$/.test(stack[stack.length - 1])) {
                mult = stack.pop()! + mult;
            }
            stack.push(temp.repeat(Number(mult)));
        }
    }
    return stack.join("");
}
```
