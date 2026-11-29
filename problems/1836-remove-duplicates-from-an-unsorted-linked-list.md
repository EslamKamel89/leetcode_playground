# [1836. Remove Duplicates From an Unsorted Linked List](https://leetcode.com/problems/remove-duplicates-from-an-unsorted-linked-list/)

**svg**

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Given the `head` of a linked list, find all the values that appear **more than once** in the list and delete the nodes that have any of those values.

Return *the linked list after the deletions.*

## Example 1:

[image](https://assets.leetcode.com/uploads/2021/04/21/tmp-linked-list.jpg)

**Input:** head = [1,2,3,2]

**Diagram**

```text
head -> 1 -> 2 -> 3 -> 2 -> null
```

**Output:** [1,3]

**Explanation:** 2 appears twice in the linked list, so all 2's should be deleted. After deleting all 2's, we are left with [1,3].

## Example 2:

[image](https://assets.leetcode.com/uploads/2021/04/21/tmp-linked-list-1.jpg)

**Input:** head = [2,1,1,2]

**Diagram**

```text
head -> 2 -> 1 -> 1 -> 2 -> null
```

**Output:** []

**Explanation:** 2 and 1 both appear twice. All the elements should be deleted.

## Example 3:

[image](https://assets.leetcode.com/uploads/2021/04/21/tmp-linked-list-2.jpg)

**Input:** head = [3,2,2,1,3,2,4]

**Diagram**

```text
head -> 3 -> 2 -> 2 -> 1 -> 3 -> 2 -> 4 -> null
```

**Output:** [1,4]

**Explanation:** 3 appears twice and 2 appears three times. After deleting all 3's and 2's, we are left with [1,4].

## Constraints:

- The number of nodes in the list is in the range `[1, 105]`
- `1 <= Node.val <= 105`

## Solutions

### Python

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def deleteDuplicatesUnsorted(self, head: ListNode) -> ListNode:
        freq = defaultdict(int)
        current = head 
        while current :
            freq[current.val] += 1 
            current = current.next
        current = head 
        previous = ListNode()
        new_head = previous
        while current :
            if freq[current.val]  == 1 :
                previous.next = current 
                previous = current
            current = current.next
        previous.next = None 
        return new_head.next

        
```

### PHP

```php
class Solution {
    public function deleteDuplicatesUnsorted(?ListNode $head): ?ListNode {
        $freq = [];
        $current = $head;
        while ($current !== null) {
            $freq[$current->val] = ($freq[$current->val] ?? 0) + 1;
            $current = $current->next;
        }

        $current = $head;
        $previous = new ListNode();
        $new_head = $previous;
        while ($current !== null) {
            if ($freq[$current->val] === 1) {
                $previous->next = $current;
                $previous = $current;
            }
            $current = $current->next;
        }
        $previous->next = null;
        return $new_head->next;
    }
}
```

### TypeScript

```typescript
function deleteDuplicatesUnsorted(head: ListNode | null): ListNode | null {
    const freq = new Map<number, number>();
    let current = head;
    while (current !== null) {
        freq.set(current.val, (freq.get(current.val) ?? 0) + 1);
        current = current.next;
    }

    current = head;
    let previous = new ListNode();
    const new_head = previous;
    while (current !== null) {
        if (freq.get(current.val) === 1) {
            previous.next = current;
            previous = current;
        }
        current = current.next;
    }
    previous.next = null;
    return new_head.next;
}
```
