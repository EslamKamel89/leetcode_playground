# [82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/)

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

You are given the `head` of a **sorted** linked list.

Delete all nodes that have **duplicate** numbers, leaving only **distinct** numbers from the original list.

Return the linked list **sorted** as well.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/01/04/linkedlist1.jpg)

**Input:** head = [1,2,3,3,4,4,5]

**Diagram**

```text
Before: head -> 1 -> 2 -> 3 -> 3 -> 4 -> 4 -> 5 -> null
After:  head -> 1 -> 2 -> 5 -> null
```

**Output:** [1,2,5]

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/01/04/linkedlist2.jpg)

**Input:** head = [1,1,1,2,3]

**Diagram**

```text
Before: head -> 1 -> 1 -> 1 -> 2 -> 3 -> null
After:  head -> 2 -> 3 -> null
```

**Output:** [2,3]

## Constraints:

- The number of nodes in the list is in the range `[0, 300]`.
- `-100 <= Node.val <= 100`
- The list is guaranteed to be **sorted** in ascending order.

## Solutions

### Python

```python
class Solution:
    def deleteDuplicates(self, head: ListNode) -> ListNode:
        # sentinel
        sentinel = ListNode(0, head)

        # predecessor = the last node
        # before the sublist of duplicates
        pred = sentinel

        while head:
            # If it's the beginning of a duplicates sublist
            # skip all duplicates
            if head.next and head.val == head.next.val:
                # move till the end of duplicates sublist
                while head.next and head.val == head.next.val:
                    head = head.next

                # Skip all duplicates
                pred.next = head.next

            # Otherwise, move predecessor
            else:
                pred = pred.next

            # move forward
            head = head.next

        return sentinel.next
```

### PHP

```php
class Solution {
    public function deleteDuplicates(?ListNode $head): ?ListNode {
        $sentinel = new ListNode(0, $head);
        $pred = $sentinel;

        while ($head !== null) {
            if ($head->next !== null && $head->val === $head->next->val) {
                while ($head->next !== null && $head->val === $head->next->val) {
                    $head = $head->next;
                }
                $pred->next = $head->next;
            } else {
                $pred = $pred->next;
            }
            $head = $head->next;
        }

        return $sentinel->next;
    }
}
```

### TypeScript

```typescript
function deleteDuplicates(head: ListNode | null): ListNode | null {
    const sentinel = new ListNode(0, head);
    let pred = sentinel;

    while (head !== null) {
        if (head.next !== null && head.val === head.next.val) {
            while (head.next !== null && head.val === head.next.val) {
                head = head.next;
            }
            pred.next = head.next;
        } else {
            pred = pred.next!;
        }
        head = head.next;
    }

    return sentinel.next;
}
```
