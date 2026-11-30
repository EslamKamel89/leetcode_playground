# [946. Validate Stack Sequences](https://leetcode.com/problems/validate-stack-sequences/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given two integer arrays `pushed` and `popped` each with distinct values, return `true` *if this could have been the result of a sequence of push and pop operations on an initially empty stack, or* `false` *otherwise.*

## Example 1:

**Input:** pushed = [1,2,3,4,5], popped = [4,5,3,2,1]

**Stack trace** (top on the right)

```text
Operation   Stack
push(1)     [1]
push(2)     [1,2]
push(3)     [1,2,3]
push(4)     [1,2,3,4]
pop() -> 4  [1,2,3]
push(5)     [1,2,3,5]
pop() -> 5  [1,2,3]
pop() -> 3  [1,2]
pop() -> 2  [1]
pop() -> 1  []
```

**Output:** true

**Explanation:** We might do the following sequence: push(1), push(2), push(3), push(4), pop() -> 4, push(5), pop() -> 5, pop() -> 3, pop() -> 2, pop() -> 1

## Example 2:

**Input:** pushed = [1,2,3,4,5], popped = [4,3,5,1,2]

**Stack trace** (top on the right)

```text
Operation   Stack
push(1)     [1]
push(2)     [1,2]
push(3)     [1,2,3]
push(4)     [1,2,3,4]
pop() -> 4  [1,2,3]
pop() -> 3  [1,2]
push(5)     [1,2,5]
pop() -> 5  [1,2]
Blocked     [1,2]  Next required pop is 1, but 2 is on top.
```

**Output:** false

**Explanation:** 1 cannot be popped before 2.

## Constraints:

- `1 <= pushed.length <= 1000`
- `0 <= pushed[i] <= 1000`
- All the elements of `pushed` are **unique**.
- `popped.length == pushed.length`
- `popped` is a permutation of `pushed`.

## Solutions

### Python

```python


class Solution:
    def validateStackSequences(
        self,
        pushed: list[int],
        popped: list[int],
    ) -> bool:
        stack = []
        pop_index = 0
        for num in pushed:
            stack.append(num)
            while stack and pop_index < len(popped) and popped[pop_index] == stack[-1]:
                stack.pop()
                pop_index += 1
        return not stack
```

### PHP

```php
class Solution {
    public function validateStackSequences(array $pushed, array $popped): bool {
        $stack = [];
        $pop_index = 0;
        $n = count($popped);
        foreach ($pushed as $num) {
            $stack[] = $num;
            while ($stack !== [] && $pop_index < $n && $popped[$pop_index] === $stack[count($stack) - 1]) {
                array_pop($stack);
                $pop_index++;
            }
        }
        return $stack === [];
    }
}
```

### TypeScript

```typescript
function validateStackSequences(pushed: number[], popped: number[]): boolean {
    const stack: number[] = [];
    let pop_index = 0;
    for (const num of pushed) {
        stack.push(num);
        while (stack.length > 0 && pop_index < popped.length && popped[pop_index] === stack[stack.length - 1]) {
            stack.pop();
            pop_index++;
        }
    }
    return stack.length === 0;
}
```
