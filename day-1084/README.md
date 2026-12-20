## Problem  

Given an array `A` of `N` integers and an integer `K`, count the number of (contiguous) sub‑arrays whose sum is **divisible by `K`**.  

Formally, a sub‑array `A[l … r]` ( `0 ≤ l ≤ r < N` ) is good if  

```
(A[l] + A[l+1] + … + A[r]) mod K == 0
```

Your task is to output the total number of good sub‑arrays.

**Input**  
```
N K                # 1 ≤ N ≤ 2·10⁵, 1 ≤ K ≤ 10⁵
A1 A2 … AN         # -10⁹ ≤ Ai ≤ 10⁹
```

**Output**  
A single integer – the number of sub‑arrays whose sum is divisible by `K`.

The answer can be up to `N·(N+1)/2`, so use 64‑bit integers.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 3`<br>`1 2 3 4 1` | `4` | The good sub‑arrays are `[1,2]`, `[3]`, `[1,2,3]`, `[2,3,4]`. |
| `4 2`<br>`2 4 6 8` | `10` | Every sub‑array has an even sum, total number of sub‑arrays = 4·5/2 = 10. |
| `3 5`<br>`5 -5 10` | `6` | All 6 possible sub‑arrays have sum divisible by 5. |

---

## Approach  

1. **Prefix sums** – let `pref[i]` be the sum of the first `i` elements (`pref[0] = 0`).  
   The sum of a sub‑array `A[l … r]` equals `pref[r+1] - pref[l]`.

2. **Modulo observation** –  
   `(pref[r+1] - pref[l]) % K == 0`  ⇔  `pref[r+1] % K == pref[l] % K`.  
   Hence a sub‑array is good **iff** the two prefix sums that bound it have the same remainder modulo `K`.

3. **Counting pairs with equal remainder** –  
   While scanning the array we keep a frequency map `cnt[rem]` = how many prefix sums seen so far have remainder `rem`.  
   When we encounter a new prefix sum with remainder `rem`, it can form a good sub‑array with **each** earlier prefix having the same `rem`.  
   Therefore we add `cnt[rem]` to the answer and then increment `cnt[rem]`.

4. **Initial condition** – the empty prefix (`pref[0] = 0`) has remainder `0`, so we start with `cnt[0] = 1`.

5. **Implementation details** –  
   * Python’s `%` already yields a non‑negative remainder for negative numbers, but to be safe we normalise with `(value % K + K) % K`.  
   * Use a list of length `K` for `cnt` (since `K ≤ 10⁵`) for O(1) access.  
   * Keep the answer in a 64‑bit integer (`int` in Python is arbitrary precision).

The algorithm runs in a single linear pass over the array.

---

## Solution  
```python
# --------------------------------------------------------------
#  Count sub‑arrays with sum divisible by K
#  --------------------------------------------------------------
#  Author: OpenAI ChatGPT
#  --------------------------------------------------------------

import sys

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))

    # frequency of each remainder; start with remainder 0 seen once (empty prefix)
    cnt = [0] * k
    cnt[0] = 1

    pref = 0          # current prefix sum modulo k
    ans = 0

    for _ in range(n):
        x = int(next(it))
        pref = (pref + x) % k          # Python's % already non‑negative for positive k
        # If pref is negative (possible only if k is negative, which never happens), fix it:
        # pref = (pref + k) % k

        ans += cnt[pref]               # all previous prefixes with same remainder form good sub‑arrays
        cnt[pref] += 1                 # current prefix becomes available for future positions

    print(ans)


if __name__ == "__main__":
    solve()
```

---

## Complexity  

- **Time:** `O(N)` – each element is processed once, all operations inside the loop are O(1).  
- **Space:** `O(K)` – the frequency array `cnt` stores one integer per possible remainder.

---

## Key Insight  

A sub‑array sum is divisible by `K` exactly when the two bounding prefix sums share the same remainder modulo `K`; counting equal remainders while scanning the array yields the answer in linear time.