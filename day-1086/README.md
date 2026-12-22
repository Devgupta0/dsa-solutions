## Problem  
Given an array `A` of `N` integers (positive, negative or zero), find the length of the longest **contiguous** sub‑array whose sum is exactly `0`.  
If no such sub‑array exists, output `0`.

**Input**  
- The first line contains a single integer `N` — the size of the array (`1 ≤ N ≤ 10^5`).  
- The second line contains `N` space‑separated integers `A[i]` (`|A[i]| ≤ 10^9`).

**Output**  
- A single integer — the maximum length of a sub‑array with sum `0`.  

**Constraints** are chosen so that an `O(N)` solution is required.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `6`<br>`1 2 -3 3 -1 2` | `3` | Sub‑array `[1,2,-3]` (indices 1‑3) sums to 0, length 3. |
| `5`<br>`4 -1 2 -3 1` | `4` | Sub‑array `[-1,2,-3,1]` (indices 2‑5) sums to 0, length 4. |
| `4`<br>`1 2 3 4` | `0` | No sub‑array sums to 0. |

---

## Approach  
The problem reduces to finding two positions `i < j` such that the sum of elements `A[i … j]` is `0`.  
Let `prefix[k]` be the sum of the first `k` elements (`prefix[0] = 0`).  
The sum of the sub‑array `A[i … j]` equals `prefix[j] - prefix[i-1]`.  
Thus the sub‑array sum is `0` **iff** `prefix[j] == prefix[i-1]`.  

So we only need the farthest pair of equal prefix sums. While scanning the array once:

1. Keep a running prefix sum `cur`.  
2. Store in a dictionary the **first** index where each prefix sum appears.  
3. For each new `cur`, if it has been seen before at index `first`, the sub‑array from `first+1` to current index has sum 0.  
4. Update the answer with `current_index - first`.  

Because we store only the earliest occurrence, the distance to the current index is maximised, giving the longest possible sub‑array ending at the current position.

The algorithm is linear: one pass over the array, `O(1)` work per element.

---

## Solution  
```python
# full working Python solution with comments
import sys

def longest_zero_sum_subarray(arr):
    """
    Returns the length of the longest contiguous sub‑array whose sum is zero.
    """
    # map: prefix_sum -> earliest index where this sum occurs
    first_occurrence = {0: -1}          # prefix sum 0 before the array starts
    cur_sum = 0
    best_len = 0

    for idx, val in enumerate(arr):
        cur_sum += val

        if cur_sum in first_occurrence:
            # sub‑array (first_occurrence[cur_sum] + 1) .. idx sums to 0
            length = idx - first_occurrence[cur_sum]
            if length > best_len:
                best_len = length
        else:
            # store only the first occurrence to maximise future lengths
            first_occurrence[cur_sum] = idx

    return best_len


def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    arr = list(map(int, data[1:1 + n]))
    print(longest_zero_sum_subarray(arr))


if __name__ == "__main__":
    main()
```

---

## Complexity  
- **Time:** `O(N)` — each element is processed once, and dictionary operations are average `O(1)`.  
- **Space:** `O(N)` in the worst case for the dictionary storing up to `N+1` distinct prefix sums.

---

## Key Insight  
A sub‑array sums to zero exactly when two equal prefix sums appear; keeping the earliest occurrence of each prefix sum lets us compute the longest such distance in a single linear scan.