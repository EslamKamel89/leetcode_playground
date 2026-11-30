# [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given the `root` of a binary tree, return *the level order traversal of its nodes' values*. (i.e., from left to right, level by level).

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/02/19/tree1.jpg)

**Input:** root = [3,9,20,null,null,15,7]

**Diagram**

```text
    3         Level 1
   / \
  9   20      Level 2
     /  \
    15   7    Level 3
```

**Output:** [[3],[9,20],[15,7]]

## Example 2:

**Input:** root = [1]

**Diagram**

```text
1    Level 1
```

**Output:** [[1]]

## Example 3:

**Input:** root = []

**Diagram**

```text
root -> null
```

**Output:** []

## Constraints:

- The number of nodes in the tree is in the range `[0, 2000]`.
- `-1000 <= Node.val <= 1000`

## Solutions

### Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
from collections import deque
class Solution:
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:
        res  = []
        queue = deque()
        queue.append(root)
        while queue :
            # print('++++++++++++++++++++++++++')
            level = []
            n = len(queue)
            for _ in range(n):
                # print('------------------------')
                # print(len(queue))
                node = queue.pop()             
                # print(node.val if node else None)
                if not node:
                    continue
                level.append(node.val)
                if  node.left :
                    queue.appendleft(node.left)
                if  node.right :
                    queue.appendleft(node.right)
                # print(len(queue))
            if level :
                res.append(level)
        return res


        
```

### PHP

```php
class Solution {
    public function levelOrder(?TreeNode $root): array {
        $res = [];
        $queue = new SplQueue();
        $queue->enqueue($root);
        while (!$queue->isEmpty()) {
            $level = [];
            $n = $queue->count();
            for ($i = 0; $i < $n; $i++) {
                $node = $queue->dequeue();
                if ($node === null) {
                    continue;
                }
                $level[] = $node->val;
                if ($node->left !== null) {
                    $queue->enqueue($node->left);
                }
                if ($node->right !== null) {
                    $queue->enqueue($node->right);
                }
            }
            if ($level !== []) {
                $res[] = $level;
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function levelOrder(root: TreeNode | null): number[][] {
    const res: number[][] = [];
    let queue: (TreeNode | null)[] = [root];
    while (queue.length > 0) {
        const level: number[] = [];
        const nextQueue: TreeNode[] = [];
        for (const node of queue) {
            if (node === null) {
                continue;
            }
            level.push(node.val);
            if (node.left !== null) {
                nextQueue.push(node.left);
            }
            if (node.right !== null) {
                nextQueue.push(node.right);
            }
        }
        if (level.length > 0) {
            res.push(level);
        }
        queue = nextQueue;
    }
    return res;
}
```
