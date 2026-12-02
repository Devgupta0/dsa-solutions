## Problem  

Given an array `A` of `n` integers and an integer `K` ( `K > 0` ), count how many **contiguous sub‑arrays** have a sum that is divisible by `K`.

Formally, find the number of pairs `(l, r)` (`0 ≤ l ≤ r < n`) such that  

```
(A[l] + A[l+1] + … + A[r]) % K == 0
```

The answer can be large; output it as a 64‑bit integer.

**Input**  
```
n K
A[0] A[1] … A[n‑1]
```

* `1 ≤ n ≤ 2·10⁵`
* `1 ≤ K ≤ 10⁹`
* `|A[i]| ≤ 10⁹`

**Output**  
A single integer – the number of sub‑arrays whose sum is divisible by `K`.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 5`<br>`1 2 3 4 5` | `4` | Sub‑arrays: `[5]`, `[2,3]`, `[1,2,3,4,5]`, `[1,2,3,4]` have sums `5,5,15,10` – all divisible by `5`. |
| `4 3`<br>`3 1 2 3` | `5` | Sub‑arrays: `[3]`, `[3,1,2]`, `[1,2]`, `[2,3]`, `[3]` (the last element) have sums `3,6,3,5,3` – five of them are multiples of `3`. |
| `3 7`<br>`1 2 3` | `0` | No sub‑array sum is a multiple of `7`. |

---

## Approach  

The classic trick uses **prefix sums modulo K**.

1. Let `pref[i]` be the sum of the first `i` elements (`pref[0] = 0`).  
2. For any sub‑array `A[l … r]` the sum is `pref[r+1] - pref[l]`.  
3. The sub‑array sum is divisible by `K` **iff**  

   ```
   (pref[r+1] - pref[l]) % K == 0
   ⇔ pref[r+1] % K == pref[l] % K
   ```

   So we only need to know how many equal remainders appear among the prefix sums.

4. While scanning the array we keep a frequency map `cnt` where `cnt[rem]` is the number of prefix sums seen so far with remainder `rem`.  
   *Initially* `cnt[0] = 1` because the empty prefix (`pref[0]`) has remainder `0`.  
5. For each new element:
   * update the running prefix sum,
   * compute its remainder `rem = ((pref % K) + K) % K` to keep it non‑negative,
   * the current `rem` can pair with any earlier prefix having the same remainder → add `cnt[rem]` to the answer,
   * increment `cnt[rem]`.

The algorithm processes the array once, using a hash map (or a Python `defaultdict`) for the frequencies.

---

## Solution  

```python
# -------------------------------------------------------------
# Count sub‑arrays with sum divisible by K
# -------------------------------------------------------------
# The solution follows the approach described above.
# -------------------------------------------------------------

import sys
from collections import defaultdict

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    K = int(next(it))
    arr = [int(next(it)) for _ in range(n)]

    # frequency of each remainder of prefix sums modulo K
    cnt = defaultdict(int)
    cnt[0] = 1                 # empty prefix

    pref = 0
    ans = 0
    for x in arr:
        pref += x
        # Python's % can be negative, force a non‑negative remainder
        rem = ((pref % K) + K) % K
        ans += cnt[rem]        # all previous prefixes with same remainder
        cnt[rem] += 1

    print(ans)


if __name__ == "__main__":
    solve()
```

---

## Complexity  

- **Time:** `O(n)` – one pass over the array, each operation (hash map lookup/insertion) is `O(1)` on average.  
- **Space:** `O(min(K, n))` – at most one entry per distinct remainder seen; in the worst case there are `n+1` different remainders, but never more than `K` distinct values.

---

## Key Insight  

A sub‑array sum is divisible by `K` exactly when the two bordering prefix sums share the same remainder modulo `K`. Counting equal remainders while scanning the array yields the answer in linear time.