# 682. Baseball Game

Solved  
Easy  
Topics  
conpanies icon  
Companies

You are keeping the scores for a baseball game with strange rules. At the beginning of the game, you start with an empty record.

You are given a list of strings `operations`, where `operations[i]` is the ith operation you must apply to the record and is one of the following:

- An integer `x`.  
  Record a new score of `x`.
- `'+'`.  
  Record a new score that is the sum of the previous two scores.
- `'D'`.  
  Record a new score that is the double of the previous score.
- `'C'`.  
  Invalidate the previous score, removing it from the record.

Return the sum of all the scores on the record after applying all the operations.

The test cases are generated such that the answer and all intermediate calculations fit in a 32-bit integer and that all operations are valid.

## Example 1:

**Input:** ops = ["5","2","C","D","+"]

**Score record trace**

```text
Operation  Record after operation
5          [5]
2          [5,2]
C          [5]
D          [5,10]
+          [5,10,15]
```

**Output:** 30

**Explanation:**

- "5" - Add 5 to the record, record is now [5].
- "2" - Add 2 to the record, record is now [5, 2].
- "C" - Invalidate and remove the previous score, record is now [5].
- "D" - Add 2 * 5 = 10 to the record, record is now [5, 10].
- "+" - Add 5 + 10 = 15 to the record, record is now [5, 10, 15].

The total sum is 5 + 10 + 15 = 30.

## Example 2:

**Input:** ops = ["5","-2","4","C","D","9","+","+"]

**Score record trace**

```text
Operation  Record after operation
5          [5]
-2         [5,-2]
4          [5,-2,4]
C          [5,-2]
D          [5,-2,-4]
9          [5,-2,-4,9]
+          [5,-2,-4,9,5]
+          [5,-2,-4,9,5,14]
```

**Output:** 27

**Explanation:**

- "5" - Add 5 to the record, record is now [5].
- "-2" - Add -2 to the record, record is now [5, -2].
- "4" - Add 4 to the record, record is now [5, -2, 4].
- "C" - Invalidate and remove the previous score, record is now [5, -2].
- "D" - Add 2 * -2 = -4 to the record, record is now [5, -2, -4].
- "9" - Add 9 to the record, record is now [5, -2, -4, 9].
- "+" - Add -4 + 9 = 5 to the record, record is now [5, -2, -4, 9, 5].
- "+" - Add 9 + 5 = 14 to the record, record is now [5, -2, -4, 9, 5, 14].

The total sum is 5 + -2 + -4 + 9 + 5 + 14 = 27.

## Example 3:

**Input:** ops = ["1","C"]

**Score record trace**

```text
Operation  Record after operation
1          [1]
C          []
```

**Output:** 0

**Explanation:**

- "1" - Add 1 to the record, record is now [1].
- "C" - Invalidate and remove the previous score, record is now [].

Since the record is empty, the total sum is 0.

## Constraints:

- `1 <= operations.length <= 1000`
- `operations[i]` is "C", "D", "+", or a string representing an integer in the range `[-3 * 104, 3 * 104]`.
- For operation "+", there will always be at least two previous scores on the record.
- For operations "C" and "D", there will always be at least one previous score on the record.

## Solutions

### Python

```python
class Solution:
    def calPoints(self, operations: List[str]) -> int:
        stack = []
        for token in operations:
            if token == "+":
                stack.append(stack[-1] + stack[-2])
            elif token == "D":
                stack.append(stack[-1] * 2)
            elif token == "C":
                stack.pop()
            else:
                stack.append(int(token))
        return sum(stack)
```

### PHP

```php
class Solution {
    public function calPoints(array $operations): int {
        $stack = [];
        foreach ($operations as $token) {
            $n = count($stack);
            if ($token === '+') {
                $stack[] = $stack[$n - 1] + $stack[$n - 2];
            } elseif ($token === 'D') {
                $stack[] = $stack[$n - 1] * 2;
            } elseif ($token === 'C') {
                array_pop($stack);
            } else {
                $stack[] = (int) $token;
            }
        }
        return array_sum($stack);
    }
}
```

### TypeScript

```typescript
function calPoints(operations: string[]): number {
    const stack: number[] = [];
    for (const token of operations) {
        const n = stack.length;
        if (token === "+") {
            stack.push(stack[n - 1] + stack[n - 2]);
        } else if (token === "D") {
            stack.push(stack[n - 1] * 2);
        } else if (token === "C") {
            stack.pop();
        } else {
            stack.push(Number(token));
        }
    }
    return stack.reduce((sum, score) => sum + score, 0);
}
```
