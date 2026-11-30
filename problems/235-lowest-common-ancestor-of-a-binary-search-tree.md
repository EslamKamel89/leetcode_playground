# [235. Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.

According to the [definition of LCA on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor): “The lowest common ancestor is defined between two nodes `p` and `q` as the lowest node in `T` that has both `p` and `q` as descendants (where we allow **a node to be a descendant of itself**).”

## Example 1:

[image](https://assets.leetcode.com/uploads/2018/12/14/binarysearchtree_improved.png)

**Input:** root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8

**Diagram**

```text
       6
     /   \
    2     8
   / \   / \
  0   4 7   9
     / \
    3   5

p = 2, q = 8, LCA = 6
```

**Output:** 6

**Explanation:** The LCA of nodes 2 and 8 is 6.

## Example 2:

[image](https://assets.leetcode.com/uploads/2018/12/14/binarysearchtree_improved.png)

**Input:** root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4

**Diagram**

```text
       6
     /   \
    2     8
   / \   / \
  0   4 7   9
     / \
    3   5

p = 2, q = 4, LCA = 2
```

**Output:** 2

**Explanation:** The LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself according to the LCA definition.

## Example 3:

**Input:** root = [2,1], p = 2, q = 1

**Diagram**

```text
  2
 /
1

p = 2, q = 1, LCA = 2
```

**Output:** 2

## Constraints:

- The number of nodes in the tree is in the range `[2, 105]`.
- `-109 <= Node.val <= 109`
- All `Node.val` are **unique**.
- `p != q`
- `p` and `q` will exist in the BST.

## Solutions

### Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None


class Solution:
    # def lowestCommonAncestor1(
    #     self, root: "TreeNode", p: "TreeNode", q: "TreeNode"
    # ) -> "TreeNode":
    #     curr = root
    #     while curr:
    #         if p.val > curr.val and q.val > curr.val:
    #             curr = curr.right
    #         elif p.val < curr.val and q.val < curr.val:
    #             curr = curr.left
    #         else:
    #             return curr
    #     return curr

    def lowestCommonAncestor(
        self, root: "TreeNode", p: "TreeNode", q: "TreeNode"
    ) -> "TreeNode":
        self.ans = None 
        def dfs(node:Optional[TreeNode]):
            if not node :
                return 
            if node is p or node is q :
                self.ans = node 
                return 
            if p.val > node.val and q.val > node.val :
                dfs(node.right)
            elif p.val < node.val and q.val < node.val :
                dfs(node.left)
            else :
                self.ans = node 
                return 
        dfs(root)
        return self.ans
```

### PHP

```php
class Solution {
    private ?TreeNode $ans = null;

    public function lowestCommonAncestor(?TreeNode $root, TreeNode $p, TreeNode $q): ?TreeNode {
        $this->ans = null;
        $this->dfs($root, $p, $q);
        return $this->ans;
    }

    private function dfs(?TreeNode $node, TreeNode $p, TreeNode $q): void {
        if ($node === null) {
            return;
        }
        if ($node === $p || $node === $q) {
            $this->ans = $node;
            return;
        }
        if ($p->val > $node->val && $q->val > $node->val) {
            $this->dfs($node->right, $p, $q);
        } elseif ($p->val < $node->val && $q->val < $node->val) {
            $this->dfs($node->left, $p, $q);
        } else {
            $this->ans = $node;
        }
    }
}
```

### TypeScript

```typescript
function lowestCommonAncestor(root: TreeNode | null, p: TreeNode, q: TreeNode): TreeNode | null {
    let ans: TreeNode | null = null;

    function dfs(node: TreeNode | null): void {
        if (node === null) {
            return;
        }
        if (node === p || node === q) {
            ans = node;
            return;
        }
        if (p.val > node.val && q.val > node.val) {
            dfs(node.right);
        } else if (p.val < node.val && q.val < node.val) {
            dfs(node.left);
        } else {
            ans = node;
        }
    }

    dfs(root);
    return ans;
}
```
