# 100. Same Tree

Solved  
Easy  
Topics  
conpanies icon  
Companies

Given the roots of two binary trees `p` and `q`, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

## Example 1:

**Input:** p = [1,2,3], q = [1,2,3]

**Diagram**

```text
  p         q
  1         1
 / \       / \
2   3     2   3
```

**Output:** true

## Example 2:

**Input:** p = [1,2], q = [1,null,2]

**Diagram**

```text
  p         q
  1         1
 /           \
2             2
```

**Output:** false

## Example 3:

**Input:** p = [1,2,1], q = [1,1,2]

**Diagram**

```text
  p         q
  1         1
 / \       / \
2   1     1   2
```

**Output:** false

## Constraints:

- The number of nodes in both trees is in the range `[0, 100]`.
- `-104 <= Node.val <= 104`

---

Seen this question in a real interview before?

1/6  
Yes  
No

Accepted  
3,809,547/5.6M  
Acceptance Rate  
68.3%  
Topics  
icon  
Companies  
Discussion (290)

Choose a type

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
    def isSameTree(
        self,
        p: Optional[TreeNode],
        q: Optional[TreeNode],
    ) -> bool:
        if not p and not q:
            return True
        if not p or not q:
            return False
        if p.val != q.val:
            return False
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

### PHP

```php
class Solution {
    public function isSameTree(?TreeNode $p, ?TreeNode $q): bool {
        if ($p === null && $q === null) {
            return true;
        }
        if ($p === null || $q === null) {
            return false;
        }
        if ($p->val !== $q->val) {
            return false;
        }
        return $this->isSameTree($p->left, $q->left) && $this->isSameTree($p->right, $q->right);
    }
}
```

### TypeScript

```typescript
function isSameTree(p: TreeNode | null, q: TreeNode | null): boolean {
    if (p === null && q === null) {
        return true;
    }
    if (p === null || q === null) {
        return false;
    }
    if (p.val !== q.val) {
        return false;
    }
    return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
}
```
