# [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/)

Solvedsvg

Medium

Topics

[conpanies icon](https://leetcode.com/_next/static/media/companies.15-8a9yprs6tk.svg)Companies

Given an array of strings `strs`, group the anagrams together. You can return the answer in **any order**.

## Example 1:

**Input:** strs = ["eat","tea","tan","ate","nat","bat"]

**Output:** [["bat"],["nat","tan"],["ate","eat","tea"]]

**Explanation:**

- There is no string in strs that can be rearranged to form `"bat"`.
- The strings `"nat"` and `"tan"` are anagrams as they can be rearranged to form each other.
- The strings `"ate"`, `"eat"`, and `"tea"` are anagrams as they can be rearranged to form each other.

## Example 2:

**Input:** strs = [""]

**Output:** [[""]]

## Example 3:

**Input:** strs = ["a"]

**Output:** [["a"]]

## Constraints:

- `1 <= strs.length <= 104`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

## Solutions

### Python

```python
class Solution:
    def groupAnagrams(
        self,
        strs: list[str],
    ) -> list[list[str]]:
        hash = defaultdict(list)
        for s in strs:
            hash["".join(sorted(list(s)))].append(s)
        return list(hash.values())
```

### PHP

```php
class Solution {
    public function groupAnagrams(array $strs): array {
        $hash = [];
        foreach ($strs as $s) {
            $chars = str_split($s);
            sort($chars, SORT_STRING);
            $key = implode('', $chars);
            $hash[$key][] = $s;
        }
        return array_values($hash);
    }
}
```

### TypeScript

```typescript
function groupAnagrams(strs: string[]): string[][] {
    const hash = new Map<string, string[]>();
    for (const s of strs) {
        const key = s.split("").sort().join("");
        if (!hash.has(key)) {
            hash.set(key, []);
        }
        hash.get(key)!.push(s);
    }
    return Array.from(hash.values());
}
```
