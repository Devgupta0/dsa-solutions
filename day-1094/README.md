## Problem  

You are given an array `A` of `N` integers (positive, negative or zero).  
You may delete **at most one** element from the array (deleting none is also allowed).  
After the optional deletion, you must choose a **contiguous subarray** of the remaining elements and compute its sum.

Return the **maximum possible sum** of such a subarray.

Formally, choose an index `del` where `del ∈ {0,…,N‑1}` or choose no deletion.  
Let `B` be the array `A` with element `A[del]` removed (if a deletion is performed).  
Pick any non‑empty contiguous segment of `B` and maximize its sum.

**Input**  
- The first line contains a single integer `N` ( 1 ≤ `N` ≤ 10⁵ ).  
- The second line contains `N` space‑separated integers `A[i]` ( ‑10⁹ ≤ `A[i]` ≤ 10⁹ ).

**Output**  
- A single integer: the maximum subarray sum obtainable after deleting at most one element.

**Constraints**  
- The answer always fits into a 64‑bit signed integer.

---

## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5`<br>`1 -2 0 3 -1` | `4` | Delete `-2`; the best subarray is `[1,0,3]` with sum 4. |
| 2 | `4`<br>`-1 -2 -3 -4` | `-1` | Deleting any element still leaves only negatives; the best we can do is pick `-1`. |
| 3 | `7`<br>`2 1 -5 4 3 -2 6` | `13` | Delete `-5`; the subarray `[4,3,-2,6]` sums to 11, but better is `[2,1,4,3, -2,6]` after deletion giving 13. |

---

## Approach  

The problem is a slight extension of the classic **Maximum Subarray (Kadane)** problem.  
We need two pieces of information for each position `i`:

1. **`no_del[i]`** – maximum subarray sum ending at `i` **without** having deleted any element yet.  
   This is exactly Kadane’s recurrence: `no_del[i] = max(A[i], no_del[i‑1] + A[i])`.

2. **`one_del[i]`** – maximum subarray sum ending at `i` **with exactly one deletion already performed** somewhere before (or at) `i`.  
   Two possibilities produce this state:  
   * Delete the current element `A[i]` → we keep the best `no_del` ending at `i‑1`.  
   * Keep `A[i]` and extend a subarray that has already used its deletion → `one_del[i‑1] + A[i]`.  
   Hence: `one_del[i] = max(no_del[i‑1], one_del[i‑1] + A[i])`.

The answer is the maximum value among all `no_del[i]` and `one_del[i]`.  
We also have to consider the case where we never delete any element (the classic Kadane answer), which is already covered by `no_del`.

We can compute these values in a single left‑to‑right pass, keeping only the previous values, thus using O(1) extra memory.

---

## Solution  

```python
#!/usr/bin/env python3
"""
Maximum Subarray Sum with At Most One Deletion
----------------------------------------------

Given an integer array, return the maximum possible sum of a non‑empty
contiguous subarray after deleting at most one element.

The algorithm keeps two DP states while scanning the array once:
  * no_del  – best subarray sum ending at the current position with no deletion.
  * one_del – best subarray sum ending at the current position with one deletion
              already performed somewhere before (or at the current element).

Both states are updated using Kadane‑like recurrences.
The overall answer is the maximum value observed in either state.
"""

import sys

def max_subarray_one_deletion(arr):
    """
    Returns the maximum subarray sum after deleting at most one element.
    """
    # Initialise with the first element.
    no_del = arr[0]               # no deletion used yet
    one_del = float('-inf')       # impossible to have used deletion before first element
    best = arr[0]                 # global answer

    for i in range(1, len(arr)):
        x = arr[i]

        # If we delete the current element, the best we can have is the previous
        # no_del value (i.e., we keep the subarray ending at i‑1 unchanged).
        # Otherwise we extend a subarray that already used its deletion.
        new_one_del = max(no_del, one_del + x)

        # Classic Kadane step for the case without any deletion.
        new_no_del = max(x, no_del + x)

        # Update global answer with both possibilities.
        best = max(best, new_no_del, new_one_del)

        # Move to next position.
        no_del, one_del = new_no_del, new_one_del

    return best

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    a = list(map(int, data[1:1 + n]))
    print(max_subarray_one_deletion(a))

if __name__ == "__main__":
    solve()
```

The program follows the described DP, runs in linear time and uses only constant extra space.

---

## Complexity  

- **Time:** `O(N)` – each element is processed once with a constant amount of work.  
- **Space:** `O(1)` – only a handful of scalar variables (`no_del`, `one_del`, `best`) are stored irrespective of `N`.

---

## Key Insight  

Maintain two running Kadane values: one for subarrays that haven’t used a deletion yet and one for those that already have, allowing the optimal answer to be found in a single linear pass.