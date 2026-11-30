# [155. Min Stack](https://leetcode.com/problems/min-stack/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Hint

Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

Implement the `MinStack` class:

- `MinStack()` initializes the stack object.
- `void push(int value)` pushes the element `value` onto the stack.
- `void pop()` removes the element on the top of the stack.
- `int top()` gets the top element of the stack.
- `int getMin()` retrieves the minimum element in the stack.

You must implement a solution with `O(1)` time complexity for each function.

## Example 1:

**Input**

```text
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]
```

**Diagram** (stack tops are on the right)

```text
Operation   Value stack  Minimum stack  Result
MinStack()  []           []
push(-2)    [-2]         [-2]
push(0)     [-2, 0]      [-2, -2]
push(-3)    [-2, 0, -3]  [-2, -2, -3]
getMin()    [-2, 0, -3]  [-2, -2, -3]   -3
pop()       [-2, 0]      [-2, -2]
top()       [-2, 0]      [-2, -2]        0
getMin()    [-2, 0]      [-2, -2]       -2
```

**Output** [null,null,null,null,-3,null,0,-2]

**Explanation**

```java
MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin(); // return -3
minStack.pop();
minStack.top();    // return 0
minStack.getMin(); // return -2
```

## Constraints:

- `-231 <= val <= 231 - 1`
- Methods `pop`, `top` and `getMin` operations will always be called on **non-empty** stacks.
- At most `3 * 104` calls will be made to `push`, `pop`, `top`, and `getMin`.

## Solutions

### Python

```python
class MinStack:

    def __init__(self):
        self.stack = []
        self.min = []
        

    def push(self, value: int) -> None:
        self.stack.append(value)
        if self.min and self.min[-1] <= value :
            self.min.append(self.min[-1])
        else :
            self.min.append(value)
        

    def pop(self) -> None:
        self.stack.pop()
        self.min.pop()
        

    def top(self) -> int:
        return self.stack[-1]
        

    def getMin(self) -> int:
        return self.min[-1]
        


# Your MinStack object will be instantiated and called as such:
# obj = MinStack()
# obj.push(value)
# obj.pop()
# param_3 = obj.top()
# param_4 = obj.getMin()
```

### PHP

```php
class MinStack {
    private array $stack = [];
    private array $min = [];

    public function push(int $value): void {
        $this->stack[] = $value;
        $last = count($this->min) - 1;
        if ($last >= 0 && $this->min[$last] <= $value) {
            $this->min[] = $this->min[$last];
        } else {
            $this->min[] = $value;
        }
    }

    public function pop(): void {
        array_pop($this->stack);
        array_pop($this->min);
    }

    public function top(): int {
        return $this->stack[count($this->stack) - 1];
    }

    public function getMin(): int {
        return $this->min[count($this->min) - 1];
    }
}
```

### TypeScript

```typescript
class MinStack {
    private stack: number[] = [];
    private min: number[] = [];

    push(value: number): void {
        this.stack.push(value);
        const last = this.min.length - 1;
        if (last >= 0 && this.min[last] <= value) {
            this.min.push(this.min[last]);
        } else {
            this.min.push(value);
        }
    }

    pop(): void {
        this.stack.pop();
        this.min.pop();
    }

    top(): number {
        return this.stack[this.stack.length - 1];
    }

    getMin(): number {
        return this.min[this.min.length - 1];
    }
}
```
