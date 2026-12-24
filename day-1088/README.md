## Problem  

Given an array `A` of `N` integers and an integer `K`, you may delete **at most one** element from the array.  
After the optional deletion, you must choose a (non‑empty) contiguous sub‑array and compute its sum.  

Return the **maximum possible sum** of such a sub‑array.

* `1 ≤ N ≤ 10⁵`  
* `-10⁹ ≤ A[i] ≤ 10⁹`  
* `0 ≤ K ≤ 1` (the value is fixed to 1, it only indicates that at most one deletion is allowed)

The answer fits in a 64‑bit signed integer.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `A = [1, -2, 0, 3]` | `4` | Delete `-2`. The remaining sub‑array `[1,0,3]` sums to `4`. |
| `A = [1, -2, -2, 3]` | `3` | Deleting any element does not improve the best sub‑array, which is `[3]`. |
| `A = [-1, -2, -3]` | `-1` | No deletion helps; the maximum sum is the largest (least negative) element `-1`. |



## Approach  

The problem is a slight variation of the classic *maximum sub‑array sum* (Kadane’s algorithm).  
We have two states for each position `i`:

1. **No deletion used yet** – the best sum of a sub‑array ending at `i` that has not deleted any element.  
2. **Deletion already used** – the best sum of a sub‑array ending at `i` where exactly one element (somewhere before or at `i`) has been removed.

We can compute both states in a single left‑to‑right pass:

* `dp0[i]` – maximum sum of a sub‑array ending at `i` **without** deletion.  
  `dp0[i] = max(dp0[i‑1] + A[i], A[i])`  (standard Kadane transition).

* `dp1[i]` – maximum sum of a sub‑array ending at `i` **with** one deletion already performed.  
  Two possibilities lead to `dp1[i]`  
  - Delete the current element `A[i]`. Then the sub‑array ending at `i` is actually the best *without* deletion that ended at `i‑1`: `dp0[i‑1]`.  
  - Keep `A[i]` and extend a sub‑array that has already used its deletion: `dp1[i‑1] + A[i]`.  

  Hence: `dp1[i] = max(dp0[i‑1], dp1[i‑1] + A[i])`.

During the scan we keep the global maximum among all `dp0[i]` and `dp1[i]`.  
The answer is that global maximum.

The algorithm runs in O(N) time and O(1) extra space (we only need the previous values of `dp0` and `dp1`).  



## Solution  

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
Maximum sub‑array sum with at most one deletion.

The implementation follows the approach described in the README.
"""

import sys

def max_subarray_one_deletion(arr):
    """
    Returns the maximum possible sum of a contiguous sub‑array after
    optionally deleting at most one element.
    """
    # Initialise with the first element.
    dp0 = arr[0]          # no deletion used yet
    dp1 = float('-inf')   # deletion already used – impossible at i = 0
    best = dp0            # best answer seen so far

    for i in range(1, len(arr)):
        x = arr[i]

        # New dp0: either extend previous sub‑array or start fresh at x
        new_dp0 = max(dp0 + x, x)

        # New dp1: either delete current x (take dp0 from previous step)
        #          or extend a sub‑array that already used its deletion
        new_dp1 = max(dp0, dp1 + x)

        dp0, dp1 = new_dp0, new_dp1

        best = max(best, dp0, dp1)

    return best

def solve() -> None:
    """
    Reads input from stdin.
    Expected format:
        N
        A1 A2 ... AN
    Prints the answer.
    """
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    a = list(map(int, data[1:1 + n]))
    print(max_subarray_one_deletion(a))

if __name__ == "__main__":
    solve()
```

**Explanation of the code**

* `max_subarray_one_deletion` implements the O(N) DP described above.
* `dp0` stores the best sum ending at the current index without deletion.
* `dp1` stores the best sum ending at the current index with one deletion already performed.
* `best` keeps the overall maximum seen so far.
* The `solve` function handles the standard input format used in most contest judges.



## Complexity  

- **Time:** `O(N)` – each array element is processed once with a constant amount of work.  
- **Space:** `O(1)` – only a handful of scalar variables (`dp0`, `dp1`, `best`) are kept, independent of `N`.



## Key Insight  

Maintain two Kadane‑style DP states – one with no deletion and one with a deletion already used – and update them in a single pass.