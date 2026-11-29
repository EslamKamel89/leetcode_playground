# [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)

Solvedsvg

Hard

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.

## Example 1:

[image](https://assets.leetcode.com/uploads/2018/10/22/rainwatertrap.png)

**Input:** height = [0,1,0,2,1,0,1,3,2,1,2,1]

**Diagram**

```text
3 |                       #
2 |           #  ~  ~  ~  #  #  ~  #
1 |     #  ~  #  #  ~  #  #  #  #  #  #
0 +------------------------------------
     0  1  2  3  4  5  6  7  8  9 10 11  index

# = elevation, ~ = trapped water
```

**Output:** 6

**Explanation:** The above elevation map (black section) is represented by array [0,1,0,2,1,0,1,3,2,1,2,1]. In this case, 6 units of rain water (blue section) are being trapped.

## Example 2:

**Input:** height = [4,2,0,3,2,5]

**Diagram**

```text
5 |                 #
4 |  #  ~  ~  ~  ~  #
3 |  #  ~  ~  #  ~  #
2 |  #  #  ~  #  #  #
1 |  #  #  ~  #  #  #
0 +------------------
     0  1  2  3  4  5  index

# = elevation, ~ = trapped water
```

**Output:** 9

## Constraints:

- `n == height.length`
- `1 <= n <= 2 * 104`
- `0 <= height[i] <= 105`

## Solutions

### Python

```python
class Solution:
    def trap(self, height: List[int]) -> int:
        max_rights = []
        for h in height:
            if not max_rights:
                max_rights.append(h)
                continue
            max_right = max_rights[-1]
            if h > max_right:
                max_rights.append(h)
            else:
                max_rights.append(max_right)
        max_left = 0
        water = 0
        for i in range(len(height) - 1, -1, -1):
            max_right = max_rights[i]
            max_left = max(max_left, height[i])
            new_water = min(max_right, max_left) - height[i]
            if new_water > 0:
                water += new_water
        return water
        
```

### PHP

```php
class Solution {
    public function trap(array $height): int {
        $max_rights = [];
        foreach ($height as $h) {
            if ($max_rights === []) {
                $max_rights[] = $h;
                continue;
            }
            $max_right = $max_rights[count($max_rights) - 1];
            if ($h > $max_right) {
                $max_rights[] = $h;
            } else {
                $max_rights[] = $max_right;
            }
        }

        $max_left = 0;
        $water = 0;
        for ($i = count($height) - 1; $i >= 0; $i--) {
            $max_right = $max_rights[$i];
            $max_left = max($max_left, $height[$i]);
            $new_water = min($max_right, $max_left) - $height[$i];
            if ($new_water > 0) {
                $water += $new_water;
            }
        }
        return $water;
    }
}
```

### TypeScript

```typescript
function trap(height: number[]): number {
    const max_rights: number[] = [];
    for (const h of height) {
        if (max_rights.length === 0) {
            max_rights.push(h);
            continue;
        }
        const max_right = max_rights[max_rights.length - 1];
        if (h > max_right) {
            max_rights.push(h);
        } else {
            max_rights.push(max_right);
        }
    }

    let max_left = 0;
    let water = 0;
    for (let i = height.length - 1; i >= 0; i--) {
        const max_right = max_rights[i];
        max_left = Math.max(max_left, height[i]);
        const new_water = Math.min(max_right, max_left) - height[i];
        if (new_water > 0) {
            water += new_water;
        }
    }
    return water;
}
```
