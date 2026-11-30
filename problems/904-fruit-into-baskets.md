# [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the **type** of fruit the `ith` tree produces.

You want to collect as much fruit as possible. However, the owner has some strict rules that you must follow:

- You only have **two** baskets, and each basket can only hold a **single type** of fruit. There is no limit on the amount of fruit each basket can hold.
- Starting from any tree of your choice, you must pick **exactly one fruit** from **every** tree (including the start tree) while moving to the right. The picked fruits must fit in one of your baskets.
- Once you reach a tree with fruit that cannot fit in your baskets, you must stop.

Given the integer array `fruits`, return *the **maximum** number of fruits you can pick*.

## Example 1:

**Input:** fruits = [1,2,1]

**Diagram** (brackets mark the trees picked)

```text
[1  2  1]
```

**Output:** 3

**Explanation:** We can pick from all 3 trees.

## Example 2:

**Input:** fruits = [0,1,2,2]

**Diagram** (brackets mark the trees picked)

```text
0  [1  2  2]
```

**Output:** 3

**Explanation:** We can pick from trees [1,2,2]. If we had started at the first tree, we would only pick from trees [0,1].

## Example 3:

**Input:** fruits = [1,2,3,2,2]

**Diagram** (brackets mark the trees picked)

```text
1  [2  3  2  2]
```

**Output:** 4

**Explanation:** We can pick from trees [2,3,2,2]. If we had started at the first tree, we would only pick from trees [1,2].

## Constraints:

- `1 <= fruits.length <= 105`
- `0 <= fruits[i] < fruits.length`

## Solutions

### Python

```python
class Solution:
    def totalFruit(self, fruits: List[int]) -> int:
        window = defaultdict(int)
        start, res = 0, 0
        for end, fruit in enumerate(fruits):
            window[fruit] += 1
            if len(window) > 2:
                leaving = fruits[start]
                start += 1
                window[leaving] -= 1
                if window[leaving] == 0:
                    del window[leaving]
            res = max(res, sum(window.values()))
        return res
```

### PHP

```php
class Solution {
    public function totalFruit(array $fruits): int {
        $window = [];
        $start = 0;
        $res = 0;
        foreach ($fruits as $fruit) {
            $window[$fruit] = ($window[$fruit] ?? 0) + 1;
            if (count($window) > 2) {
                $leaving = $fruits[$start];
                $start++;
                $window[$leaving]--;
                if ($window[$leaving] === 0) {
                    unset($window[$leaving]);
                }
            }
            $res = max($res, array_sum($window));
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function totalFruit(fruits: number[]): number {
    const window = new Map<number, number>();
    let start = 0;
    let res = 0;
    for (const fruit of fruits) {
        window.set(fruit, (window.get(fruit) ?? 0) + 1);
        if (window.size > 2) {
            const leaving = fruits[start];
            start++;
            const count = window.get(leaving)! - 1;
            if (count === 0) {
                window.delete(leaving);
            } else {
                window.set(leaving, count);
            }
        }

        let total = 0;
        for (const count of window.values()) {
            total += count;
        }
        res = Math.max(res, total);
    }
    return res;
}
```
