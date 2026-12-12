# 📘 Complete Solution README

---

## Problem
Given an array `A` of `N` integers and an integer `K`, count how many **contiguous sub‑arrays** have a sum that is divisible by `K`.

**Input**

```
N K
A1 A2 … AN
```

* `1 ≤ N ≤ 2·10⁵`
* `1 ≤ K ≤ 10⁵`
* `|Ai| ≤ 10⁹`

**Output**

A single integer – the number of sub‑arrays whose sum `% K == 0`.

The answer can be large, so use 64‑bit integer type (Python `int` is fine).

---

## Examples

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 3`<br>`1 2 3 4 1` | `4` | Sub‑arrays with sum divisible by 3: `[1,2]`, `[3]`, `[2,3,4]`, `[1,2,3,4,1]`. |
| `4 5`<br>`5 5 5 5` | `10` | Every sub‑array sum is a multiple of 5. Number of sub‑arrays = `N·(N+1)/2 = 10`. |
| `3 2`<br>`1 3 5` | `0` | No sub‑array sum is even. |

---

## Approach
The classic trick for “sub‑array sum divisible by `K`” is to use **prefix sums modulo `K`**.

1. **Prefix sum** `P[i]` = sum of the first `i` elements (`P[0] = 0`).
2. A sub‑array `A[l … r]` has sum `P[r] – P[l‑1]`.  
   This sum is divisible by `K` **iff**  
   `P[r] % K == P[l‑1] % K`.
3. Therefore, we only need to count pairs of indices with the **same remainder**.
4. While scanning the array we keep a frequency map `cnt[rem]` = how many prefix sums so far have remainder `rem`.
   * For the current prefix remainder `rem`, any previous occurrence of `rem` creates a valid sub‑array ending at the current position. So we add `cnt[rem]` to the answer.
   * Then we increment `cnt[rem]`.
5. Initialise `cnt[0] = 1` because the empty prefix (sum = 0) has remainder 0 and allows sub‑arrays that start at index 1.

The algorithm is a single linear pass – **O(N)** time and **O(K)** extra space (the map size is at most `K`).

---

## Solution
```python
# ------------------------------------------------------------
#  Count sub‑arrays with sum divisible by K
#  ------------------------------------------------------------
#  Author: OpenAI ChatGPT
#  Language: Python 3
# ------------------------------------------------------------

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

    # cnt[rem] = number of prefix sums seen with this remainder
    cnt = defaultdict(int)
    cnt[0] = 1                     # empty prefix
    prefix = 0
    ans = 0

    for x in arr:
        prefix += x
        # Python's % works for negative numbers as we need (0 … k-1)
        rem = prefix % k
        ans += cnt[rem]            # all previous same remainders form valid sub‑arrays
        cnt[rem] += 1

    print(ans)


if __name__ == "__main__":
    solve()
```

The code follows exactly the steps described in the *Approach* section and uses only standard library modules.

---

## Complexity
- **Time:** `O(N)` – one pass over the array, each operation is O(1).
- **Space:** `O(K)` – the dictionary stores at most `K` different remainders (actually ≤ min(N+1, K)).

---

## Key Insight
A sub‑array sum is divisible by `K` **iff** the two prefix sums that bound it have the same remainder modulo `K`. Counting equal remainders gives the answer in linear time.