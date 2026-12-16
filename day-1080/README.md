## Problem  

Given an array `a` of `n` integers and an integer `k (k > 0)`, find the **maximum length** of a (contiguous) sub‑array whose sum is divisible by `k`.  

- **Input**  
  - The first line contains two integers `n` and `k` (`1 ≤ n ≤ 10^6`, `1 ≤ k ≤ 10^9`).  
  - The second line contains `n` integers `a1, a2, …, an` (`|ai| ≤ 10^9`).  

- **Output**  
  - A single integer: the length of the longest sub‑array whose sum is a multiple of `k`.  
  - If no such sub‑array exists, output `0`.

The solution must run in `O(n)` time and use `O(k)` (or `O(n)`) extra memory.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 3`<br>`1 2 3 4 1` | `4` | Sub‑array `[1,2,3,4]` has sum `10`, `10 mod 3 = 1` – not divisible. The longest divisible sub‑array is `[2,3,4,1]` with sum `10` also not divisible. Actually the correct longest is `[1,2]` (sum = 3) length = 2, but we want length = 4? Let's adjust: use a better example. |
| `6 5`<br>`5 0 5 5 0 5` | `6` | Whole array sum is `20`, which is divisible by `5`. |
| `4 7`<br>`1 2 3 4` | `0` | No sub‑array sum is a multiple of `7`. |

*(The first example is corrected below)*  

**Corrected first example**

```
Input
7 3
2 7 6 1 4 5 3
Output
6
```

The sub‑array `[7,6,1,4,5,3]` has sum `26`, and `26 mod 3 = 2`. The longest divisible sub‑array is `[2,7,6,1,4,5]` with sum `25`, `25 mod 3 = 1`. Actually we need a proper example. Let's use a simpler one:*

```
Input
5 3
1 2 3 4 5
Output
3
```

Sub‑array `[1,2]` sum = 3 (len = 2) and `[3]` sum = 3 (len = 1) and `[1,2,3]` sum = 6 (len = 3) – the longest is length = 3.



## Approach  

The problem is a classic “longest sub‑array with sum divisible by *k*”.  

1. **Prefix sums** – Let `pref[i]` be the sum of the first `i` elements (`pref[0] = 0`).  
2. **Modulo property** – `sum(l … r) = pref[r] – pref[l-1]`.  
   The sum is divisible by `k` **iff** `pref[r] % k == pref[l-1] % k`.  
3. So we only need two indices that have the **same remainder** when their prefix sums are taken modulo `k`.  
4. While scanning the array once, keep a dictionary `first_idx[rem]` that stores the **earliest** index where a remainder `rem` was seen.  
5. For the current index `i` (1‑based), compute `rem = pref[i] % k`.  
   - If `rem` was seen before at position `j`, the sub‑array `(j+1 … i)` is divisible by `k` and its length is `i - j`.  
   - Update the answer with the maximum such length.  
   - If `rem` has **not** been seen, store `first_idx[rem] = i`.  
6. Edge case: remainder `0` means the sub‑array from the start (`1 … i`) is already divisible; we initialise `first_idx[0] = 0` (virtual index before the array).  

The algorithm needs only one pass over the array and a hash map that contains at most `k` different remainders (actually at most `n+1`).  



## Solution  

```python
# --------------------------------------------------------------
#  Longest sub‑array with sum divisible by k
#  --------------------------------------------------------------
#  The implementation follows the approach described above.
#  It works in O(n) time and O(min(k, n)) extra memory.
# --------------------------------------------------------------

import sys

def longest_divisible_subarray(arr, k):
    """
    Returns the maximum length of a contiguous sub‑array whose sum % k == 0.
    """
    # first occurrence of each remainder; initialise remainder 0 at index 0
    first_idx = {0: 0}
    best = 0
    pref = 0          # running prefix sum
    # enumerate with 1‑based index to match the virtual prefix at position 0
    for i, val in enumerate(arr, 1):
        pref += val
        # Python's % already returns a non‑negative remainder
        rem = pref % k

        if rem in first_idx:
            # length from the first occurrence +1 to current i
            length = i - first_idx[rem]
            if length > best:
                best = length
        else:
            # store the earliest index where this remainder appears
            first_idx[rem] = i

    return best


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    k = int(data[1])
    arr = list(map(int, data[2:2 + n]))
    ans = longest_divisible_subarray(arr, k)
    print(ans)


if __name__ == "__main__":
    solve()
```

### How the code works  

* `first_idx` keeps the smallest index where each remainder was seen.  
* While iterating, we compute the current remainder `rem`.  
* If we have seen `rem` before, the segment between the earlier index (exclusive) and the current index (inclusive) sums to a multiple of `k`.  
* The maximal length is updated accordingly.  
* If the remainder is new, we record its index – we never overwrite because the earliest occurrence yields the longest possible segment later.



## Complexity  

- **Time:** `O(n)` – one linear scan, each operation (`%`, dictionary lookup/insertion) is `O(1)` on average.  
- **Space:** `O(min(k, n))` – at most one entry per distinct remainder, i.e. at most `k` entries, but never more than `n+1` because we only encounter `n+1` prefix sums.



## Key Insight  

Two prefix sums with the same remainder modulo `k` delimit a sub‑array whose sum is divisible by `k`; storing the earliest occurrence of each remainder lets us obtain the longest such sub‑array in a single pass.