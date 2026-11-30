# [101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, *check whether it is a mirror of itself* (i.e., symmetric around its center).

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/02/19/symtree1.jpg)

**Input:** root = [1,2,2,3,4,4,3]

**Diagram**

```text
       1
     /   \
    2     2
   / \   / \
  3   4 4   3
```

**Output:** true

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/02/19/symtree2.jpg)

**Input:** root = [1,2,2,null,3,null,3]

**Diagram**

```text
       1
     /   \
    2     2
     \     \
      3     3
```

**Output:** false

## Constraints:

- The number of nodes in the tree is in the range `[1, 1000]`.
- `-100 <= Node.val <= 100`

**Follow up:** Could you solve it both recursively and iteratively?

## Solutions

### Python

```python
class Solution:
    def isSymmetric(
        self,
        root: Optional[TreeNode],
    ) -> bool:
        if not root:
            return True

        def dfs(left: Optional[TreeNode], right: Optional[TreeNode]):
            if not left and not right:
                return True
            if not left or not right:
                return False
            if left.val != right.val:
                return False
            return dfs(left.left, right.right) and dfs(left.right, right.left)

        return dfs(root.left, root.right)
```

### PHP

```php
class Solution {
    public function isSymmetric(?TreeNode $root): bool {
        if ($root === null) {
            return true;
        }
        return $this->dfs($root->left, $root->right);
    }

    private function dfs(?TreeNode $left, ?TreeNode $right): bool {
        if ($left === null && $right === null) {
            return true;
        }
        if ($left === null || $right === null) {
            return false;
        }
        if ($left->val !== $right->val) {
            return false;
        }
        return $this->dfs($left->left, $right->right)
            && $this->dfs($left->right, $right->left);
    }
}
```

### TypeScript

```typescript
function isSymmetric(root: TreeNode | null): boolean {
    if (root === null) {
        return true;
    }

    function dfs(left: TreeNode | null, right: TreeNode | null): boolean {
        if (left === null && right === null) {
            return true;
        }
        if (left === null || right === null) {
            return false;
        }
        if (left.val !== right.val) {
            return false;
        }
        return dfs(left.left, right.right) && dfs(left.right, right.left);
    }

    return dfs(root.left, root.right);
}
```
