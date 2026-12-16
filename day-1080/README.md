## Problem  

You are given an array `A` of `N` positive integers and an integer `K`.  
Find the maximum possible length of a **contiguous** sub‑array whose sum does not exceed `K`.

* `1 ≤ N ≤ 2·10⁵`
* `1 ≤ A[i] ≤ 10⁹`
* `1 ≤ K ≤ 10¹⁵`

If no sub‑array satisfies the condition, the answer is `0`.



--------------------------------------------------------------------

## Examples  

| N | K | A (space‑separated) | Output | Explanation |
|---|---|----------------------|--------|-------------|
| 5 | 7 | 2 1 3 4 2 | 3 | Sub‑array `[2,1,3]` has sum `6 ≤ 7` and length `3`. No longer sub‑array fits. |
| 4 | 5 | 5 5 5 5 | 1 | Each single element equals `5`; any longer sub‑array would exceed `K`. |
| 6 | 15 | 1 2 3 4 5 6 | 5 | Sub‑array `[1,2,3,4,5]` sums to `15`. Adding the `6` would make the sum `21 > 15`. |

--------------------------------------------------------------------

## Approach  

The task asks for the longest *contiguous* segment whose total is ≤ K.  
Because all numbers are **positive**, the sum of a window never decreases when we extend it to the right. This monotonicity lets us use a classic two‑pointer / sliding‑window technique:

1. Keep two indices `left` and `right` that delimit the current window `[left, right)`.  
2. Move `right` forward, adding `A[right]` to the running sum.  
3. While the sum exceeds `K`, shrink the window from the left: subtract `A[left]` and increment `left`.  
4. After each adjustment, the window is the longest possible ending at the current `right` that respects the limit, so we can update the answer with its length `right‑left+1`.  

Because each element is added to the sum exactly once (when `right` passes it) and removed at most once (when `left` passes it), the whole procedure is linear.

**Step‑by‑step algorithm**

```
left = 0
current_sum = 0
best = 0
for right in range(N):
    current_sum += A[right]               # expand window
    while current_sum > K:                # shrink until valid
        current_sum -= A[left]
        left += 1
    best = max(best, right - left + 1)    # record length
print(best)
```

--------------------------------------------------------------------

## Solution  

```python
#!/usr/bin/env python3
"""
Maximum length of a contiguous sub‑array whose sum ≤ K.

The implementation follows the sliding‑window approach described in the
README. It runs in O(N) time and O(1) extra memory.
"""

import sys

def max_subarray_len_under_k(arr, k):
    """
    Returns the maximum length of a contiguous sub‑array of `arr`
    whose sum does not exceed `k`.
    """
    left = 0          # left boundary of the window
    cur_sum = 0       # sum of elements inside the window
    best = 0          # best length seen so far

    for right, val in enumerate(arr):
        cur_sum += val                     # enlarge window to the right

        # shrink from the left while the sum is too big
        while cur_sum > k and left <= right:
            cur_sum -= arr[left]
            left += 1

        # now sum ≤ k, update answer
        best = max(best, right - left + 1)

    return best


def solve() -> None:
    """
    Expected input format:
        N K
        a1 a2 ... aN
    Prints a single integer – the answer.
    """
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]

    ans = max_subarray_len_under_k(arr, k)
    print(ans)


if __name__ == "__main__":
    solve()
```

--------------------------------------------------------------------

## Complexity  

- **Time:** `O(N)` – each array element is added to the window once and removed at most once.  
- **Space:** `O(1)` – only a few integer variables are used irrespective of `N`.

--------------------------------------------------------------------

## Key Insight  

Because all numbers are positive, a sliding window can be expanded greedily and only needs to shrink when the sum exceeds `K`, guaranteeing a linear‑time solution.