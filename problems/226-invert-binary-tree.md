# [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, invert the tree, and return *its root*.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/03/14/invert1-tree.jpg)

**Input:** root = [4,2,7,1,3,6,9]

**Diagram**

```text
   Before       After
      4           4
     / \         / \
    2   7       7   2
   / \ / \     / \ / \
  1  3 6  9   9  6 3  1
```

**Output:** [4,7,2,9,6,3,1]

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/03/14/invert2-tree.jpg)

**Input:** root = [2,1,3]

**Diagram**

```text
Before   After
   2       2
  / \     / \
 1   3   3   1
```

**Output:** [2,3,1]

## Example 3:

**Input:** root = []

**Diagram**

```text
Before   After
 null    null
```

**Output:** []

## Constraints:

- The number of nodes in the tree is in the range `[0, 100]`.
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
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        def dfs(node: Optional[TreeNode]):
            if not node:
                return
            dfs(node.left)
            dfs(node.right)
            node.left, node.right = node.right, node.left

        dfs(root)
        return root
```

### PHP

```php
class Solution {
    private function dfs(?TreeNode $node): void {
        if ($node === null) {
            return;
        }
        $this->dfs($node->left);
        $this->dfs($node->right);
        [$node->left, $node->right] = [$node->right, $node->left];
    }

    public function invertTree(?TreeNode $root): ?TreeNode {
        $this->dfs($root);
        return $root;
    }
}
```

### TypeScript

```typescript
function invertTree(root: TreeNode | null): TreeNode | null {
    function dfs(node: TreeNode | null): void {
        if (node === null) {
            return;
        }
        dfs(node.left);
        dfs(node.right);
        [node.left, node.right] = [node.right, node.left];
    }

    dfs(root);
    return root;
}
```
