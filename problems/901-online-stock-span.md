# [901. Online Stock Span](https://leetcode.com/problems/online-stock-span/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Design an algorithm that collects daily price quotes for some stock and returns **the span** of that stock's price for the current day.

The **span** of the stock's price in one day is the maximum number of consecutive days (starting from that day and going backward) for which the stock price was less than or equal to the price of that day.

- For example, if the prices of the stock in the last four days are `[7,2,1,2]` and the price of the stock today is 2, then the span of today is 4 because starting from today, the price of the stock was less than or equal to 2 for 4 consecutive days.
- Also, if the prices of the stock in the last four days is `[7,34,1,2]` and the price of the stock today is `8`, then the span of today is `3` because starting from today, the price of the stock was less than or equal `8` for `3` consecutive days.

Implement the `StockSpanner` class:

- `StockSpanner()` Initializes the object of the class.
- `int next(int price)` Returns the **span** of the stock's price given that today's price is `price`.

## Example 1:

**Input**

```text
["StockSpanner", "next", "next", "next", "next", "next", "next", "next"]
[[], [100], [80], [60], [70], [60], [75], [85]]
```

**Diagram** (day numbering starts at 1)

```text
Day              1    2    3    4    5    6    7
Price          100   80   60   70   60   75   85
Span             1    1    1    2    1    4    6
Days in span     1    2    3  3-4    5  3-6  2-7
```

**Output** [null, 1, 1, 1, 2, 1, 4, 6]

**Explanation**

```java
StockSpanner stockSpanner = new StockSpanner();
stockSpanner.next(100); // return 1
stockSpanner.next(80);  // return 1
stockSpanner.next(60);  // return 1
stockSpanner.next(70);  // return 2
stockSpanner.next(60);  // return 1
stockSpanner.next(75);  // return 4, because the last 4 prices (including today's price of 75) were less than or equal to today's price.
stockSpanner.next(85);  // return 6
```

## Constraints:

- `1 <= price <= 105`
- At most `104` calls will be made to `next`.

## Solutions

### Python

```python
class StockSpanner:

    def __init__(self):
        self.stack = []  # [(price , span)]

    def next(self, price: int) -> int:
        span = 1
        while self.stack and self.stack[-1][0] <= price:
            _, s = self.stack.pop()
            span += s
        self.stack.append((price, span))
        return span


# Your StockSpanner object will be instantiated and called as such:
# obj = StockSpanner()
# param_1 = obj.next(price)
```

### PHP

```php
class StockSpanner {
    private array $stack = []; // [price, span] pairs

    public function next(int $price): int {
        $span = 1;
        while ($this->stack !== [] && $this->stack[count($this->stack) - 1][0] <= $price) {
            [, $s] = array_pop($this->stack);
            $span += $s;
        }
        $this->stack[] = [$price, $span];
        return $span;
    }
}
```

### TypeScript

```typescript
class StockSpanner {
    private stack: [number, number][] = []; // [price, span] pairs

    next(price: number): number {
        let span = 1;
        while (this.stack.length > 0 && this.stack[this.stack.length - 1][0] <= price) {
            const [, s] = this.stack.pop()!;
            span += s;
        }
        this.stack.push([price, span]);
        return span;
    }
}
```
