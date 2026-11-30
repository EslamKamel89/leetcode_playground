# [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, return *the length of the **diameter** of the tree*.

The **diameter** of a binary tree is the **length** of the longest path between any two nodes in a tree. This path may or may not pass through the `root`.

The **length** of a path between two nodes is represented by the number of edges between them.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/03/06/diamtree.jpg)

**Input:** root = [1,2,3,4,5]

**Diagram**

```text
    1
   / \
  2   3
 / \
4   5

One longest path: 4 -> 2 -> 1 -> 3 (3 edges)
```

**Output:** 3

**Explanation:** 3 is the length of the path [4,2,1,3] or [5,2,1,3].

## Example 2:

**Input:** root = [1,2]

**Diagram**

```text
  1
 /
2

Longest path: 2 -> 1 (1 edge)
```

**Output:** 1

## Constraints:

- The number of nodes in the tree is in the range `[1, 104]`.
- `-100 <= Node.val <= 100`

## Solutions

### Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        self.max = 0

        def dfs(node: Optional[TreeNode]):
            if not node:
                return 0
            left = dfs(node.left)
            right = dfs(node.right)
            self.max = max(self.max, left + right)
            return 1 + max(left, right)

        dfs(root)
        return self.max
```

### PHP

```php
class Solution {
    private int $max = 0;

    private function dfs(?TreeNode $node): int {
        if ($node === null) {
            return 0;
        }
        $left = $this->dfs($node->left);
        $right = $this->dfs($node->right);
        $this->max = max($this->max, $left + $right);
        return 1 + max($left, $right);
    }

    public function diameterOfBinaryTree(?TreeNode $root): int {
        $this->max = 0;
        $this->dfs($root);
        return $this->max;
    }
}
```

### TypeScript

```typescript
function diameterOfBinaryTree(root: TreeNode | null): number {
    let max = 0;

    function dfs(node: TreeNode | null): number {
        if (node === null) {
            return 0;
        }
        const left = dfs(node.left);
        const right = dfs(node.right);
        max = Math.max(max, left + right);
        return 1 + Math.max(left, right);
    }

    dfs(root);
    return max;
}
```
