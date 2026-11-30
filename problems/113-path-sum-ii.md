# [113. Path Sum II](https://leetcode.com/problems/path-sum-ii/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree and an integer `targetSum`, return *all **root-to-leaf** paths where the sum of the node values in the path equals* `targetSum`*. Each path should be returned as a list of the node **values**, not node references*.

A **root-to-leaf** path is a path starting from the root and ending at any leaf node. A **leaf** is a node with no children.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/01/18/pathsumii1.jpg)

**Input:** root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22

**Diagram**

```text
         5
       /   \
      4     8
     /     / \
    11    13  4
   /  \      / \
  7    2    5   1

Matching paths
5 -> 4 -> 11 -> 2
5 -> 8 -> 4 -> 5
```

**Output:** [[5,4,11,2],[5,8,4,5]]

**Explanation:** There are two paths whose sum equals targetSum:

```text
5 + 4 + 11 + 2 = 22
5 + 8 + 4 + 5 = 22
```

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/01/18/pathsum2.jpg)

**Input:** root = [1,2,3], targetSum = 5

**Diagram**

```text
  1
 / \
2   3
```

**Output:** []

## Example 3:

**Input:** root = [1,2], targetSum = 0

**Diagram**

```text
  1
 /
2
```

**Output:** []

## Constraints:

- The number of nodes in the tree is in the range `[0, 5000]`.
- `-1000 <= Node.val <= 1000`
- `-1000 <= targetSum <= 1000`

## Solutions

### Python

```python
class Solution:
    def pathSum(
        self,
        root: Optional[TreeNode],
        targetSum: int,
    ) -> List[List[int]]:
        res = []

        def dfs(node: Optional[TreeNode], path: string, curr_sum: int):
            if not node:
                return
            curr_sum += node.val
            path += f"{node.val},"
            if not node.left and not node.right and curr_sum == targetSum:
                res.append([int(s) for s in path.split(",") if s != ""])
            dfs(node.left, path, curr_sum)
            dfs(node.right, path, curr_sum)

        dfs(root, "", 0)
        return res
```

### PHP

```php
class Solution {
    public function pathSum(?TreeNode $root, int $targetSum): array {
        $res = [];
        $this->dfs($root, '', 0, $targetSum, $res);
        return $res;
    }

    private function dfs(?TreeNode $node, string $path, int $curr_sum, int $targetSum, array &$res): void {
        if ($node === null) {
            return;
        }
        $curr_sum += $node->val;
        $path .= $node->val . ',';
        if ($node->left === null && $node->right === null && $curr_sum === $targetSum) {
            $res[] = array_map('intval', explode(',', substr($path, 0, -1)));
        }
        $this->dfs($node->left, $path, $curr_sum, $targetSum, $res);
        $this->dfs($node->right, $path, $curr_sum, $targetSum, $res);
    }
}
```

### TypeScript

```typescript
function pathSum(root: TreeNode | null, targetSum: number): number[][] {
    const res: number[][] = [];

    function dfs(node: TreeNode | null, path: string, curr_sum: number): void {
        if (node === null) {
            return;
        }
        curr_sum += node.val;
        path += node.val + ",";
        if (node.left === null && node.right === null && curr_sum === targetSum) {
            res.push(path.slice(0, -1).split(",").map(Number));
        }
        dfs(node.left, path, curr_sum);
        dfs(node.right, path, curr_sum);
    }

    dfs(root, "", 0);
    return res;
}
```
