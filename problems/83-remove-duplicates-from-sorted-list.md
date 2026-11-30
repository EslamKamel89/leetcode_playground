# [83. Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `head` of a sorted linked list, *delete all duplicates such that each element appears only once*. Return *the linked list **sorted** as well*.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/01/04/list1.jpg)

**Input:** head = [1,1,2]

**Diagram**

```text
Before: head -> 1 -> 1 -> 2 -> null
After:  head -> 1 -> 2 -> null
```

**Output:** [1,2]

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/01/04/list2.jpg)

**Input:** head = [1,1,2,3,3]

**Diagram**

```text
Before: head -> 1 -> 1 -> 2 -> 3 -> 3 -> null
After:  head -> 1 -> 2 -> 3 -> null
```

**Output:** [1,2,3]

## Constraints:

- The number of nodes in the list is in the range `[0, 300]`.
- `-100 <= Node.val <= 100`
- The list is guaranteed to be **sorted** in ascending order.

## Solutions

### Python

```python
class Solution:
    def deleteDuplicates(self, head: ListNode) -> ListNode:
        current = head
        while current is not None and current.next is not None:
            if current.next.val == current.val:
                current.next = current.next.next
            else:
                current = current.next
        return head
```

### PHP

```php
class Solution {
    public function deleteDuplicates(?ListNode $head): ?ListNode {
        $current = $head;
        while ($current !== null && $current->next !== null) {
            if ($current->next->val === $current->val) {
                $current->next = $current->next->next;
            } else {
                $current = $current->next;
            }
        }
        return $head;
    }
}
```

### TypeScript

```typescript
function deleteDuplicates(head: ListNode | null): ListNode | null {
    let current = head;
    while (current !== null && current.next !== null) {
        if (current.next.val === current.val) {
            current.next = current.next.next;
        } else {
            current = current.next;
        }
    }
    return head;
}
```
