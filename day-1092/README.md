## Problem  
Given an array **A** of **N** integers (positive, negative or zero), you may delete **at most one** element from the array. After the possible deletion, choose a (non‑empty) contiguous subarray and compute its sum.  
Return the maximum possible sum you can obtain.

* You may also choose **not** to delete any element.  
* The subarray must contain at least one element after the optional deletion.  

**Input**  
```
N                         (1 ≤ N ≤ 2·10⁵)
A₁ A₂ … A_N               (|A_i| ≤ 10⁹)
```

**Output**  
A single integer – the maximum sum achievable.

---

## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5`<br>`1 -2 0 3 -1` | `4` | Delete `-2`; the subarray `[1,0,3]` has sum `4`. |
| 2 | `4`<br>`-1 -2 -3 -4` | `-1` | Deleting any element would leave a subarray of length 0, which is not allowed. The best we can do is pick the single element `-1`. |
| 3 | `7`<br>`5 -1 5 -1 5 -1 5` | `18` | Delete the middle `-1`; the subarray `[5,-1,5,-1,5,-1,5]` without that `-1` gives sum `18`. |

---

## Approach  

The problem is a slight variation of the classic *Maximum Subarray Sum* (Kadane’s algorithm).  
We need the best sum when we are allowed to skip **exactly one** element inside the chosen subarray (or skip none).

The idea is to compute two DP arrays:

* `forward[i]` – maximum subarray sum **ending** at index `i` **without** any deletion.  
  This is exactly Kadane’s forward pass:  
  `forward[i] = max(A[i], forward[i‑1] + A[i])`.

* `backward[i]` – maximum subarray sum **starting** at index `i` **without** any deletion.  
  This is Kadane’s backward pass:  
  `backward[i] = max(A[i], backward[i+1] + A[i])`.

If we delete element `A[i]` (where `1 ≤ i ≤ N‑2`), the best subarray that uses this deletion is the best suffix ending at `i‑1` plus the best prefix starting at `i+1`:

```
candidate = forward[i‑1] + backward[i+1]
```

The answer is the maximum of:

1. The best subarray with **no** deletion → `max(forward)`.
2. All candidates that delete exactly one element → `max_{i} forward[i‑1] + backward[i+1]`.

Edge cases (`i = 0` or `i = N‑1`) correspond to deleting the first or last element; they are covered by case 1 because we can simply start the subarray after the deletion.

The algorithm runs in three linear passes: forward DP, backward DP, and a final scan for the best deletion.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Maximum Subarray Sum with at most one deletion.

Author: OpenAI ChatGPT
"""

import sys

def max_subarray_one_deletion(arr):
    n = len(arr)
    if n == 0:
        return 0

    # forward[i] = max subarray sum ending at i (no deletion)
    forward = [0] * n
    forward[0] = arr[0]
    for i in range(1, n):
        forward[i] = max(arr[i], forward[i - 1] + arr[i])

    # backward[i] = max subarray sum starting at i (no deletion)
    backward = [0] * n
    backward[-1] = arr[-1]
    for i in range(n - 2, -1, -1):
        backward[i] = max(arr[i], backward[i + 1] + arr[i])

    # Best answer without any deletion
    best = max(forward)

    # Try deleting each element (except the borders, which are already covered)
    for i in range(1, n - 1):
        # Combine best ending before i and best starting after i
        best = max(best, forward[i - 1] + backward[i + 1])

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

The script reads from standard input, applies the described DP, and prints the maximal sum.

---

## Complexity  

- **Time:** `O(N)` – three linear passes over the array.  
- **Space:** `O(N)` – two auxiliary arrays `forward` and `backward`.  
  (If needed, the space can be reduced to `O(1)` by keeping only the previous values, but `O(N)` easily fits the limits.)

---

## Key Insight  
Combine Kadane’s forward and backward maximum‑subarray sums; deleting an element simply stitches the best prefix ending before it to the best suffix starting after it.