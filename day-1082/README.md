# README

## Problem
Given an array `A` of `N` integers and an integer `K (K > 0)`, find the **maximum length** of a **contiguous sub‑array** whose sum is divisible by `K`.  
If no such sub‑array exists, output `0`.

**Input format**

```
N K
A1 A2 … AN
```

* `1 ≤ N ≤ 10^5`
* `1 ≤ K ≤ 10^5`
* `|Ai| ≤ 10^9`

**Output format**

```
L
```

`L` – the length of the longest sub‑array whose sum % K == 0.

---

## Examples
| Input | Output | Explanation |
|-------|--------|-------------|
| `5 3`<br>`1 2 3 4 1` | `2` | Sub‑array `[1,2]` (or `[2,1]`) sums to `3`, which is divisible by `3`. No longer sub‑array satisfies the condition. |
| `6 5`<br>`3 1 4 1 5 9` | `3` | Sub‑array `[4,1,5]` sums to `10`, divisible by `5`. Its length `3` is maximal. |
| `3 7`<br>`7 14 21` | `3` | The whole array sums to `42`, divisible by `7`. Hence the answer is `3`. |

---

## Approach
The problem is a classic application of **prefix sums modulo K**.

1. **Prefix sum** `pref[i]` = sum of the first `i` elements (`pref[0] = 0`).  
2. Compute `rem[i] = pref[i] % K`.  
   *If two prefix sums have the same remainder, the sub‑array between them has sum divisible by `K`* because  
   `pref[j] - pref[i]` is a multiple of `K` ⇔ `rem[j] == rem[i]`.

3. While scanning the array once:
   * Keep a dictionary `first_occurrence` that stores, for each remainder, the **earliest index** where it appeared.
   * For the current index `i` and remainder `r = rem[i]`:
     * If `r` has been seen before at index `prev`, a sub‑array `prev … i‑1` is divisible by `K`.  
       Update the answer with `i - prev`.
     * If `r` has **not** been seen, store `first_occurrence[r] = i`.
   * Remainder `0` is special: a prefix itself (`0 … i‑1`) is divisible, so treat it as if it appeared at index `0`.

4. After the single pass, the stored maximum length is the answer.

The algorithm needs only one linear scan and constant‑time dictionary operations.

---

## Solution
```python
#!/usr/bin/env python3
"""
Longest sub‑array with sum divisible by K
"""

import sys

def longest_divisible_subarray(arr, k):
    """
    Returns the maximum length of a contiguous sub‑array whose sum % k == 0.
    """
    # remainder -> earliest index where this remainder appeared
    first_occurrence = {0: 0}          # prefix sum 0 at index 0
    max_len = 0
    prefix = 0

    for idx, val in enumerate(arr, 1):   # 1‑based index for easier length calculation
        prefix += val
        rem = prefix % k
        # Python's % can be negative; adjust to [0, k-1]
        if rem < 0:
            rem += k

        if rem in first_occurrence:
            # sub‑array from first_occurrence[rem] to idx-1 (inclusive) works
            length = idx - first_occurrence[rem]
            if length > max_len:
                max_len = length
        else:
            # store the first time we see this remainder
            first_occurrence[rem] = idx

    return max_len


def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    k = int(data[1])
    arr = list(map(int, data[2:2 + n]))
    print(longest_divisible_subarray(arr, k))


if __name__ == "__main__":
    main()
```

*The script reads from standard input, computes the answer using the described method, and prints the result.*

---

## Complexity
- **Time:** `O(N)` – each element is processed once, and dictionary look‑ups/inserts are `O(1)` on average.
- **Space:** `O(min(N, K))` – at most one entry per distinct remainder (`0 … K‑1`). In the worst case this is `O(K)`.

---

## Key Insight
Two prefix sums with the same remainder modulo `K` enclose a sub‑array whose sum is a multiple of `K`; tracking the earliest occurrence of each remainder yields the longest such sub‑array in linear time.