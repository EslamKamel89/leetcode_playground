# [133. Clone Graph](https://leetcode.com/problems/clone-graph/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given a reference of a node in a [**connected**](https://en.wikipedia.org/wiki/Connectivity_\(graph_theory\)#Connected_graph) undirected graph.

Return a [**deep copy**](https://en.wikipedia.org/wiki/Object_copying#Deep_copy) (clone) of the graph.

Each node in the graph contains a value (`int`) and a list (`List[Node]`) of its neighbors.

```java
class Node {
    public int val;
    public List<Node> neighbors;
}
```

## Test case format:

For simplicity, each node's value is the same as the node's index (1-indexed). For example, the first node with `val == 1`, the second node with `val == 2`, and so on. The graph is represented in the test case using an adjacency list.

**An adjacency list** is a collection of unordered **lists** used to represent a finite graph. Each list describes the set of neighbors of a node in the graph.

The given node will always be the first node with `val = 1`. You must return the **copy of the given node** as a reference to the cloned graph.

## Example 1:

[image](https://assets.leetcode.com/uploads/2019/11/04/133_clone_graph_question.png)

**Input:** adjList = [[2,4],[1,3],[2,4],[1,3]]

**Diagram**

```text
1 --- 2
|     |
4 --- 3
```

**Output:** [[2,4],[1,3],[2,4],[1,3]]

**Explanation:** There are 4 nodes in the graph. 1st node (val = 1)'s neighbors are 2nd node (val = 2) and 4th node (val = 4). 2nd node (val = 2)'s neighbors are 1st node (val = 1) and 3rd node (val = 3). 3rd node (val = 3)'s neighbors are 2nd node (val = 2) and 4th node (val = 4). 4th node (val = 4)'s neighbors are 1st node (val = 1) and 3rd node (val = 3).

## Example 2:

[image](https://assets.leetcode.com/uploads/2020/01/07/graph.png)

**Input:** adjList = [[]]

**Diagram**

```text
1
```

**Output:** [[]]

**Explanation:** Note that the input contains one empty list. The graph consists of only one node with val = 1 and it does not have any neighbors.

## Example 3:

**Input:** adjList = []

**Diagram**

```text
No nodes
```

**Output:** []

**Explanation:** This an empty graph, it does not have any nodes.

## Constraints:

- The number of nodes in the graph is in the range `[0, 100]`.
- `1 <= Node.val <= 100`
- `Node.val` is unique for each node.
- There are no repeated edges and no self-loops in the graph.
- The Graph is connected and all nodes can be visited starting from the given node.

## Solutions

### Python

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""

from typing import Optional
class Solution:
    def cloneGraph(self, node: Optional['Node']) -> Optional['Node']:
        if not node: return None 
        visited = set()
        visited.add(node)
        stack = [node]
        old_to_new = {}
        while stack :
            nd = stack.pop()
            old_to_new[nd] = Node(nd.val)
            for nei in nd.neighbors :
                if nei not in visited :
                    stack.append(nei)
                    visited.add(nei)
        for old , nw in old_to_new.items():
            for old_ne in old.neighbors:
                nw.neighbors.append(old_to_new[old_ne])
        return old_to_new[node]

        
```

### PHP

```php
class Solution {
    public function cloneGraph(?Node $node): ?Node {
        if ($node === null) {
            return null;
        }

        $visited = new SplObjectStorage();
        $visited->attach($node);
        $stack = [$node];
        $old_to_new = new SplObjectStorage();
        while ($stack !== []) {
            $nd = array_pop($stack);
            $old_to_new[$nd] = new Node($nd->val, []);
            foreach ($nd->neighbors as $nei) {
                if (!isset($visited[$nei])) {
                    $stack[] = $nei;
                    $visited->attach($nei);
                }
            }
        }
        foreach ($old_to_new as $old) {
            $nw = $old_to_new[$old];
            foreach ($old->neighbors as $old_ne) {
                $nw->neighbors[] = $old_to_new[$old_ne];
            }
        }
        return $old_to_new[$node];
    }
}
```

### TypeScript

```typescript
function cloneGraph(node: Node | null): Node | null {
    if (node === null) {
        return null;
    }

    const visited = new Set<Node>([node]);
    const stack = [node];
    const old_to_new = new Map<Node, Node>();
    while (stack.length > 0) {
        const nd = stack.pop()!;
        old_to_new.set(nd, new Node(nd.val, []));
        for (const nei of nd.neighbors) {
            if (!visited.has(nei)) {
                stack.push(nei);
                visited.add(nei);
            }
        }
    }
    for (const [old, nw] of old_to_new) {
        for (const old_ne of old.neighbors) {
            nw.neighbors.push(old_to_new.get(old_ne)!);
        }
    }
    return old_to_new.get(node)!;
}
```
