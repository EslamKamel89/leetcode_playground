# [111. Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a binary tree, find its minimum depth.

The minimum depth is the number of nodes along the shortest path from the root node down to the nearest leaf node.

**Note:** A leaf is a node with no children.

## Example 1:

[image](https://assets.leetcode.com/uploads/2020/10/12/ex_depth.jpg)

**Input:** root = [3,9,20,null,null,15,7]

**Diagram** (asterisk marks the nearest leaf)

```text
    3
   / \
  9*  20
     /  \
    15   7
```

**Output:** 2

## Example 2:

**Input:** root = [2,null,3,null,4,null,5,null,6]

**Diagram** (asterisk marks the nearest leaf)

```text
2
 \
  3
   \
    4
     \
      5
       \
        6*
```

**Output:** 5

## Constraints:

- The number of nodes in the tree is in the range `[0, 105]`.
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
class Solution:
    def minDepth(self, root: Optional[TreeNode]) -> int:
        if not root:
            return 0
        queue = deque()
        queue.append(root)
        depth = 0
        while queue:
            depth += 1
            for _ in range(len(queue)):
                node = queue.popleft()
                if not node.left and not node.right:
                    return depth
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
```

### PHP

```php
class Solution {
    public function minDepth(?TreeNode $root): int {
        if ($root === null) {
            return 0;
        }
        $queue = new SplQueue();
        $queue->enqueue($root);
        $depth = 0;
        while (!$queue->isEmpty()) {
            $depth++;
            $n = $queue->count();
            for ($i = 0; $i < $n; $i++) {
                $node = $queue->dequeue();
                if ($node->left === null && $node->right === null) {
                    return $depth;
                }
                if ($node->left !== null) {
                    $queue->enqueue($node->left);
                }
                if ($node->right !== null) {
                    $queue->enqueue($node->right);
                }
            }
        }
        return $depth;
    }
}
```

### TypeScript

```typescript
function minDepth(root: TreeNode | null): number {
    if (root === null) {
        return 0;
    }
    let queue = [root];
    let depth = 0;
    while (queue.length > 0) {
        depth++;
        const nextQueue: TreeNode[] = [];
        for (const node of queue) {
            if (node.left === null && node.right === null) {
                return depth;
            }
            if (node.left !== null) {
                nextQueue.push(node.left);
            }
            if (node.right !== null) {
                nextQueue.push(node.right);
            }
        }
        queue = nextQueue;
    }
    return depth;
}
```
