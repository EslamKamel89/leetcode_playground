# [207. Course Schedule](https://leetcode.com/problems/course-schedule/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you **must** take course `bi` first if you want to take course `ai`.

- For example, the pair `[0, 1]`, indicates that to take course `0` you have to first take course `1`.

Return `true` if you can finish all courses. Otherwise, return `false`.

## Example 1:

**Input:** numCourses = 2, prerequisites = [[1,0]]

**Diagram** (each arrow points from a course to its prerequisite)

```text
1 -> 0
```

**Output:** true

**Explanation:** There are a total of 2 courses to take.  To take course 1 you should have finished course 0. So it is possible.

## Example 2:

**Input:** numCourses = 2, prerequisites = [[1,0],[0,1]]

**Diagram** (each arrow points from a course to its prerequisite)

```text
1 -> 0 -> 1 (cycle)
```

**Output:** false

**Explanation:** There are a total of 2 courses to take.  To take course 1 you should have finished course 0, and to take course 0 you should also have finished course 1. So it is impossible.

## Constraints:

- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= ai, bi < numCourses`
- All the pairs prerequisites[i] are **unique**.

## Solutions

### Python

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        graph = defaultdict(list)
        for a, b in prerequisites:
            graph[a].append(b)
        NOT_VISITED, VISITING, VISITED = 0, 1, 2
        states = [NOT_VISITED] * numCourses

        def dfs(course: int) -> bool:
            state = states[course]
            if state == VISITED:
                return True
            if state == VISITING:
                return False
            states[course] = VISITING
            for nei in graph[course]:
                if not dfs(nei):
                    return False
            states[course] = VISITED
            return True

        for course in range(numCourses):
            if not dfs(course):
                return False
        return True
```

### PHP

```php
class Solution {
    private const NOT_VISITED = 0;
    private const VISITING = 1;
    private const VISITED = 2;

    public function canFinish(int $numCourses, array $prerequisites): bool {
        $graph = array_fill(0, $numCourses, []);
        foreach ($prerequisites as [$a, $b]) {
            $graph[$a][] = $b;
        }
        $states = array_fill(0, $numCourses, self::NOT_VISITED);

        for ($course = 0; $course < $numCourses; $course++) {
            if (!$this->dfs($course, $graph, $states)) {
                return false;
            }
        }
        return true;
    }

    private function dfs(int $course, array $graph, array &$states): bool {
        $state = $states[$course];
        if ($state === self::VISITED) {
            return true;
        }
        if ($state === self::VISITING) {
            return false;
        }
        $states[$course] = self::VISITING;
        foreach ($graph[$course] as $nei) {
            if (!$this->dfs($nei, $graph, $states)) {
                return false;
            }
        }
        $states[$course] = self::VISITED;
        return true;
    }
}
```

### TypeScript

```typescript
function canFinish(numCourses: number, prerequisites: number[][]): boolean {
    const graph = Array.from({ length: numCourses }, (): number[] => []);
    for (const [a, b] of prerequisites) {
        graph[a].push(b);
    }
    const [NOT_VISITED, VISITING, VISITED] = [0, 1, 2];
    const states = new Array<number>(numCourses).fill(NOT_VISITED);

    function dfs(course: number): boolean {
        const state = states[course];
        if (state === VISITED) {
            return true;
        }
        if (state === VISITING) {
            return false;
        }
        states[course] = VISITING;
        for (const nei of graph[course]) {
            if (!dfs(nei)) {
                return false;
            }
        }
        states[course] = VISITED;
        return true;
    }

    for (let course = 0; course < numCourses; course++) {
        if (!dfs(course)) {
            return false;
        }
    }
    return true;
}
```
