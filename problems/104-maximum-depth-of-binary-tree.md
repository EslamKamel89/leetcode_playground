# [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, return *its maximum depth*.

A binary tree's **maximum depth** is the number of nodes along the longest path from the root node down to the farthest leaf node.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/11/26/tmp-tree.jpg)

**Input:** root = [3,9,20,null,null,15,7]

**Diagram**

```text
    3          depth 1
   / \
  9   20       depth 2
      / \
     15  7     depth 3
```

**Output:** 3

## Example 2:

**Input:** root = [1,null,2]

**Diagram**

```text
1        depth 1
 \
  2      depth 2
```

**Output:** 2

## Constraints:

- The number of nodes in the tree is in the range `[0, 104]`.
- `-100 <= Node.val <= 100`

## Solutions

### Python

```python
class Solution:
    def maxDepth(self, root: TreeNode | None) -> int:
        self.max = 0

        def dfs(node: TreeNode | None, depth: int):
            if not node:
                return depth
            left = dfs(node.left, depth)
            right = dfs(node.right, depth)
            res = 1 + max(left, right)
            self.max = max(self.max, res)
            return res

        dfs(root, 0)
        return self.max
```

### PHP

```php
class Solution {
    private int $max = 0;

    private function dfs(?TreeNode $node, int $depth): int {
        if ($node === null) {
            return $depth;
        }
        $left = $this->dfs($node->left, $depth);
        $right = $this->dfs($node->right, $depth);
        $res = 1 + max($left, $right);
        $this->max = max($this->max, $res);
        return $res;
    }

    public function maxDepth(?TreeNode $root): int {
        $this->max = 0;
        $this->dfs($root, 0);
        return $this->max;
    }
}
```

### TypeScript

```typescript
function maxDepth(root: TreeNode | null): number {
    let max = 0;

    function dfs(node: TreeNode | null, depth: number): number {
        if (node === null) {
            return depth;
        }
        const left = dfs(node.left, depth);
        const right = dfs(node.right, depth);
        const res = 1 + Math.max(left, right);
        max = Math.max(max, res);
        return res;
    }

    dfs(root, 0);
    return max;
}
```
