## Problem  

Given an array `A` of `N` integers (which may be positive, negative or zero), find the length of the longest **contiguous** sub‑array whose elements sum to `0`.  
If no such sub‑array exists, output `0`.

**Input**  

```
N                     – number of elements (1 ≤ N ≤ 10⁵)
A1 A2 … AN           – N integers (|Ai| ≤ 10⁹)
```

**Output**  

A single integer – the maximum length of a sub‑array with sum `0`.

The solution must run in `O(N)` time and use at most `O(N)` extra memory.



## Examples  

| Input | Output |
|-------|--------|
| `6`<br>`1 2 -3 3 -1 2` | `4` |
| `5`<br>`1 2 3 4 5` | `0` |
| `8`<br>`0 0 0 0 0 0 0 0` | `8` |

*Explanation*  

* Example 1: the sub‑array `[1, 2, -3, 3]` (indices 1‑4) sums to 0 and its length 4 is maximal.  
* Example 2: no contiguous segment sums to 0, therefore the answer is 0.  
* Example 3: the whole array sums to 0, so the answer equals `N = 8`.



## Approach  

The sum of a sub‑array `A[l … r]` is `prefix[r] – prefix[l‑1]`, where `prefix[i]` is the sum of the first `i` elements (with `prefix[0] = 0`).  
The sub‑array sum equals 0 **iff** the two prefix sums at its borders are equal.

Therefore, while scanning the array we keep a hash‑map that stores for each encountered prefix sum the **first** index where it appeared.  
Whenever we see a prefix sum that we have already stored, the sub‑array from the stored index + 1 up to the current index has sum 0. Its length is `current_index – first_index`. We update the answer with the maximum of such lengths.

Steps  

1. Initialise `prefix = 0`, `max_len = 0`, and a dictionary `first_occurrence = {0: 0}` (prefix 0 occurs before the array starts).  
2. Iterate `i` from 1 to `N` (1‑based for clarity):  
   * Add `A[i‑1]` to `prefix`.  
   * If `prefix` is already in `first_occurrence`:  
        * Compute `len_sub = i - first_occurrence[prefix]`.  
        * Update `max_len = max(max_len, len_sub)`.  
   * Otherwise store `first_occurrence[prefix] = i`.  
3. After the loop, output `max_len`.

The dictionary guarantees constant‑time look‑ups, giving an overall linear algorithm.



## Solution
```python
#!/usr/bin/env python3
"""
Longest zero‑sum sub‑array
---------------------------------
Given an integer array, return the maximum length of a contiguous sub‑array
whose sum is exactly zero.
"""

import sys

def longest_zero_sum_subarray(arr):
    """
    Returns the length of the longest sub‑array with sum 0.
    """
    first_occurrence = {0: 0}          # prefix sum -> earliest index (1‑based)
    prefix = 0
    max_len = 0

    for i, val in enumerate(arr, start=1):   # i is 1‑based position
        prefix += val

        if prefix in first_occurrence:
            # sub‑array (first_occurrence[prefix] + 1) .. i has sum 0
            cur_len = i - first_occurrence[prefix]
            if cur_len > max_len:
                max_len = cur_len
        else:
            # store the first time we see this prefix sum
            first_occurrence[prefix] = i

    return max_len


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    a = list(map(int, data[1:1 + n]))
    print(longest_zero_sum_subarray(a))


if __name__ == "__main__":
    solve()
```

The program reads from standard input, computes the answer using the
`longest_zero_sum_subarray` function, and prints the result.



## Complexity  

- **Time:** `O(N)` – each array element is processed once, and all dictionary operations are average `O(1)`.  
- **Space:** `O(N)` – in the worst case all prefix sums are distinct, so the dictionary stores `N+1` entries.



## Key Insight  

A sub‑array sums to 0 exactly when its two bordering prefix sums are equal; tracking the first occurrence of each prefix sum lets us compute the longest such distance in linear time.