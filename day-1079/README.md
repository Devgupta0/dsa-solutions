## Problem  

Given an array `A` of `N` integers (which may be positive, negative or zero) and an integer `K`,  
determine the number of **contiguous sub‑arrays** whose elements sum exactly to `K`.

A sub‑array is defined by a pair of indices `l` and `r` (`0 ≤ l ≤ r < N`) and consists of the
elements `A[l], A[l+1], … , A[r]`.  
The answer can be large, but it fits into a 64‑bit signed integer.

**Input**

```
N K
A[0] A[1] … A[N‑1]
```

* `1 ≤ N ≤ 2·10⁵`
* `|A[i]| ≤ 10⁹`
* `|K| ≤ 10¹⁴`

**Output**

A single integer – the number of sub‑arrays whose sum equals `K`.

---

## Examples  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5 5`<br>`1 2 3 2 1` | `2` | Sub‑arrays `[2,3]` (indices 1‑2) and `[3,2]` (indices 2‑3) sum to 5. |
| 2 | `4 0`<br>`0 0 0 0` | `10` | Every possible sub‑array (there are `4·5/2 = 10`) sums to 0. |
| 3 | `6 -2`<br>`-1 -1 2 -3 4 -2` | `3` | Sub‑arrays `[-1,-1]`, `[-3,4,-2]`, and `[-2]` each sum to -2. |

---

## Approach  

The problem asks for the number of sub‑arrays with a given sum.  
If we denote the prefix sum up to (but not including) index `i` as  

```
pref[i] = A[0] + A[1] + … + A[i‑1]    (pref[0] = 0)
```

then the sum of the sub‑array `A[l … r]` equals `pref[r+1] – pref[l]`.  
We need `pref[r+1] – pref[l] = K` → `pref[l] = pref[r+1] – K`.

So for each position `i` (which plays the role of `r+1`) we need to know how many previous
prefix sums equal `pref[i] – K`.  
We can count frequencies of prefix sums while scanning the array once:

1. Initialise a hash map `cnt` with `{0: 1}` because the empty prefix (sum 0) occurs once.  
2. Keep a running variable `cur` for the current prefix sum.  
3. For each element `x` in `A`  
   * update `cur += x`  
   * the number of sub‑arrays ending at the current position that sum to `K` is `cnt.get(cur‑K, 0)`; add this to the answer.  
   * increment `cnt[cur]` because this prefix sum is now seen one more time.  

The map stores how many times each prefix sum has appeared so far, allowing O(1) lookup.  
Scanning the whole array yields the total count.

---

## Solution  

```python
#!/usr/bin/env python3
"""
Count sub‑arrays with sum exactly K.

Algorithm:
    - Use prefix sums.
    - Maintain a hashmap (dictionary) that maps each prefix sum value
      to the number of times it has occurred so far.
    - For each new prefix sum 'cur', the number of valid sub‑arrays ending
      at the current index is the count of (cur - K) seen previously.
"""

import sys
from collections import defaultdict

def count_subarrays_with_sum_k(arr, K):
    """
    Returns the number of contiguous sub‑arrays whose sum equals K.
    """
    # frequency map of prefix sums; start with sum 0 occurring once
    freq = defaultdict(int)
    freq[0] = 1

    cur = 0          # current prefix sum
    ans = 0          # total answer

    for x in arr:
        cur += x                     # new prefix sum
        need = cur - K               # we need a previous prefix equal to this
        ans += freq.get(need, 0)     # add all occurrences of 'need'
        freq[cur] += 1               # record current prefix sum

    return ans

def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    arr = [int(next(it)) for _ in range(N)]

    result = count_subarrays_with_sum_k(arr, K)
    print(result)

if __name__ == "__main__":
    main()
```

The program reads from standard input, applies the linear‑time algorithm described
above, and prints the required count.

---

## Complexity  

- **Time:** `O(N)` – each array element is processed once, and all hashmap operations are average `O(1)`.  
- **Space:** `O(N)` in the worst case for the hashmap, because up to `N+1` distinct prefix sums may appear.

---

## Key Insight  

The number of sub‑arrays summing to `K` can be obtained by counting, for each prefix sum,
how many earlier prefix sums are exactly `K` less – a simple hashmap lookup makes this
`O(N)`.