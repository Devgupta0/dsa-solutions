## Problem  

Given an array `A` of `N` integers (the integers may be positive, negative or zero), find the length of the longest **contiguous** sub‑array whose elements sum to zero.  
If no such sub‑array exists, output `0`.

*Input*  
- The first line contains a single integer `N` (`1 ≤ N ≤ 10⁵`) – the size of the array.  
- The second line contains `N` space‑separated integers `A[i]` (`|A[i]| ≤ 10⁹`).  

*Output*  
- A single integer – the maximum length of a zero‑sum contiguous sub‑array.

The algorithm must run efficiently for the maximal constraints.



## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `6`<br>`1 2 -3 3 -1 2` | `3` | Sub‑array `[1, 2, -3]` (indices 0‑2) sums to 0 and has length 3. No longer zero‑sum sub‑array exists. |
| 2 | `5`<br>`4 -2 -2 4 0` | `5` | The whole array sums to 0, so the answer is `5`. |
| 3 | `4`<br>`1 2 3 4` | `0` | No contiguous sub‑array has sum 0. |



## Approach  

The classic way to detect a zero‑sum sub‑array in linear time is to use **prefix sums**.

1. **Prefix sum definition** – `pref[i]` is the sum of the first `i` elements (`A[0] … A[i‑1]`).  
   - `pref[0] = 0` (empty prefix).  
2. If two prefix sums are equal, i.e. `pref[l] == pref[r]` with `l < r`, then the sum of the elements between `l` and `r‑1` is zero.  
3. While scanning the array once, store for each distinct prefix sum the **first index** where it appears in a hash map.  
4. When we encounter a prefix sum that has been seen before, the distance between the current index and the stored first index gives the length of a zero‑sum sub‑array. Keep the maximum of those lengths.  
5. Also store the current index for prefix sum `0` (the empty prefix) – this automatically handles sub‑arrays that start at index 0.

The algorithm therefore needs only one pass over the array and constant‑time map operations.



### Step‑by‑step  

1. Initialise a dictionary `first_occurrence = {0: 0}` (prefix sum 0 occurs before the array starts).  
2. Set `pref = 0` and `best = 0`.  
3. For each element `A[i]` (1‑based index `i = 1 … N`):  
   a. `pref += A[i‑1]`.  
   b. If `pref` has been seen before (`pref in first_occurrence`):  
      - Compute candidate length `i - first_occurrence[pref]`.  
      - Update `best = max(best, candidate)`.  
   c. Else store `first_occurrence[pref] = i`.  
4. After the loop, output `best`.



## Solution  
```python
# -------------------------------------------------------------
#  Zero‑Sum Sub‑array – longest length
#  -------------------------------------------------------------
#  The solution follows the prefix‑sum + hashmap approach described
#  in the README. It runs in O(N) time and O(N) auxiliary space.
# -------------------------------------------------------------

import sys

def longest_zero_sum_subarray(arr):
    """
    Returns the length of the longest contiguous sub‑array whose sum is zero.
    """
    # prefix sum -> first index where this sum occurs (1‑based)
    first_occurrence = {0: 0}
    prefix = 0          # current prefix sum
    best = 0            # answer to be returned

    # iterate using 1‑based index for easier length calculation
    for i, val in enumerate(arr, start=1):
        prefix += val

        if prefix in first_occurrence:
            # sub‑array (first_occurrence[prefix] .. i‑1) sums to zero
            length = i - first_occurrence[prefix]
            if length > best:
                best = length
        else:
            # remember the earliest position of this prefix sum
            first_occurrence[prefix] = i

    return best


def main() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    arr = list(map(int, data[1:1 + n]))
    print(longest_zero_sum_subarray(arr))


if __name__ == "__main__":
    main()
```

*The program reads from standard input, computes the answer, and prints it.*  



## Complexity  

- **Time:** `O(N)` – each element is processed once, and dictionary look‑ups/inserts are O(1) on average.  
- **Space:** `O(N)` – in the worst case all prefix sums are distinct, so the hash map stores `N+1` entries.



## Key Insight  

A zero‑sum sub‑array exists exactly when two prefix sums are equal; tracking the earliest index of every prefix sum lets us obtain the longest such sub‑array in linear time.