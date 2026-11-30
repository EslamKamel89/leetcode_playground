# [735. Asteroid Collision](https://leetcode.com/problems/asteroid-collision/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

We are given an array `asteroids` of integers representing asteroids in a row. The indices of the asteroid in the array represent their relative position in space.

For each asteroid, the absolute value represents its size, and the sign represents its direction (positive meaning right, negative meaning left). Each asteroid moves at the same speed.

Find out the state of the asteroids after all collisions. If two asteroids meet, the smaller one will explode. If both are the same size, both will explode. Two asteroids moving in the same direction will never meet.

## Example 1:

**Input:** asteroids = [5,10,-5]

**Diagram** (arrows show movement)

```text
5>  10>  <5
5>  10>      after 10 and -5 collide
```

**Output:** [5,10]

**Explanation:** The 10 and -5 collide resulting in 10. The 5 and 10 never collide.

## Example 2:

**Input:** asteroids = [8,-8]

**Diagram** (arrows show movement)

```text
8>  <8
empty   after both explode
```

**Output:** []

**Explanation:** The 8 and -8 collide exploding each other.

## Example 3:

**Input:** asteroids = [10,2,-5]

**Diagram** (arrows show movement)

```text
10>  2>  <5
10>      <5   after 2 and -5 collide
10>           after 10 and -5 collide
```

**Output:** [10]

**Explanation:** The 2 and -5 collide resulting in -5. The 10 and -5 collide resulting in 10.

## Example 4:

**Input:** asteroids = [3,5,-6,2,-1,4]

**Diagram** (arrows show movement)

```text
3>  5>  <6  2>  <1  4>
3>      <6  2>      4>   after 5 and -1 explode
        <6  2>      4>   after 3 explodes
```

**Output:** [-6,2,4]

**Explanation:** The asteroid -6 makes the asteroid 3 and 5 explode, and then continues going left. On the other side, the asteroid 2 destroys -1. Since 2 and 4 are both moving right, they never collide.

## Constraints:

- `2 <= asteroids.length <= 104`
- `-1000 <= asteroids[i] <= 1000`
- `asteroids[i] != 0`

## Solutions

### Python

```python
class Solution:
    def asteroidCollision(
        self,
        asteroids: List[int],
    ) -> List[int]:
        stack = []
        for ast in asteroids:
            while stack and stack[-1] > 0 and ast < 0:
                diff = stack[-1] + ast
                if diff == 0:
                    stack.pop()
                    ast = 0
                elif diff > 0:
                    ast = 0
                else:
                    stack.pop()
            if ast != 0:
                stack.append(ast)
        return stack
```

### PHP

```php
class Solution {
    public function asteroidCollision(array $asteroids): array {
        $stack = [];
        foreach ($asteroids as $ast) {
            while ($stack !== [] && $stack[count($stack) - 1] > 0 && $ast < 0) {
                $diff = $stack[count($stack) - 1] + $ast;
                if ($diff === 0) {
                    array_pop($stack);
                    $ast = 0;
                } elseif ($diff > 0) {
                    $ast = 0;
                } else {
                    array_pop($stack);
                }
            }
            if ($ast !== 0) {
                $stack[] = $ast;
            }
        }
        return $stack;
    }
}
```

### TypeScript

```typescript
function asteroidCollision(asteroids: number[]): number[] {
    const stack: number[] = [];
    for (let ast of asteroids) {
        while (stack.length > 0 && stack[stack.length - 1] > 0 && ast < 0) {
            const diff = stack[stack.length - 1] + ast;
            if (diff === 0) {
                stack.pop();
                ast = 0;
            } else if (diff > 0) {
                ast = 0;
            } else {
                stack.pop();
            }
        }
        if (ast !== 0) {
            stack.push(ast);
        }
    }
    return stack;
}
```
