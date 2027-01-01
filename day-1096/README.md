## Problem  

Given an array `A` of `N` integers (positive, negative or zero) and an integer `K`, count the number of **contiguous sub‑arrays** whose elements sum exactly to `K`.

* `1 ≤ N ≤ 2·10⁵`
* `|A[i]| ≤ 10⁹`
* `|K| ≤ 10⁹`

The answer can be large, so output it as a 64‑bit integer (no modulo is required).

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 5`<br>`1 2 3 2 1` | `2` | Sub‑arrays `[2,3]` (indices 2‑3) and `[1,2,3,2,1]` (indices 1‑5) sum to 5. |
| `4 0`<br>`0 0 0 0` | `10` | Every sub‑array of length ℓ contributes ℓ·(ℓ+1)/2 = 10 sub‑arrays with sum 0. |
| `3 -2`<br>`-1 -1 2` | `1` | Only sub‑array `[-1,-1]` (indices 1‑2) sums to ‑2. |

*Input format* (as shown in the table):  

```
N K
A[1] A[2] … A[N]
```

*Output format*: a single integer – the number of sub‑arrays whose sum equals `K`.

---

## Approach  

The classic way to count sub‑arrays with a given sum is to use **prefix sums** together with a hash map that stores how many times each prefix sum has appeared so far.

1. **Prefix sum definition** – `pref[i]` = sum of the first `i` elements (`A[1] … A[i]`).  
   The sum of a sub‑array `A[l … r]` equals `pref[r] - pref[l‑1]`.

2. **Re‑writing the condition** – we need `pref[r] - pref[l‑1] = K` → `pref[l‑1] = pref[r] - K`.  
   For each `r` we ask: how many earlier prefix sums equal `pref[r] - K`?  

3. **Hash map** – while scanning the array from left to right we keep a dictionary `cnt` where  
   `cnt[value]` = number of times the prefix sum `value` has been seen **including** the empty prefix (`pref[0] = 0`).  

4. **Processing each element**  
   * Update the running prefix sum `cur`.  
   * Add to the answer `cnt[cur - K]` (all `l‑1` that satisfy the equation).  
   * Increment `cnt[cur]` because this prefix sum is now available for future positions.

5. The algorithm finishes in one linear pass.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Count sub‑arrays whose sum equals K.

The solution uses a single pass with a hash map of prefix‑sum frequencies.
"""

import sys
from collections import defaultdict

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))

    # read the array
    arr = [int(next(it)) for _ in range(n)]

    prefix = 0                     # current prefix sum
    cnt = defaultdict(int)        # frequency of each prefix sum seen so far
    cnt[0] = 1                     # empty prefix (pref[0] = 0)

    ans = 0
    for x in arr:
        prefix += x
        # we need previous prefix = prefix - k
        ans += cnt[prefix - k]
        cnt[prefix] += 1

    # Python's int is unbounded, but the problem expects a 64‑bit result.
    print(ans)


if __name__ == "__main__":
    solve()
```

The program follows exactly the algorithm described above and conforms to the required input / output format.

---

## Complexity  

- **Time:** `O(N)` – each element is processed once, and all hash‑map operations are `O(1)` on average.  
- **Space:** `O(N)` in the worst case for the hash map (when all prefix sums are distinct).  

---

## Key Insight  

A sub‑array sum equals `K` iff the difference between two prefix sums equals `K`; counting matching prefix sums with a hash map gives the answer in linear time.