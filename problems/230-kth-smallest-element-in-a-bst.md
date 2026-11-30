# [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given the `root` of a binary search tree, and an integer `k`, return *the* `kth` *smallest value (**1-indexed**) of all the values of the nodes in the tree*.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/01/28/kthtree1.jpg)

**Input:** root = [3,1,4,null,2], k = 1

**Diagram** (asterisk marks the selected node)

```text
    3
   / \
  1*  4
   \
    2
```

**Output:** 1

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/01/28/kthtree2.jpg)

**Input:** root = [5,3,6,2,4,null,null,1], k = 3

**Diagram** (asterisk marks the selected node)

```text
      5
     / \
    3*  6
   / \
  2   4
 /
1
```

**Output:** 3

## Constraints:

- The number of nodes in the tree is `n`.
- `1 <= k <= n <= 104`
- `0 <= Node.val <= 104`

**Follow up:** If the BST is modified often (i.e., we can do insert and delete operations) and you need to find the kth smallest frequently, how would you optimize?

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
    def kthSmallest(self, root: TreeNode | None, k: int) -> int:
        self.count = 0
        self.res = None 
        def dfs(node: TreeNode |None):
            if not node:
                return None 
            dfs(node.left)
            self.count += 1
            if self.count == k :
                self.res = node.val
                return 
            dfs(node.right)
        dfs(root)
        return self.res
        
```

### PHP

```php
class Solution {
    private int $count = 0;
    private ?int $res = null;

    public function kthSmallest(?TreeNode $root, int $k): int {
        $this->count = 0;
        $this->res = null;
        $this->dfs($root, $k);
        return $this->res;
    }

    private function dfs(?TreeNode $node, int $k): void {
        if ($node === null) {
            return;
        }
        $this->dfs($node->left, $k);
        $this->count++;
        if ($this->count === $k) {
            $this->res = $node->val;
            return;
        }
        $this->dfs($node->right, $k);
    }
}
```

### TypeScript

```typescript
function kthSmallest(root: TreeNode | null, k: number): number {
    let count = 0;
    let res: number | null = null;

    function dfs(node: TreeNode | null): void {
        if (node === null) {
            return;
        }
        dfs(node.left);
        count++;
        if (count === k) {
            res = node.val;
            return;
        }
        dfs(node.right);
    }

    dfs(root);
    return res!;
}
```
