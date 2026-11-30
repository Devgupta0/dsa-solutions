## Problem
Given an array `A` of `N` integers and an integer `K`, count how many **contiguous sub‑arrays** have a sum exactly equal to `K`.

- A sub‑array is a sequence of one or more consecutive elements of `A`.
- The answer can be large; you may output it as a normal integer (no modulo required).

**Input**

```
N K
A1 A2 … AN
```

- `1 ≤ N ≤ 200 000`
- `|Ai|, |K| ≤ 10^9`

**Output**

A single integer – the number of sub‑arrays whose sum equals `K`.

---

## Examples
```
Input
5 5
1 2 3 4 5
Output
2
```
Explanation: The sub‑arrays `[2, 3]` and `[5]` sum to 5.

```
Input
6 0
1 -1 2 -2 3 -3
Output
4
```
Explanation: Sub‑arrays `[1, -1]`, `[2, -2]`, `[3, -3]`, and the empty prefix‑difference `[]` (i.e., the whole array sum is 0) give sum 0.

```
Input
4 10
5 5 5 5
Output
3
```
Explanation: Sub‑arrays `[5,5]` (positions 1‑2), `[5,5]` (2‑3) and `[5,5]` (3‑4) each sum to 10.

---

## Approach
1. **Prefix sums** – let `pref[i]` be the sum of the first `i` elements (`pref[0] = 0`).  
   The sum of a sub‑array `A[l…r]` equals `pref[r+1] - pref[l]`.

2. We need `pref[r+1] - pref[l] = K` → `pref[l] = pref[r+1] - K`.  
   While scanning the array from left to right we can count, for each new prefix sum `cur`, how many earlier prefix sums equal `cur - K`.

3. Maintain a hash map `cnt` where `cnt[x]` is the number of times a prefix sum `x` has appeared so far.  
   - Initialise `cnt[0] = 1` because the empty prefix (sum 0) is available before processing any element.
   - For each element `a`:
     * Update the running prefix sum `cur += a`.
     * Add `cnt.get(cur - K, 0)` to the answer (all previous positions that create a sub‑array ending here with sum K).
     * Increment `cnt[cur]`.

4. The scan is linear; each lookup/insertion in the hash map is *average* O(1).

---

## Solution
```python
# Count sub‑arrays with sum equal to K
# Works in O(N) time and O(N) extra space

import sys
from collections import defaultdict

def count_subarrays_with_sum_k(arr, k):
    """
    Returns the number of contiguous sub‑arrays whose elements sum to k.
    """
    prefix_counts = defaultdict(int)
    prefix_counts[0] = 1          # empty prefix
    cur_sum = 0
    ans = 0

    for a in arr:
        cur_sum += a
        # Sub‑arrays ending at current position with sum k
        ans += prefix_counts.get(cur_sum - k, 0)
        # Record current prefix sum for future positions
        prefix_counts[cur_sum] += 1

    return ans

def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]
    print(count_subarrays_with_sum_k(arr, k))

if __name__ == "__main__":
    main()
```

---

## Complexity
- **Time:** `O(N)` – each array element is processed once, and hash‑map operations are amortised constant time.
- **Space:** `O(N)` – in the worst case all prefix sums are distinct, storing up to `N+1` entries in the dictionary.

---

## Key Insight
The sum of any sub‑array can be expressed as the difference of two prefix sums; counting matching prefix‑sum pairs with a hash map yields a linear‑time solution.