# [337. House Robber III](https://leetcode.com/problems/house-robber-iii/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

The thief has found himself a new place for his thievery again. There is only one entrance to this area, called `root`.

Besides the `root`, each house has one and only one parent house. After a tour, the smart thief realized that all houses in this place form a binary tree. It will automatically contact the police if **two directly-linked houses were broken into on the same night**.

Given the `root` of the binary tree, return *the maximum amount of money the thief can rob **without alerting the police***.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/03/10/rob1-tree.jpg)

**Input:** root = [3,2,3,null,3,null,1]

**Diagram** (asterisks mark selected nodes)

```text
      3*
     / \
    2   3
     \   \
      3*  1*
```

**Output:** 7

**Explanation:** Maximum amount of money the thief can rob = 3 + 3 + 1 = 7.

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/03/10/rob2-tree.jpg)

**Input:** root = [3,4,5,1,3,null,1]

**Diagram** (asterisks mark selected nodes)

```text
      3
     / \
    4*  5*
   / \   \
  1   3   1
```

**Output:** 9

**Explanation:** Maximum amount of money the thief can rob = 4 + 5 = 9.

## Constraints:

- The number of nodes in the tree is in the range `[1, 104]`.
- `0 <= Node.val <= 104`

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
    def rob(self, root: Optional[TreeNode]) -> int:
        # return [with , without]
        def dfs(node: Optional[TreeNode]):
            if not node:
                return [0, 0]
            left = dfs(node.left)
            right = dfs(node.right)
            return [node.val + left[1] + right[1], max(left) + max(right)]

        return max(dfs(root))
```

### PHP

```php
class Solution {
    public function rob(?TreeNode $root): int {
        return max($this->dfs($root));
    }

    private function dfs(?TreeNode $node): array {
        // [with, without]
        if ($node === null) {
            return [0, 0];
        }
        $left = $this->dfs($node->left);
        $right = $this->dfs($node->right);
        return [$node->val + $left[1] + $right[1], max($left) + max($right)];
    }
}
```

### TypeScript

```typescript
function rob(root: TreeNode | null): number {
    function dfs(node: TreeNode | null): [number, number] {
        // [with, without]
        if (node === null) {
            return [0, 0];
        }
        const left = dfs(node.left);
        const right = dfs(node.right);
        return [node.val + left[1] + right[1], Math.max(...left) + Math.max(...right)];
    }

    return Math.max(...dfs(root));
}
```
