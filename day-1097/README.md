## Problem  

Given an array `A` consisting only of the integers `0` and `1`, find the length of the longest **contiguous** sub‑array that contains an equal number of `0`s and `1`s.

* **Input** –  
  - The first line contains a single integer `N` ( `1 ≤ N ≤ 10⁶` ), the size of the array.  
  - The second line contains `N` space‑separated integers, each either `0` or `1`.

* **Output** –  
  Print a single integer: the maximum length of a sub‑array with the same count of `0`s and `1`s. If no such sub‑array exists, output `0`.

The solution must run in `O(N)` time and use `O(N)` additional memory (or better).

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `6`<br>`0 1 0 0 1 1` | `4` | Sub‑array `0 1 0 1` (indices 2‑5) has two `0`s and two `1`s. |
| `5`<br>`0 0 0 0 0` | `0` | No sub‑array contains both a `0` and a `1`. |
| `8`<br>`1 0 1 1 0 0 1 0` | `6` | Sub‑array `0 1 1 0 0 1` (indices 2‑7) has three `0`s and three `1`s. |

---

## Approach  

1. **Transform the problem** –  
   Replace every `0` with `-1`.  
   After this change, a sub‑array has an equal number of original `0`s and `1`s **iff** the sum of the transformed values in that sub‑array equals `0`.

2. **Prefix sums** –  
   Compute the running sum `pref[i]` = sum of the first `i` transformed elements (`pref[0] = 0`).  
   For any two indices `l < r`, the sum of the sub‑array `A[l … r‑1]` is `pref[r] - pref[l]`.  
   Therefore the sub‑array sum is `0` exactly when `pref[r] == pref[l]`.

3. **First occurrence map** –  
   While scanning the array, store in a hash map the **first** index where each prefix sum appears.  
   When the same prefix sum appears again at index `i`, the sub‑array from the first occurrence `first[sum]` up to `i‑1` has sum `0`.  
   Its length is `i - first[sum]`. Keep the maximum of those lengths.

4. **Algorithm steps**  

   * Initialise `first_occurrence = {0: 0}` (sum `0` occurs before the array starts).  
   * `curr_sum = 0`, `max_len = 0`.  
   * For each element `x` at position `i` (1‑based for convenience):  
     * `val = -1 if x == 0 else 1`.  
     * `curr_sum += val`.  
     * If `curr_sum` has been seen before, update `max_len = max(max_len, i - first_occurrence[curr_sum])`.  
     * Otherwise store `first_occurrence[curr_sum] = i`.  

   The scan is linear, and the hash map gives O(1) average look‑ups.

---

## Solution  
```python
# -------------------------------------------------------------
# Longest sub‑array with equal number of 0's and 1's
# -------------------------------------------------------------
# Input format:
#   N
#   a1 a2 ... aN   (each ai is 0 or 1)
# Output:
#   length of the longest contiguous sub‑array with equal 0's and 1's
# -------------------------------------------------------------

import sys

def longest_balanced_subarray(arr):
    """
    Returns the maximum length of a contiguous sub‑array that contains
    the same number of 0's and 1's.
    """
    # map: prefix_sum -> earliest index where this sum was seen
    first_occurrence = {0: 0}          # sum 0 appears before the first element
    curr_sum = 0
    max_len = 0

    # Enumerate positions starting from 1 for easier length calculation
    for i, x in enumerate(arr, start=1):
        # transform: 0 -> -1, 1 -> +1
        curr_sum += -1 if x == 0 else 1

        if curr_sum in first_occurrence:
            # we have seen this sum before → sub‑array (first+1 … i) has sum 0
            length = i - first_occurrence[curr_sum]
            if length > max_len:
                max_len = length
        else:
            # store the first index where this sum occurs
            first_occurrence[curr_sum] = i

    return max_len

def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    # Guard against malformed input
    arr = list(map(int, data[1:1 + n]))
    # Compute answer
    ans = longest_balanced_subarray(arr)
    print(ans)

if __name__ == "__main__":
    main()
```

---

## Complexity  

- **Time:** `O(N)` – each array element is processed once, and all hash‑map operations are average `O(1)`.  
- **Space:** `O(N)` – in the worst case we store a distinct prefix sum for every position (the map size grows linearly with `N`).

---

## Key Insight  

By converting `0` to `-1`, the problem becomes “find the longest sub‑array with sum 0”, which can be solved in linear time using prefix sums and a hash map of first occurrences.