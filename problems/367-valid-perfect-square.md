# 367. Valid Perfect Square

Solved  
Easy  
Topics  
conpanies icon  
Companies

Given a positive integer `num`, return `true` if `num` is a perfect square or `false` otherwise.

A perfect square is an integer that is the square of an integer. In other words, it is the product of some integer with itself.

You must not use any built-in library function, such as `sqrt`.

## Example 1:

**Input:** num = 16

**Search trace**

```text
Left  Right  Mid  Square  Action
0     16     8    64      Set right to 7
0     7      3    9       Set left to 4
4     7      5    25      Set right to 4
4     4      4    16      Return true
```

**Output:** true

**Explanation:** We return true because 4 \* 4 = 16 and 4 is an integer.

## Example 2:

**Input:** num = 14

**Search trace**

```text
Left  Right  Mid  Square  Action
0     14     7    49      Set right to 6
0     6      3    9       Set left to 4
4     6      5    25      Set right to 4
4     4      4    16      Set right to 3
4     3      -    -       Return false
```

**Output:** false

**Explanation:** We return false because 3.742 \* 3.742 = 14 and 3.742 is not an integer.

## Constraints:

- `1 <= num <= 231 - 1`

---

Seen this question in a real interview before?

1/6  
Yes  
No

Accepted  
1,027,480/2.3M  
Acceptance Rate  
45.2%  
Topics  
icon  
Companies  
Similar Questions  
Discussion (141)

## Solutions

### Python

```python
class Solution:
    def isPerfectSquare(
        self,
        num: int,
    ) -> bool:
        left, right = 0, num
        while left <= right:
            m = (left + right) // 2
            sq = m * m
            if sq == num:
                return True
            if sq > num:
                right = m - 1
            else:
                left = m + 1
        return False
```

### PHP

```php
class Solution {
    public function isPerfectSquare(int $num): bool {
        $left = 0;
        $right = $num;
        while ($left <= $right) {
            $m = intdiv($left + $right, 2);
            $sq = $m * $m;
            if ($sq === $num) {
                return true;
            }
            if ($sq > $num) {
                $right = $m - 1;
            } else {
                $left = $m + 1;
            }
        }
        return false;
    }
}
```

### TypeScript

```typescript
function isPerfectSquare(num: number): boolean {
    let left = 0;
    let right = num;
    while (left <= right) {
        const m = Math.floor((left + right) / 2);
        const sq = m * m;
        if (sq === num) {
            return true;
        }
        if (sq > num) {
            right = m - 1;
        } else {
            left = m + 1;
        }
    }
    return false;
}
```
