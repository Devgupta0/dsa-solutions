## Problem  

Given an integer `N`, an integer `K` and an array `A` of `N` integers, count how many **contiguous sub‑arrays** have a sum that is divisible by `K`.

Formally, find the number of pairs `(l, r)` with `0 ≤ l ≤ r < N` such that  

```
(A[l] + A[l+1] + … + A[r]) % K == 0
```

The answer can be large, but it fits into a 64‑bit signed integer.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
|`5 5`<br>`1 2 3 4 5`|`4`|The sub‑arrays are `[5]`, `[2,3]`, `[1,2,3,4,5]` and `[1,2,3,4]` (sum = 10).|
|`4 3`<br>`3 1 2 7`|`5`|Sub‑arrays with sum divisible by 3 are `[3]`, `[3,1,2]`, `[1,2]`, `[2,7]` and `[3,1,2,7]`.|
|`1 10`<br>`0`|`1`|The single element `0` is divisible by any `K`.|

---

## Approach  

The classic way to test whether a sub‑array sum is divisible by `K` is to use **prefix sums** and the property  

```
sum(l..r) % K == 0  ⇔  prefix[r] % K == prefix[l‑1] % K
```

1. Compute a running prefix sum `pref[i] = A[0] + … + A[i]`.  
2. Keep only the remainder `pref[i] % K` (make it non‑negative).  
3. For every remainder value `r` we need to know how many previous prefixes had the same remainder – each such previous index forms a valid sub‑array ending at `i`.  
4. Maintain a frequency map `cnt[rem]` while scanning the array once:  
   * Initialise `cnt[0] = 1` to count sub‑arrays that start at index 0.  
   * For each element, update the running remainder, add `cnt[rem]` to the answer, then increment `cnt[rem]`.  

The algorithm is a single linear pass, using a hash map (or an array of size `K` when `K` is small) to store frequencies.

### Step‑by‑step  

1. `ans = 0`, `cur = 0`, `cnt = {0:1}`.  
2. For each `x` in `A`:  
   * `cur = (cur + x) % K` (adjust to `0 … K‑1`).  
   * `ans += cnt.get(cur, 0)`.  
   * `cnt[cur] = cnt.get(cur, 0) + 1`.  
3. Output `ans`.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Count sub‑arrays whose sum is divisible by K.

The solution follows the prefix‑remainder counting described in the
Approach section. It runs in O(N) time and O(K) (or O(N) in the worst
case) extra space.
"""

import sys
from collections import defaultdict

def count_divisible_subarrays(n: int, k: int, arr: list[int]) -> int:
    """
    Returns the number of contiguous sub‑arrays with sum % k == 0.
    """
    freq = defaultdict(int)
    freq[0] = 1                 # empty prefix has remainder 0
    cur_rem = 0
    ans = 0

    for val in arr:
        # update running remainder, keep it non‑negative
        cur_rem = (cur_rem + val) % k
        # Python's % already yields a non‑negative result for positive k,
        # but we guard against negative k just in case.
        if cur_rem < 0:
            cur_rem += k

        # all previous prefixes with the same remainder form a valid sub‑array
        ans += freq[cur_rem]
        freq[cur_rem] += 1

    return ans


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]
    print(count_divisible_subarrays(n, k, arr))


if __name__ == "__main__":
    solve()
```

---

## Complexity  

- **Time:** `O(N)` – each array element is processed once, and all map operations are `O(1)` on average.  
- **Space:** `O(min(N, K))` – we store at most one frequency per distinct remainder (`0 … K‑1`). In the worst case (when `K > N`) the map grows to `N+1` entries.

---

## Key Insight  

A sub‑array sum is divisible by `K` **iff** the prefix sums at its two ends have the same remainder modulo `K`; counting equal remainders while scanning gives the answer in linear time.