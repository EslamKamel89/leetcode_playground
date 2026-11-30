# 443. String Compression

Solved  
Medium  
Topics  
conpanies icon  
Companies  
Hint

Given an array of characters `chars`, compress it using the following algorithm:

Begin with an empty string `s`. For each group of consecutive repeating characters in `chars`:

- If the group's length is 1, append the character to `s`.
- Otherwise, append the character followed by the group's length.

The compressed string `s` should not be returned separately, but instead, be stored in the input character array `chars`. Note that group lengths that are 10 or longer will be split into multiple characters in `chars`.

After you are done modifying the input array, return the new length of the array.

You must write an algorithm that uses only constant extra space.

**Note:** The characters in the array beyond the returned length do not matter and should be ignored.

## Example 1:

**Input:** chars = ["a","a","b","b","c","c","c"]

**Output:** 6

**Explanation:** The groups are "aa", "bb", and "ccc". This compresses to "a2b2c3".  
After modifying the input array in-place, the first 6 characters of chars should be ["a","2","b","2","c","3"].

## Example 2:

**Input:** chars = ["a"]

**Output:** 1

**Explanation:** The only group is "a", which remains uncompressed since it is a single character.  
After modifying the input array in-place, the first character of chars should be ["a"].

## Example 3:

**Input:** chars = ["a","b","b","b","b","b","b","b","b","b","b","b","b"]

**Output:** 4

**Explanation:** The groups are "a" and "bbbbbbbbbbbb". This compresses to "ab12".  
After modifying the input array in-place, the first 4 characters of chars should be ["a","b","1","2"].

## Constraints:

- `1 <= chars.length <= 2000`
- `chars[i]` is a lowercase English letter, uppercase English letter, digit, or symbol.

## Solutions

### Python

```python
class Solution:
    def compress(self, chars: list[str]) -> int:
        write , read , n = 0  , 0 , len(chars)
        while read < n :
            group = read 
            while group < n and chars[group] == chars[read] :
                group += 1
            chars[write] = chars[read]
            write += 1
            count = group - read
            if count > 1 :
                strs = list(str(count))
                for s in strs :
                    chars[write] = s
                    write += 1
            read = group 
        return write
```

### PHP

```php
class Solution {
    public function compress(array &$chars): int {
        $write = 0;
        $read = 0;
        $n = count($chars);
        while ($read < $n) {
            $group = $read;
            while ($group < $n && $chars[$group] === $chars[$read]) {
                $group++;
            }
            $chars[$write] = $chars[$read];
            $write++;
            $count = $group - $read;
            if ($count > 1) {
                $strs = str_split((string) $count);
                foreach ($strs as $s) {
                    $chars[$write] = $s;
                    $write++;
                }
            }
            $read = $group;
        }
        return $write;
    }
}
```

### TypeScript

```typescript
function compress(chars: string[]): number {
    let write = 0;
    let read = 0;
    const n = chars.length;
    while (read < n) {
        let group = read;
        while (group < n && chars[group] === chars[read]) {
            group++;
        }
        chars[write] = chars[read];
        write++;
        const count = group - read;
        if (count > 1) {
            const strs = String(count);
            for (const s of strs) {
                chars[write] = s;
                write++;
            }
        }
        read = group;
    }
    return write;
}
```
