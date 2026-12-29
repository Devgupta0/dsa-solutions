## Problem  

You are given an array `A` of `N` integers (the numbers may be positive, negative or zero) and an integer `K`.  
A **subarray** is a contiguous portion of the array.  

**Task:**  
Count how many subarrays of `A` have a sum exactly equal to `K`.

**Input**  
- The first line contains two integers `N` and `K` (`1 ≤ N ≤ 2·10⁵`, `|K| ≤ 10⁹`).  
- The second line contains `N` integers `A₁ … Aₙ` (`|Aᵢ| ≤ 10⁹`).

**Output**  
- A single integer – the number of subarrays whose sum is `K`.

**Constraints**  
- An `O(N²)` solution will not pass the time limit.  
- The answer fits into a 64‑bit signed integer.

---

## Examples  

| Input | Output |
|-------|--------|
| `5 5`<br>`1 2 3 2 1` | `2` |
| `4 0`<br>`0 0 0 0`   | `10` |
| `6 -3`<br>`-1 -2 3 -2 1 -3` | `3` |

*Explanation*  

1. Subarrays `[2,3]` (indices 2‑3) and `[3,2]` (indices 3‑4) each sum to 5.  
2. Every subarray of the all‑zero array has sum 0. The number of subarrays of length `N` is `N·(N+1)/2 = 10`.  
3. The subarrays `[-1,-2]`, `[-2,1]` and `[-3]` have sum ‑3.

---

## Approach  

The classic way to count subarrays with a given sum is to use **prefix sums** together with a hash map that stores how many times each prefix sum has appeared so far.

1. Define `pref[i]` = sum of the first `i` elements (`pref[0] = 0`).  
2. For a subarray `A[l … r]` (1‑based) its sum is `pref[r] - pref[l‑1]`.  
3. We need `pref[r] - pref[l‑1] = K` → `pref[l‑1] = pref[r] - K`.  
4. While scanning the array from left to right we keep a map `cnt` where `cnt[x]` is the number of prefix sums equal to `x` that we have already seen.  
5. For the current prefix sum `cur = pref[r]`, the number of valid subarrays ending at `r` equals `cnt[cur - K]`. Add this to the answer.  
6. Then increment `cnt[cur]` because the current prefix sum can serve as a left boundary for future subarrays.  

The algorithm runs in a single pass, each operation being `O(1)` on average.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Count subarrays with sum equal to K.

Algorithm:
    - Maintain running prefix sum.
    - Use a dictionary (hash map) to store frequencies of seen prefix sums.
    - For each new prefix sum `cur`, the number of subarrays ending here with sum K
      equals the number of previous prefix sums equal to `cur - K`.
"""

import sys
from collections import defaultdict

def count_subarrays_with_sum_k(arr, K):
    """
    Returns the number of subarrays whose sum equals K.
    """
    freq = defaultdict(int)
    freq[0] = 1            # empty prefix (sum of zero elements)
    cur = 0
    ans = 0

    for x in arr:
        cur += x                     # current prefix sum
        need = cur - K               # we need a previous prefix equal to this
        ans += freq.get(need, 0)     # all such prefixes create a valid subarray
        freq[cur] += 1               # store current prefix sum for future use

    return ans

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    arr = [int(next(it)) for _ in range(N)]
    print(count_subarrays_with_sum_k(arr, K))

if __name__ == "__main__":
    solve()
```

The code follows exactly the approach described above and includes comments for clarity.

---

## Complexity  

- **Time:** `O(N)` – one pass over the array, each hash‑map operation is `O(1)` on average.  
- **Space:** `O(N)` in the worst case for the hash map storing up to `N+1` distinct prefix sums.

---

## Key Insight  

A subarray sum equals `K` iff the difference between two prefix sums equals `K`; counting such pairs with a hash map yields a linear‑time solution.