# README

## Problem  

Given an array `A` of **N** integers (positive, negative or zero) and an integer **K**, determine how many **contiguous sub‑arrays** of `A` have a sum exactly equal to **K**.

Formally, count the number of pairs of indices `(l, r)` with `0 ≤ l ≤ r < N` such that  

```
A[l] + A[l+1] + … + A[r] = K
```

The answer can be large; output it as a normal 64‑bit integer (no modulo is required).

### Input  

The input is read from standard input.

```
N K
A[0] A[1] … A[N‑1]
```

* `1 ≤ N ≤ 2·10⁵`
* `|A[i]| ≤ 10⁹`
* `|K| ≤ 10⁹`

### Output  

Print a single integer – the number of sub‑arrays whose sum equals **K**.

---

## Examples  

```
Input
5 5
1 2 3 2 5
Output
2
```
*Explanation*: The sub‑arrays `[2,3]` (indices 1‑2) and `[5]` (index 4) sum to 5.

```
Input
4 0
0 0 0 0
Output
10
```
*Explanation*: Every possible sub‑array sums to 0. There are `4·5/2 = 10` of them.

```
Input
6 -2
-1 -1 2 -3 4 -2
Output
3
```
*Explanation*: Sub‑arrays `[-1, -1]`, `[2, -3, 4, -2]`, and `[-2]` each sum to –2.

---

## Approach  

The classic way to count sub‑arrays with a given sum is to use **prefix sums** together with a hash map that records how many times each prefix sum has appeared so far.

1. **Prefix sum definition** – `pref[i]` is the sum of the first `i` elements (`pref[0] = 0`).  
   The sum of sub‑array `A[l … r]` equals `pref[r+1] – pref[l]`.

2. For a fixed right end `r`, we need the number of left ends `l` such that  

   ```
   pref[r+1] – pref[l] = K   →   pref[l] = pref[r+1] – K
   ```

   So we only have to know how many previous prefix sums equal `pref[r+1] – K`.

3. While scanning the array once:
   * Keep a dictionary `cnt` where `cnt[x]` = how many times prefix sum `x` has been seen.
   * Initially `cnt[0] = 1` because the empty prefix (`pref[0]`) exists.
   * For each element, update the running prefix sum `cur`.
   * Add `cnt.get(cur - K, 0)` to the answer – those are the left boundaries that produce sum `K`.
   * Increment `cnt[cur]`.

4. After processing all elements, the accumulated answer is the required count.

The algorithm is linear because each element triggers only constant‑time dictionary operations.

### Step‑by‑step  

| Step | Action |
|------|--------|
| 1 | Read `N`, `K`, and the array `A`. |
| 2 | `cnt = {0: 1}` – one occurrence of prefix sum `0`. |
| 3 | `cur = 0`, `ans = 0`. |
| 4 | For each `value` in `A`: |
|   | a. `cur += value` (new prefix sum). |
|   | b. `ans += cnt.get(cur - K, 0)`. |
|   | c. `cnt[cur] = cnt.get(cur, 0) + 1`. |
| 5 | Print `ans`. |

---

## Solution  

```python
#!/usr/bin/env python3
"""
Counting sub‑arrays whose sum equals K.

Algorithm:
    - Maintain running prefix sum.
    - Use a hash map (dictionary) to store frequencies of previous prefix sums.
    - For each new prefix sum `cur`, the number of valid sub‑arrays ending here is
      the count of prefix sums equal to `cur - K`.
    - Update answer and the map in O(1) average time.

Complexities are discussed below.
"""

import sys
from collections import defaultdict

def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    freq = defaultdict(int)   # frequency of each prefix sum seen so far
    freq[0] = 1                # empty prefix
    cur = 0
    ans = 0

    for v in A:
        cur += v
        # sub‑arrays ending at current position with sum K
        ans += freq.get(cur - K, 0)
        # record this prefix sum for future positions
        freq[cur] += 1

    print(ans)


if __name__ == "__main__":
    solve()
```

---

## Complexity  

- **Time**: **O(N)** – each of the `N` array elements is processed once, and all dictionary operations are average‑case O(1).  
- **Space**: **O(N)** in the worst case – we may store up to `N+1` distinct prefix sums in the hash map (e.g., when all prefix sums are unique).

---

## Key Insight  

The sum of any sub‑array equals the difference of two prefix sums; therefore, counting sub‑arrays with sum `K` reduces to counting pairs of equal (offset) prefix sums, which a hash map can do in linear time.