# Custom Problem – README  

---  

## Problem  

Given an array `A` of `N` integers (which may be positive, negative or zero),  
determine the **maximum length** of a contiguous sub‑array whose sum is exactly **zero**.  

If no such sub‑array exists, output `0`.  

**Input**  

```
N                     # size of the array (1 ≤ N ≤ 10^5)
A1 A2 … AN           # N integers, each |Ai| ≤ 10^9
```

**Output**  

```
L                     # length of the longest zero‑sum sub‑array (0 ≤ L ≤ N)
```

The solution must run in `O(N)` time and use `O(N)` additional memory (or better).

---  

## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `6`<br>`1 2 -3 3 -1 2` | `4` | Sub‑array `[1,2,-3,3]` (indices 1‑4) sums to 0 and has length 4. |
| 2 | `5`<br>`4 -2 2 -4 6` | `4` | Sub‑array `[-2,2,-4,6]` (indices 2‑5) sums to 0, length 4. |
| 3 | `4`<br>`1 2 3 4` | `0` | No contiguous segment sums to 0. |

---  

## Approach  

The classic way to find zero‑sum sub‑arrays is to use **prefix sums**.  

1. **Prefix sum definition** – `pref[i]` = sum of the first `i` elements (`A[0] … A[i‑1]`).  
2. If two prefix sums are equal, the elements between those positions sum to 0, because the contribution of the common prefix cancels out.  
   *Formally, if `pref[l] == pref[r]` with `l < r`, then `A[l] + … + A[r‑1] = 0` and its length is `r‑l`.*  

So we only need to know, for each distinct prefix sum, the **earliest index** at which it appears. While scanning the array we:

* keep a dictionary `first_occurrence` mapping each prefix sum to its first index,
* compute the current prefix sum,
* if the sum has been seen before, compute the candidate length `i - first_occurrence[sum]` and keep the maximum,
* otherwise store the current index as the first occurrence.

We also treat the empty prefix (sum = 0 before any element) as occurring at index 0, which naturally handles sub‑arrays that start at the first element.

The algorithm proceeds in a single left‑to‑right pass, thus `O(N)` time.

---  

## Solution  

```python
# ------------------------------------------------------------
# Custom Problem – Longest Zero‑Sum Sub‑array
# ------------------------------------------------------------
# Author: OpenAI ChatGPT
# ------------------------------------------------------------

import sys

def longest_zero_sum_subarray(arr):
    """
    Returns the length of the longest contiguous sub‑array whose sum is zero.
    """
    # first_occurrence[sum] = earliest index where this prefix sum appears
    first_occurrence = {0: 0}          # prefix sum 0 before any element (index 0)
    max_len = 0
    cur_sum = 0

    # enumerate uses 1‑based index for prefix positions (makes length = i - first)
    for i, val in enumerate(arr, start=1):
        cur_sum += val

        if cur_sum in first_occurrence:
            # we have seen this sum before → zero‑sum sub‑array exists
            length = i - first_occurrence[cur_sum]
            if length > max_len:
                max_len = length
        else:
            # store the first time we see this prefix sum
            first_occurrence[cur_sum] = i

    return max_len


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    arr = list(map(int, data[1:1 + n]))
    ans = longest_zero_sum_subarray(arr)
    print(ans)


if __name__ == "__main__":
    solve()
```

*The program reads from standard input, computes the answer using the
`longest_zero_sum_subarray` helper, and prints the result.*

---  

## Complexity  

- **Time:** `O(N)` – each element is processed once, and dictionary operations are amortised `O(1)`.  
- **Space:** `O(N)` – in the worst case all prefix sums are distinct, so the dictionary stores `N+1` entries.

---  

## Key Insight  

A zero‑sum sub‑array exists exactly when two prefix sums are equal; tracking the earliest occurrence of each prefix sum lets us obtain the longest such sub‑array in linear time.