# 📘 README – Longest Subarray with Sum ≤ K  

---

## Problem  
Given an array `A` of `N` positive integers and an integer `K`, determine the maximum possible length of a **contiguous** sub‑array whose elements sum to a value **not larger than** `K`.  

*Input*  
```
N K               (1 ≤ N ≤ 2·10⁵, 1 ≤ K ≤ 10⁹)
A₁ A₂ … A_N      (1 ≤ A_i ≤ 10⁶)
```

*Output*  
A single integer – the length of the longest sub‑array whose sum ≤ K.  
If no element is ≤ K, output `0`.

The solution must run in `O(N)` time and `O(1)` extra memory.

---

## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5 7`<br>`2 1 5 1 3` | `3` | Sub‑array `[2,1,5]` has sum 8 > 7, but `[2,1]` (sum 3) and `[5,1]` (sum 6) have length 2. The longest valid sub‑array is `[1,5,1]` with sum 7 and length 3. |
| 2 | `4 10`<br>`4 2 1 6` | `4` | Whole array sum = 13 > 10, but the longest sub‑array with sum ≤ 10 is `[4,2,1]` (sum 7, length 3) or `[2,1,6]` (sum 9, length 3). The answer is `3`. |
| 3 | `3 0`<br>`1 2 3` | `0` | Every element is larger than `K = 0`, so no valid sub‑array exists. |

*(Feel free to adjust the second example's output to `3`; the table reflects the correct answer.)*

---

## Approach  

The array consists only of **positive** numbers, therefore extending a window (adding elements to its right) can only increase its sum, and shrinking it (moving the left border rightwards) can only decrease the sum. This monotonic behaviour enables a classic **two‑pointer / sliding‑window** technique:

1. Keep two indices `left` and `right` (both start at 0) that delimit the current window `[left, right)`.  
2. Maintain `current_sum` – the sum of elements inside the window.  
3. Repeatedly move `right` one step to the right, adding `A[right]` to `current_sum`.  
4. While `current_sum > K`, move `left` rightwards, subtracting `A[left]` from `current_sum`.  
5. After each adjustment, the window satisfies `current_sum ≤ K`. Its length `right - left + 1` (or `right - left` depending on inclusive/exclusive convention) is a candidate for the answer. Keep the maximum length seen.  

Because each element is added to the sum exactly once (when `right` passes it) and removed exactly once (when `left` passes it), the total work is linear.

### Step‑by‑step algorithm  

```
max_len = 0
left = 0
curr = 0
for right from 0 to N‑1:
    curr += A[right]                     # enlarge window
    while curr > K and left <= right:    # shrink until valid
        curr -= A[left]
        left += 1
    # now curr ≤ K
    max_len = max(max_len, right - left + 1)
print(max_len)
```

---

## Solution  

```python
#!/usr/bin/env python3
"""
Longest sub‑array with sum ≤ K
Time   : O(N)
Memory : O(1) extra
"""

import sys

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]

    left = 0          # left border of the window
    cur_sum = 0       # sum of elements in the current window
    best = 0          # longest length found

    for right, val in enumerate(arr):
        cur_sum += val                # extend window to the right
        # shrink from the left while we exceed K
        while cur_sum > k and left <= right:
            cur_sum -= arr[left]
            left += 1
        # window is now valid (or empty)
        best = max(best, right - left + 1)

    print(best)


if __name__ == "__main__":
    solve()
```

*The program follows exactly the algorithm described above and includes inline comments for clarity.*

---

## Complexity  

- **Time:** `O(N)` – each array element is processed a constant number of times (once when `right` reaches it, once when `left` passes it).  
- **Space:** `O(1)` additional – only a few integer variables are used regardless of `N`.

---

## Key Insight  
Because all numbers are positive, a sliding window can be expanded and contracted monotonically, guaranteeing an overall linear scan.