# 86. Partition List

Code  
Testcase  
Testcase  
Test Result  
Leet

Solved  
Medium  
Topics  
conpanies icon  
Companies

Given the head of a linked list and a value `x`, partition it such that all nodes less than `x` come before nodes greater than or equal to `x`.

You should preserve the original relative order of the nodes in each of the two partitions.

## Example 1:

**Input:** head = [1,4,3,2,5,2], x = 3

**Diagram**

```text
head -> 1 -> 4 -> 3 -> 2 -> 5 -> 2 -> null
```

**Output:** [1,2,2,4,3,5]

## Example 2:

**Input:** head = [2,1], x = 2

**Diagram**

```text
head -> 2 -> 1 -> null
```

**Output:** [1,2]

## Constraints:

- The number of nodes in the list is in the range `[0, 200]`.
- `-100 <= Node.val <= 100`
- `-200 <= x <= 200`

## Solutions

### Python

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def partition(self, head: ListNode | None, x: int) -> ListNode | None:
        c_left = ListNode()
        left = c_left
        c_right = ListNode()
        right = c_right
        while head:
            if head.val < x:
                c_left.next = ListNode(head.val)
                c_left = c_left.next
            else:
                c_right.next = ListNode(head.val)
                c_right = c_right.next
            head = head.next
        c_left.next = right.next
        return left.next
```

### PHP

```php
class Solution {
    public function partition(?ListNode $head, int $x): ?ListNode {
        $c_left = new ListNode();
        $left = $c_left;
        $c_right = new ListNode();
        $right = $c_right;

        while ($head !== null) {
            if ($head->val < $x) {
                $c_left->next = new ListNode($head->val);
                $c_left = $c_left->next;
            } else {
                $c_right->next = new ListNode($head->val);
                $c_right = $c_right->next;
            }
            $head = $head->next;
        }
        $c_left->next = $right->next;
        return $left->next;
    }
}
```

### TypeScript

```typescript
function partition(head: ListNode | null, x: number): ListNode | null {
    let c_left = new ListNode();
    const left = c_left;
    let c_right = new ListNode();
    const right = c_right;

    while (head !== null) {
        if (head.val < x) {
            c_left.next = new ListNode(head.val);
            c_left = c_left.next;
        } else {
            c_right.next = new ListNode(head.val);
            c_right = c_right.next;
        }
        head = head.next;
    }
    c_left.next = right.next;
    return left.next;
}
```
