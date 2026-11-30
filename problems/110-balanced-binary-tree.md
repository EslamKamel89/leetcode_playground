# [110. Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a binary tree, determine if it is **height-balanced**.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/10/06/balance_1.jpg)

**Input:** root = [3,9,20,null,null,15,7]

**Diagram**

```text
    3
   / \
  9   20
     /  \
    15   7
```

**Output:** true

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/10/06/balance_2.jpg)

**Input:** root = [1,2,2,3,3,null,null,4,4]

**Diagram**

```text
        1
       / \
      2   2
     / \
    3   3
   / \
  4   4
```

**Output:** false

## Example 3:

**Input:** root = []

**Diagram**

```text
root -> null
```

**Output:** true

## Constraints:

- The number of nodes in the tree is in the range `[0, 5000]`.
- `-104 <= Node.val <= 104`

## Solutions

### Python

```python
class Solution:
    def isBalanced(self, root: TreeNode | None) -> bool:
        self.balanced = True

        def dfs(node: TreeNode | None):
            if not node:
                return 0
            left = dfs(node.left)
            right = dfs(node.right)
            if abs(left - right) > 1:
                self.balanced = False
                return 0
            return 1 + max(left, right)

        dfs(root)
        return self.balanced
```

### PHP

```php
class Solution {
    private bool $balanced = true;

    private function dfs(?TreeNode $node): int {
        if ($node === null) {
            return 0;
        }
        $left = $this->dfs($node->left);
        $right = $this->dfs($node->right);
        if (abs($left - $right) > 1) {
            $this->balanced = false;
            return 0;
        }
        return 1 + max($left, $right);
    }

    public function isBalanced(?TreeNode $root): bool {
        $this->balanced = true;
        $this->dfs($root);
        return $this->balanced;
    }
}
```

### TypeScript

```typescript
function isBalanced(root: TreeNode | null): boolean {
    let balanced = true;

    function dfs(node: TreeNode | null): number {
        if (node === null) {
            return 0;
        }
        const left = dfs(node.left);
        const right = dfs(node.right);
        if (Math.abs(left - right) > 1) {
            balanced = false;
            return 0;
        }
        return 1 + Math.max(left, right);
    }

    dfs(root);
    return balanced;
}
```
