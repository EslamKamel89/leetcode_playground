# [653. Two Sum IV - Input is a BST](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary search tree and an integer `k`, return `true` *if there exist two elements in the BST such that their sum is equal to* `k`, *or* `false` *otherwise*.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/09/21/sum_tree_1.jpg)

**Input:** root = [5,3,6,2,4,null,7], k = 9

**Diagram**

```text
      5
     / \
    3   6
   / \   \
  2   4   7
```

**Output:** true

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/09/21/sum_tree_2.jpg)

**Input:** root = [5,3,6,2,4,null,7], k = 28

**Diagram**

```text
      5
     / \
    3   6
   / \   \
  2   4   7
```

**Output:** false

## Constraints:

- The number of nodes in the tree is in the range `[1, 104]`.
- `-104 <= Node.val <= 104`
- `root` is guaranteed to be a **valid** binary search tree.
- `-105 <= k <= 105`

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
    def findTarget(self, root: Optional[TreeNode], k: int) -> bool:
        data = []

        def dfs(node: Optional[TreeNode]):
            if not node:
                return
            dfs(node.left)
            data.append(node.val)
            dfs(node.right)

        dfs(root)
        left, right = 0, len(data) - 1
        while left < right:
            total = data[left] + data[right]
            if total == k:
                return True
            if total > k:
                right -= 1
            else:
                left += 1
        return False
```

### PHP

```php
class Solution {
    private function dfs(?TreeNode $node, array &$data): void {
        if ($node === null) {
            return;
        }
        $this->dfs($node->left, $data);
        $data[] = $node->val;
        $this->dfs($node->right, $data);
    }

    public function findTarget(?TreeNode $root, int $k): bool {
        $data = [];
        $this->dfs($root, $data);
        $left = 0;
        $right = count($data) - 1;
        while ($left < $right) {
            $total = $data[$left] + $data[$right];
            if ($total === $k) {
                return true;
            }
            if ($total > $k) {
                $right--;
            } else {
                $left++;
            }
        }
        return false;
    }
}
```

### TypeScript

```typescript
function findTarget(root: TreeNode | null, k: number): boolean {
    const data: number[] = [];

    function dfs(node: TreeNode | null): void {
        if (node === null) {
            return;
        }
        dfs(node.left);
        data.push(node.val);
        dfs(node.right);
    }

    dfs(root);
    let left = 0;
    let right = data.length - 1;
    while (left < right) {
        const total = data[left] + data[right];
        if (total === k) {
            return true;
        }
        if (total > k) {
            right--;
        } else {
            left++;
        }
    }
    return false;
}
```
