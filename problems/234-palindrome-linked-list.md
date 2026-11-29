# 234. Palindrome Linked List

Code  
Testcase  
Testcase  
Test Result  
Leet

Solved  
Easy  
Topics  
conpanies icon  
Companies

Given the head of a singly linked list, return `true` if it is a palindrome or `false` otherwise.

## Example 1:

**Input:** head = [1,2,2,1]

**Diagram**

```text
head -> 1 -> 2 -> 2 -> 1 -> null
```

**Output:** true

## Example 2:

**Input:** head = [1,2]

**Diagram**

```text
head -> 1 -> 2 -> null
```

**Output:** false

## Constraints:

- The number of nodes in the list is in the range `[1, 105]`.
- `0 <= Node.val <= 9`

**Follow up:** Could you do it in `O(n)` time and `O(1)` space?

## Solutions

### Python

```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def reverse(self, head: ListNode | None):
        previous = None 
        current = head 
        while current :
            next_node = current.next 
            current.next = previous 
            previous = current 
            current = next_node 
        return previous


    def isPalindrome(self, head: ListNode | None) -> bool:
        slow , fast = head , head 
        while fast and fast.next :
            slow = slow.next 
            fast = fast.next.next 
        left = head
        right = self.reverse(slow)
        while left and right :
            if left.val != right.val:
                return False 
            right = right.next
            left = left.next
        return True
```

### PHP

```php
class Solution {
    private function reverse(?ListNode $head): ?ListNode {
        $previous = null;
        $current = $head;
        while ($current !== null) {
            $next_node = $current->next;
            $current->next = $previous;
            $previous = $current;
            $current = $next_node;
        }
        return $previous;
    }

    public function isPalindrome(?ListNode $head): bool {
        $slow = $head;
        $fast = $head;
        while ($fast !== null && $fast->next !== null) {
            $slow = $slow->next;
            $fast = $fast->next->next;
        }

        $left = $head;
        $right = $this->reverse($slow);
        while ($left !== null && $right !== null) {
            if ($left->val !== $right->val) {
                return false;
            }
            $right = $right->next;
            $left = $left->next;
        }
        return true;
    }
}
```

### TypeScript

```typescript
function isPalindrome(head: ListNode | null): boolean {
    function reverse(head: ListNode | null): ListNode | null {
        let previous: ListNode | null = null;
        let current = head;
        while (current !== null) {
            const next_node = current.next;
            current.next = previous;
            previous = current;
            current = next_node;
        }
        return previous;
    }

    let slow = head;
    let fast = head;
    while (fast !== null && fast.next !== null) {
        slow = slow!.next;
        fast = fast.next.next;
    }

    let left = head;
    let right = reverse(slow);
    while (left !== null && right !== null) {
        if (left.val !== right.val) {
            return false;
        }
        right = right.next;
        left = left.next;
    }
    return true;
}
```
