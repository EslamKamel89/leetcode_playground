# [112. Path Sum](https://leetcode.com/problems/path-sum/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree and an integer `targetSum`, return `true` if the tree has a **root-to-leaf** path such that adding up all the values along the path equals `targetSum`.

A **leaf** is a node with no children.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/01/18/pathsum1.jpg)

**Input:** root = [5,4,8,11,null,13,4,7,2,null,null,null,1], targetSum = 22

**Diagram**

```text
        5
       / \
      4   8
     /   / \
    11  13  4
   /  \      \
  7    2      1

Matching path: 5 -> 4 -> 11 -> 2
Sum: 5 + 4 + 11 + 2 = 22
```

**Output:** true

**Explanation:** The root-to-leaf path with the target sum is shown.

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/01/18/pathsum2.jpg)

**Input:** root = [1,2,3], targetSum = 5

**Diagram**

```text
  1
 / \
2   3

Path sums: 1 + 2 = 3, 1 + 3 = 4
```

**Output:** false

**Explanation:** There are two root-to-leaf paths in the tree: (1 --> 2): The sum is 3. (1 --> 3): The sum is 4. There is no root-to-leaf path with sum = 5.

## Example 3:

**Input:** root = [], targetSum = 0

**Diagram**

```text
root -> null
```

**Output:** false

**Explanation:** Since the tree is empty, there are no root-to-leaf paths.

## Constraints:

- The number of nodes in the tree is in the range `[0, 5000]`.
- `-1000 <= Node.val <= 1000`
- `-1000 <= targetSum <= 1000`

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
    def hasPathSum(self, root: TreeNode | None, targetSum: int) -> bool:
        self.found = False
        def dfs(node:TreeNode | None , total:int) :
            if not node :
                return total
            total += node.val
            if not node.left and not node.right :
                print(total , node.val)
                if total  == targetSum :
                    self.found = True 
                    return total
            dfs(node.left , total)
            dfs(node.right , total)
            return total 
        dfs(root, 0)
        return self.found
        
```

### PHP

```php
class Solution {
    private bool $found = false;

    private function dfs(?TreeNode $node, int $total, int $targetSum): int {
        if ($node === null) {
            return $total;
        }
        $total += $node->val;
        if ($node->left === null && $node->right === null && $total === $targetSum) {
            $this->found = true;
            return $total;
        }
        $this->dfs($node->left, $total, $targetSum);
        $this->dfs($node->right, $total, $targetSum);
        return $total;
    }

    public function hasPathSum(?TreeNode $root, int $targetSum): bool {
        $this->found = false;
        $this->dfs($root, 0, $targetSum);
        return $this->found;
    }
}
```

### TypeScript

```typescript
function hasPathSum(root: TreeNode | null, targetSum: number): boolean {
    let found = false;

    function dfs(node: TreeNode | null, total: number): number {
        if (node === null) {
            return total;
        }
        total += node.val;
        if (node.left === null && node.right === null && total === targetSum) {
            found = true;
            return total;
        }
        dfs(node.left, total);
        dfs(node.right, total);
        return total;
    }

    dfs(root, 0);
    return found;
}
```
