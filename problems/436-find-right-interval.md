# 436. Find Right Interval

Solved  
Medium  
Topics  
conpanies icon  
Companies

You are given an array of intervals, where `intervals[i] = [starti, endi]` and each `starti` is unique.

The right interval for an interval `i` is an interval `j` such that `startj >= endi` and `startj` is minimized. Note that `i` may equal `j`.

Return an array of right interval indices for each interval `i`. If no right interval exists for interval `i`, then put `-1` at index `i`.

## Example 1:

**Input:** intervals = [[1,2]]

**Output:** [-1]

**Explanation:** There is only one interval in the collection, so it outputs -1.

## Example 2:

**Input:** intervals = [[3,4],[2,3],[1,2]]

**Diagram** (indices refer to the original input order)

```text
2 [1,2] -> 1 [2,3] -> 0 [3,4] -> none
```

**Output:** [-1,0,1]

**Explanation:** There is no right interval for [3,4].  
The right interval for [2,3] is [3,4] since start0 = 3 is the smallest start that is >= end1 = 3.  
The right interval for [1,2] is [2,3] since start1 = 2 is the smallest start that is >= end2 = 2.

## Example 3:

**Input:** intervals = [[1,4],[2,3],[3,4]]

**Diagram** (indices refer to the original input order)

```text
0 [1,4] -> none
1 [2,3] -> 2 [3,4] -> none
```

**Output:** [-1,2,-1]

**Explanation:** There is no right interval for [1,4] and [3,4].  
The right interval for [2,3] is [3,4] since start2 = 3 is the smallest start that is >= end1 = 3.

## Constraints:

- `1 <= intervals.length <= 2 * 104`
- `intervals[i].length == 2`
- `-106 <= starti <= endi <= 106`
- The start point of each interval is unique.

## Solutions

### Python

```python
class Solution:
    def findRightInterval(self, intervals: list[list[int]]) -> list[int]:
        starts = []  # [[start, index]]
        for i, (start, _) in enumerate(intervals):
            starts.append([start, i])
        starts.sort(key=lambda x: x[0])
        n = len(intervals)
        res = [-1] * n
        for i, (_, end) in enumerate(intervals):
            left, right = 0, n - 1
            while left <= right:
                m = (left + right) // 2
                start, i_res = starts[m]
                if start < end:
                    left = m + 1
                else:
                    right = m - 1
                    res[i] = i_res
        return res
```

### PHP

```php
class Solution {
    public function findRightInterval(array $intervals): array {
        $starts = []; // [start, original index] pairs
        foreach ($intervals as $i => [$start]) {
            $starts[] = [$start, $i];
        }
        usort($starts, fn (array $a, array $b): int => $a[0] <=> $b[0]);

        $n = count($intervals);
        $res = array_fill(0, $n, -1);
        foreach ($intervals as $i => [, $end]) {
            $left = 0;
            $right = $n - 1;
            while ($left <= $right) {
                $m = intdiv($left + $right, 2);
                [$start, $i_res] = $starts[$m];
                if ($start < $end) {
                    $left = $m + 1;
                } else {
                    $right = $m - 1;
                    $res[$i] = $i_res;
                }
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function findRightInterval(intervals: number[][]): number[] {
    const starts: [number, number][] = []; // [start, original index] pairs
    for (const [i, [start]] of intervals.entries()) {
        starts.push([start, i]);
    }
    starts.sort((a, b) => a[0] - b[0]);

    const n = intervals.length;
    const res = new Array<number>(n).fill(-1);
    for (const [i, [, end]] of intervals.entries()) {
        let left = 0;
        let right = n - 1;
        while (left <= right) {
            const m = Math.floor((left + right) / 2);
            const [start, i_res] = starts[m];
            if (start < end) {
                left = m + 1;
            } else {
                right = m - 1;
                res[i] = i_res;
            }
        }
    }
    return res;
}
```
