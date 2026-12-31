## Problem  
Given an array **A** of **N** integers ( `1 ≤ N ≤ 2·10⁵` , `|A[i]| ≤ 10⁹` ), count how many **contiguous sub‑arrays** have a sum equal to **0**.  

A sub‑array is defined by a pair of indices `(l, r)` with `0 ≤ l ≤ r < N` and consists of the elements `A[l], A[l+1], … , A[r]`.  

Output the total number of zero‑sum sub‑arrays. The answer can be as large as `N·(N+1)/2`, so use a 64‑bit integer type.

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
|`5`<br>`1 -1 2 -2 3`|`3`|Zero‑sum sub‑arrays are `[1, -1]`, `[2, -2]` and `[1, -1, 2, -2]`.|
|`4`<br>`0 0 0 0`|`10`|Every sub‑array sums to 0. Number of sub‑arrays = 4·5/2 = 10.|
|`3`<br>`1 2 3`|`0`|No sub‑array sums to 0.|

---

## Approach  
The sum of a sub‑array `A[l…r]` can be expressed with prefix sums:

```
prefix[i] = A[0] + A[1] + … + A[i]      (prefix[-1] = 0)
sum(l, r) = prefix[r] – prefix[l‑1]
```

`sum(l, r) = 0` ⇔ `prefix[r] = prefix[l‑1]`.  
Thus a zero‑sum sub‑array exists whenever **two equal prefix sums appear** at different positions.  

Counting all such pairs reduces to:
1. Compute the running prefix sum while scanning the array once.
2. Keep a hash map `cnt` that stores how many times each prefix value has been seen so far (including the initial `0` before the first element).
3. For the current prefix value `p`, any previous occurrence of `p` forms a zero‑sum sub‑array ending at the current index. Therefore, add `cnt[p]` to the answer, then increment `cnt[p]`.

The algorithm is linear because each element is processed once and all map operations are O(1) average.

### Step‑by‑step  
1. Initialise `cnt = {0: 1}` (the empty prefix) and `ans = 0`, `cur = 0`.  
2. For each `x` in the array:  
   * `cur += x`   # current prefix sum  
   * `ans += cnt.get(cur, 0)` # add existing occurrences  
   * `cnt[cur] = cnt.get(cur, 0) + 1` # record this prefix  
3. After the loop, output `ans`.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Count zero‑sum sub‑arrays.

Algorithm:
    - Maintain a running prefix sum.
    - Use a dictionary to count how many times each prefix sum has appeared.
    - For each new prefix sum, the number of previously seen identical sums
      equals the number of zero‑sum sub‑arrays ending at the current index.
"""

import sys
from collections import defaultdict

def count_zero_sum_subarrays(arr):
    """Return the number of contiguous sub‑arrays with sum 0."""
    prefix_counts = defaultdict(int)
    prefix_counts[0] = 1          # empty prefix before the first element
    cur = 0
    ans = 0

    for x in arr:
        cur += x                  # current prefix sum
        ans += prefix_counts[cur] # all previous equal prefixes form zero‑sum sub‑arrays
        prefix_counts[cur] += 1   # record this prefix for future positions

    return ans

def main() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    a = list(map(int, data[1:1 + n]))
    print(count_zero_sum_subarrays(a))

if __name__ == "__main__":
    main()
```

The program reads the input format used in the examples (`N` followed by `N` integers) and prints the required count.

---

## Complexity  
- **Time:** `O(N)` – each array element is processed once, and dictionary look‑ups/inserts are `O(1)` on average.  
- **Space:** `O(N)` in the worst case – the dictionary may store a distinct prefix sum for every index (e.g., strictly increasing cumulative sums).

---

## Key Insight  
A sub‑array sums to zero exactly when its two bounding prefix sums are equal, so counting equal prefix sums gives the answer in linear time.