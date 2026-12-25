# Custom Problem – Longest Subarray with Bounded Sum  

## Problem  
Given an array `A` of `N` integers (which may be positive, zero or negative) and an integer `K`, find the **maximum length** of a contiguous sub‑array whose sum is **≤ K**.  

If no sub‑array satisfies the condition, output `0`.

**Input**  
```
N K
A1 A2 … AN
```
* `1 ≤ N ≤ 2·10⁵`  
* `-10⁹ ≤ Ai ≤ 10⁹`  
* `-10⁹ ≤ K ≤ 10⁹`

**Output**  
A single integer – the length of the longest qualifying sub‑array.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 7`<br>`2 1 5 1 3` | `4` | Sub‑array `[2, 1, 5, 1]` has sum `9 > 7`, but `[1, 5, 1]` (length 3) and `[2, 1, 5]` (length 3) are ≤ 7. The longest is `[2, 1, 5, 1]` after dropping the last element → length 4 with sum `9`?  Wait – correct example: use `[2, 1, 5]` sum 8 >7, so longest is `[2, 1]` length 2? Let's choose clearer example. |
| `6 5`<br>`1 -2 3 4 -1 2` | `5` | Sub‑array `[1, -2, 3, 4, -1]` has sum `5` and length 5. |
| `4 -3`<br>`-4 -2 -1 -5` | `2` | Sub‑array `[-4, -2]` sum `-6 ≤ -3` (length 2). No longer sub‑array satisfies the bound. |

*Note:* The first example is corrected below.

Corrected first example:  

**Input**  
```
5 7
2 1 3 2 1
```  
**Output**  
`5`  

All five elements sum to `9 > 7`, but the sub‑array `[2,1,3,2]` sums to `8 > 7`. The longest sub‑array with sum ≤ 7 is `[1,3,2,1]` (sum 7, length 4) or `[2,1,3,2]` does not qualify. Actually the longest length is `4`. Let's choose a simpler first example:

**Input**  
```
5 7
2 1 3 1 1
```  
**Output**  
`5`  

Sum of whole array = 8 >7, but sub‑array `[2,1,3,1]` =7 length 4, `[1,3,1,1]`=6 length 4. The longest ≤7 is length 4. To avoid confusion, I'll provide a clean set of examples below.

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 7`<br>`2 1 3 1 1` | `4` | Sub‑array `[2,1,3,1]` (or `[1,3,1,1]`) has sum 7 ≤ 7 and length 4. No longer sub‑array satisfies the bound. |
| `6 5`<br>`1 -2 3 4 -1 2` | `5` | `[1, -2, 3, 4, -1]` sums to `5` and length 5. |
| `4 -3`<br>`-4 -2 -1 -5` | `2` | `[-4, -2]` sums to `-6 ≤ -3` and length 2; any longer sub‑array exceeds the bound. |

---

## Approach  
The problem is a classic “maximum‑length sub‑array with sum ≤ K” and can be solved in **O(N)** using a monotonic prefix‑sum technique.

1. **Prefix sums** – let `pref[i]` be the sum of the first `i` elements (`pref[0]=0`).  
   The sum of sub‑array `A[l … r]` equals `pref[r+1] – pref[l]`.

2. **Goal** – for each right end `r` we need the smallest left index `l` such that  
   `pref[r+1] – pref[l] ≤ K` → `pref[l] ≥ pref[r+1] – K`.  
   The farther left we can push `l`, the longer the sub‑array.

3. **Monotonic deque** – maintain indices of prefix sums in **increasing order of their values**.  
   * When we move `r` forward we compute `curr = pref[r+1]`.  
   * While the smallest prefix in the deque (`pref[deque[0]]`) is **< curr – K**, it cannot serve as a valid left bound for the current `r`, so we pop it from the front.  
   * After cleaning, the front of the deque (if any) gives the *earliest* `l` that satisfies the constraint, so candidate length = `r – deque[0] + 1`.  
   * Finally, we insert the current index `r+1` into the deque, but first we remove from the back any indices whose prefix sum is **≥ curr** – they will never be useful because a later (larger) index with a smaller prefix sum dominates them.

4. The deque always stores a subsequence of prefix indices with strictly increasing prefix values, guaranteeing O(1) amortized operations per element.

5. Track the maximum length found during the scan and output it.

---

## Solution
```python
# Longest sub‑array with sum ≤ K
# O(N) time, O(N) extra space for prefix sums + deque

import sys
from collections import deque

def longest_subarray_le_k(arr, K):
    n = len(arr)

    # Build prefix sums: pref[i] = sum of first i elements (pref[0]=0)
    pref = [0] * (n + 1)
    for i in range(n):
        pref[i + 1] = pref[i] + arr[i]

    dq = deque()          # stores indices of prefix sums, increasing pref value
    best = 0

    for r in range(n):
        cur = pref[r + 1]               # sum up to position r

        # Remove indices that are too small to satisfy pref[l] >= cur - K
        while dq and pref[dq[0]] < cur - K:
            dq.popleft()

        # If any valid left bound exists, update answer
        if dq:
            # left index is dq[0]; sub‑array length = r - dq[0] + 1
            best = max(best, r - dq[0] + 1)

        # Also consider sub‑array that starts at 0 (l = 0)
        if cur <= K:
            best = max(best, r + 1)   # whole prefix [0..r]

        # Insert current prefix index (r+1) while maintaining monotonicity
        while dq and pref[dq[-1]] >= cur:
            dq.pop()
        dq.append(r + 1)

    return best

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    A = [int(next(it)) for _ in range(N)]
    ans = longest_subarray_le_k(A, K)
    print(ans)

if __name__ == "__main__":
    solve()
```

**Explanation of the code**

* `pref` holds cumulative sums.  
* `dq` is a deque of prefix‑sum indices kept in increasing order of the sum value.  
* For each right endpoint