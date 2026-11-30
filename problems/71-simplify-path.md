# 71. Simplify Path

Solved  
Medium  
Topics  
conpanies icon  
Companies

You are given an absolute path for a Unix-style file system, which always begins with a slash `'/'`. Your task is to transform this absolute path into its simplified canonical path.

The rules of a Unix-style file system are as follows:

- A single period `'.'` represents the current directory.
- A double period `'..'` represents the previous/parent directory.
- Multiple consecutive slashes such as `'//'` and `'///'` are treated as a single slash `'/'`.
- Any sequence of periods that does not match the rules above should be treated as a valid directory or file name. For example, `'...'` and `'....'` are valid directory or file names.

The simplified canonical path should follow these rules:

- The path must start with a single slash `'/'`.
- Directories within the path must be separated by exactly one slash `'/'`.
- The path must not end with a slash `'/'`, unless it is the root directory.
- The path must not have any single or double periods (`'.'` and `'..'`) used to denote current or parent directories.

Return the simplified canonical path.

## Example 1:

**Input:** path = "/home/"

**Output:** "/home"

**Explanation:**

The trailing slash should be removed.

## Example 2:

**Input:** path = "/home//foo/"

**Output:** "/home/foo"

**Explanation:**

Multiple consecutive slashes are replaced by a single one.

## Example 3:

**Input:** path = "/home/user/Documents/../Pictures"

**Directory trace**

```text
Section      Current path
start        /
home         /home
user         /home/user
Documents    /home/user/Documents
..           /home/user
Pictures     /home/user/Pictures
```

**Output:** "/home/user/Pictures"

**Explanation:**

A double period ".." refers to the directory up a level (the parent directory).

## Example 4:

**Input:** path = "/../"

**Directory trace**

```text
Section      Current path
start        /
..           /
```

**Output:** "/"

**Explanation:**

Going one level up from the root directory is not possible.

## Example 5:

**Input:** path = "/.../a/../b/c/../d/./"

**Directory trace**

```text
Section      Current path
start        /
...          /...
a            /.../a
..           /...
b            /.../b
c            /.../b/c
..           /.../b
d            /.../b/d
.            /.../b/d
```

**Output:** "/.../b/d"

**Explanation:**

"..." is a valid name for a directory in this problem.

## Constraints:

- `1 <= path.length <= 3000`
- `path` consists of English letters, digits, period `'.'`, slash `'/'` or `'_'`.
- `path` is a valid absolute Unix path.

## Solutions

### Python

```python
class Solution:
    def simplifyPath(self, path: str) -> str:
        sections = path.split("/")
        stack = []
        for section in sections:
            if section == "" or section == ".":
                continue
            if stack and section == "..":
                stack.pop()
            elif section == "..":
                continue
            else:
                stack.append(section)
        return "/" + "/".join(stack)
```

### PHP

```php
class Solution {
    public function simplifyPath(string $path): string {
        $sections = explode('/', $path);
        $stack = [];
        foreach ($sections as $section) {
            if ($section === '' || $section === '.') {
                continue;
            }
            if ($stack !== [] && $section === '..') {
                array_pop($stack);
            } elseif ($section === '..') {
                continue;
            } else {
                $stack[] = $section;
            }
        }
        return '/' . implode('/', $stack);
    }
}
```

### TypeScript

```typescript
function simplifyPath(path: string): string {
    const sections = path.split("/");
    const stack: string[] = [];
    for (const section of sections) {
        if (section === "" || section === ".") {
            continue;
        }
        if (stack.length > 0 && section === "..") {
            stack.pop();
        } else if (section === "..") {
            continue;
        } else {
            stack.push(section);
        }
    }
    return "/" + stack.join("/");
}
```
