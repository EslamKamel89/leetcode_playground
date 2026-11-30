# [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, *determine if it is a valid binary search tree (BST)*.

A **valid BST** is defined as follows:

- The left subtree of a node contains only nodes with keys **strictly less than** the node's key.
- The right subtree of a node contains only nodes with keys **strictly greater than** the node's key.
- Both the left and right subtrees must also be binary search trees.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/12/01/tree1.jpg)

**Input:** root = [2,1,3]

**Diagram**

```text
  2
 / \
1   3
```

**Output:** true

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/12/01/tree2.jpg)

**Input:** root = [5,1,4,null,null,3,6]

**Diagram** (asterisk marks the right child that violates the rule)

```text
    5
   / \
  1   4*
     / \
    3   6
```

**Output:** false

**Explanation:** The root node's value is 5 but its right child's value is 4.

## Constraints:

- The number of nodes in the tree is in the range `[1, 104]`.
- `-231 <= Node.val <= 231 - 1`

## Solutions

### Python

```python
class Solution:
    def isValidBST(
        self,
        root: Optional[TreeNode],
    ) -> bool:
        def dfs(node:Optional[TreeNode] , min:float , max:float) :
            if not node :
                return True 
            if not (min < node.val < max):
                return False 
            return (dfs(node.left, min , node.val) and dfs(node.right , node.val, max))
        return dfs(root , float('-inf') , float('inf'))
```

### PHP

```php
class Solution {
    private function dfs(?TreeNode $node, float $min, float $max): bool {
        if ($node === null) {
            return true;
        }
        if (!($min < $node->val && $node->val < $max)) {
            return false;
        }
        return $this->dfs($node->left, $min, $node->val)
            && $this->dfs($node->right, $node->val, $max);
    }

    public function isValidBST(?TreeNode $root): bool {
        return $this->dfs($root, -INF, INF);
    }
}
```

### TypeScript

```typescript
function isValidBST(root: TreeNode | null): boolean {
    function dfs(node: TreeNode | null, min: number, max: number): boolean {
        if (node === null) {
            return true;
        }
        if (!(min < node.val && node.val < max)) {
            return false;
        }
        return dfs(node.left, min, node.val) && dfs(node.right, node.val, max);
    }

    return dfs(root, -Infinity, Infinity);
}
```
