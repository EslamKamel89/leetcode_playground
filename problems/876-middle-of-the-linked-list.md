# [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)

Solvedsvg

Easy

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given the `head` of a singly linked list, return *the middle node of the linked list*.

If there are two middle nodes, return **the second middle** node.

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/07/23/lc-midlist1.jpg)

**Input:** head = [1,2,3,4,5]

**Diagram**

```text
head -> 1 -> 2 -> 3 -> 4 -> 5 -> null
                  ^
                  returned node
```

**Output:** [3,4,5]

**Explanation:** The middle node of the list is node 3.

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/07/23/lc-midlist2.jpg)

**Input:** head = [1,2,3,4,5,6]

**Diagram**

```text
head -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> null
                       ^
                       returned node
```

**Output:** [4,5,6]

**Explanation:** Since the list has two middle nodes with values 3 and 4, we return the second one.

## Constraints:

- The number of nodes in the list is in the range `[1, 100]`.
- `1 <= Node.val <= 100`

## Solutions

### Python

```python
class Solution:
    def middleNode(self, head: Optional[ListNode]) -> Optional[ListNode]:
        slow, fast = head, head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        return slow
```

### PHP

```php
class Solution {
    public function middleNode(?ListNode $head): ?ListNode {
        $slow = $head;
        $fast = $head;
        while ($fast !== null && $fast->next !== null) {
            $slow = $slow->next;
            $fast = $fast->next->next;
        }
        return $slow;
    }
}
```

### TypeScript

```typescript
function middleNode(head: ListNode | null): ListNode | null {
    let slow = head;
    let fast = head;
    while (fast !== null && fast.next !== null) {
        slow = slow!.next;
        fast = fast.next.next;
    }
    return slow;
}
```
