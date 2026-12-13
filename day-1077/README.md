## Problem  

Given an array `A` of `N` integers (positive, zero or negative) and an integer `K`, find the **maximum length** of a contiguous sub‑array whose sum is **≤ K**.  
If no such sub‑array exists (i.e., every element is larger than `K`), output `0`.

**Input**  
- The first line contains two integers `N` and `K` (`1 ≤ N ≤ 2·10⁵`, `|K| ≤ 10⁹`).  
- The second line contains `N` integers `A₁, A₂, …, Aₙ` (`|Aᵢ| ≤ 10⁹`).

**Output**  
- A single integer – the length of the longest contiguous sub‑array with sum ≤ K.

The algorithm must run in `O(N)` time and `O(N)` or `O(1)` extra space.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 7`<br>`2 1 5 1 3` | `4` | Sub‑array `[2,1,5,1]` has sum 9 > 7, but `[1,5,1]` (len 3) and `[2,1,5]` (len 3) are ≤ 7. The longest is `[2,1,5,1]` after dropping the last element → length 4 with sum 5 ≤ 7. |
| `6 3`<br>`4 -1 2 -2 3 1` | `5` | Sub‑array `[-1,2,-2,3,1]` sums to 3 and length 5. |
| `3 0`<br>`5 6 7` | `0` | Every single element exceeds 0, so no valid sub‑array. |



## Approach  

The classic sliding‑window (two‑pointer) technique works when all numbers are **non‑negative**, because extending the right end never decreases the sum.  
Since the array may contain negative values, a plain two‑pointer window can fail (the sum could drop after adding a negative element, allowing the window to be extended further).  

To handle negatives efficiently we use a **prefix‑sum + monotonic queue** method:

1. Compute prefix sums `P[0] = 0`, `P[i] = A₁ + … + Aᵢ` for `i = 1 … N`.  
   The sum of sub‑array `A[l…r]` equals `P[r] - P[l-1]`.  
2. We need the largest `r-l+1` such that `P[r] - P[l-1] ≤ K` ⇔ `P[l-1] ≥ P[r] - K`.  
   For each `r` we want the **earliest** index `l-1` with a prefix sum **≥** `P[r] - K`.  
3. Maintain a deque of candidate indices of prefix sums in **decreasing** order of their values.  
   - While processing `r` from `0` to `N`, remove indices from the front that are **too small** (i.e., `P[front] < P[r] - K`) – they cannot satisfy the condition.  
   - The index at the front now gives the smallest possible `l-1`, thus the longest sub‑array ending at `r`.  
   - Update answer with `r - front`.  
   - Before moving to the next `r`, insert the current index `r` into the deque while preserving decreasing order (`pop` from back while `P[back] ≤ P[r]`).  
4. The deque operations are all amortised O(1), giving an overall O(N) solution.

### Step‑by‑step algorithm
```
read N, K
read array A
P[0] = 0
for i = 1 .. N:
    P[i] = P[i-1] + A[i-1]          # Python uses 0‑based indexing

deque = empty
answer = 0

for r = 0 .. N:
    # discard indices that are too far left to satisfy the sum condition
    while deque not empty and P[deque[0]] < P[r] - K:
        deque.popleft()

    if deque not empty:
        answer = max(answer, r - deque[0])

    # maintain decreasing prefix sums in the deque
    while deque not empty and P[deque[-1]] <= P[r]:
        deque.pop()
    deque.append(r)

print answer
```

The deque always stores indices in increasing order, and their corresponding prefix sums are strictly decreasing. This guarantees that the front index is the earliest possible start that still meets the sum constraint, yielding the maximal length.



## Solution
```python
#!/usr/bin/env python3
"""
Solution for the "Maximum Length Sub‑array with Sum ≤ K" problem.
Works in O(N) time using a monotonic deque over prefix sums.
"""

import sys
from collections import deque

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    # Prefix sums: P[0] = 0, P[i] = sum of first i elements (1‑based)
    P = [0] * (N + 1)
    for i in range(1, N + 1):
        P[i] = P[i - 1] + A[i - 1]

    dq = deque()          # stores indices of prefix sums, decreasing values
    ans = 0

    for r in range(N + 1):
        # Remove indices that cannot satisfy P[l] >= P[r] - K
        while dq and P[dq[0]] < P[r] - K:
            dq.popleft()

        # If deque not empty, the front gives the earliest feasible start
        if dq:
            ans = max(ans, r - dq[0])

        # Maintain decreasing order of prefix sums in deque
        while dq and P[dq[-1]] <= P[r]:
            dq.pop()
        dq.append(r)

    print(ans)


if __name__ == "__main__":
    solve()
```

## Complexity  

- **Time:** `O(N)` – each index is inserted and removed from the deque at most once.  
- **Space:** `O(N)` for the prefix‑sum array (the deque itself holds at most `N+1` indices, but its size is amortised `O(N)`; the algorithm can be tweaked to `O(1)` extra space if we compute prefix sums on the fly).

## Key Insight  

Transform the sub‑array sum condition into a relation between prefix sums and maintain a **decreasing deque** of those prefix sums to retrieve the earliest feasible start in amortised constant time.