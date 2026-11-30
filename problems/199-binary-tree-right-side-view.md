# [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `root` of a binary tree, imagine yourself standing on the **right side** of it, return *the values of the nodes you can see ordered from top to bottom*.

## Example 1:

**Input:** root = [1,2,3,null,5,null,4]

**Diagram** (asterisks mark visible nodes)

```text
      1*
     / \
    2   3*
     \   \
      5   4*
```

**Output:** [1,3,4]

**Explanation:**

[image](https://assets.leetcode.com/uploads/2024/11/24/tmpd5jn43fs-1.png)

## Example 2:

**Input:** root = [1,2,3,4,null,null,null,5]

**Diagram** (asterisks mark visible nodes)

```text
        1*
       / \
      2   3*
     /
    4*
   /
  5*
```

**Output:** [1,3,4,5]

**Explanation:**

[image](https://assets.leetcode.com/uploads/2024/11/24/tmpkpe40xeh-1.png)

## Example 3:

**Input:** root = [1,null,3]

**Diagram** (asterisks mark visible nodes)

```text
1*
 \
  3*
```

**Output:** [1,3]

## Example 4:

**Input:** root = []

**Diagram**

```text
root -> null
```

**Output:** []

## Constraints:

- The number of nodes in the tree is in the range `[0, 100]`.
- `-100 <= Node.val <= 100`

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
    def rightSideView(self, root: TreeNode | None) -> list[int]:
        if not root:
            return []
        queue = deque()
        queue.append(root)
        res = [root.val]
        while queue:
            right_node = None
            for _ in range(len(queue)):
                node = queue.pop()
                if node.left:
                    queue.appendleft(node.left)
                    right_node = node.left.val
                if node.right:
                    queue.appendleft(node.right)
                    right_node = node.right.val
            if right_node != None:
                res.append(right_node)
        return res
```

### PHP

```php
class Solution {
    public function rightSideView(?TreeNode $root): array {
        if ($root === null) {
            return [];
        }
        $queue = new SplQueue();
        $queue->enqueue($root);
        $res = [$root->val];
        while (!$queue->isEmpty()) {
            $right_node = null;
            $n = $queue->count();
            for ($i = 0; $i < $n; $i++) {
                $node = $queue->dequeue();
                if ($node->left !== null) {
                    $queue->enqueue($node->left);
                    $right_node = $node->left->val;
                }
                if ($node->right !== null) {
                    $queue->enqueue($node->right);
                    $right_node = $node->right->val;
                }
            }
            if ($right_node !== null) {
                $res[] = $right_node;
            }
        }
        return $res;
    }
}
```

### TypeScript

```typescript
function rightSideView(root: TreeNode | null): number[] {
    if (root === null) {
        return [];
    }
    let queue = [root];
    const res = [root.val];
    while (queue.length > 0) {
        let right_node: number | null = null;
        const nextQueue: TreeNode[] = [];
        for (const node of queue) {
            if (node.left !== null) {
                nextQueue.push(node.left);
                right_node = node.left.val;
            }
            if (node.right !== null) {
                nextQueue.push(node.right);
                right_node = node.right.val;
            }
        }
        if (right_node !== null) {
            res.push(right_node);
        }
        queue = nextQueue;
    }
    return res;
}
```
