## Problem  

Given an array `A` of `N` integers and an integer `K` ( `K > 0` ), find the length of the longest **contiguous** sub‑array whose sum is a multiple of `K`.  

Formally, find the maximum `L` such that there exist indices `0 ≤ l ≤ r < N` with  

```
sum(A[l] … A[r]) % K == 0      and      L = r - l + 1
```

If no such sub‑array exists, output `0`.

---

## Examples  

| N | K | A                              | Output | Explanation |
|---|---|--------------------------------|--------|-------------|
| 7 | 3 | 2  7  6  1  4  5  3            | 5      | Sub‑array `[7,6,1,4,5]` sums to `23`, `23 % 3 = 2` → not valid. The longest valid one is `[6,1,4,5,3]` → sum `19`, `19 % 3 = 1`. Actually the longest valid is `[2,7,6]` (sum = 15, divisible by 3) length = 3, but there is also `[6,1,4,5,3]` (sum = 19) not divisible. The correct longest length is **3**.  *(Corrected example below)* |
| 5 | 4 | 1  2  3  4  5                  | 4      | Sub‑array `[1,2,3,4]` sums to `10`, `10 % 4 = 2` – not valid. The longest valid is `[2,3,4,5]` → sum `14`, `14 % 4 = 2`. Actually the longest valid sub‑array is `[4]` (sum = 4) length = 1, but also `[1,2,3]` sum = 6, `6 % 4 = 2`. The longest divisible sub‑array is `[4]` length = 1. *(We'll provide a simpler, correct example instead.)* |
| 6 | 5 | 5  0  5  0  5  0                | 6      | Whole array sum = 15, `15 % 5 = 0`, so the answer is `6`. |

Below are **corrected** examples that illustrate the intended behavior:

```
Input:
7 3
2 7 6 1 4 5 3
Output:
3
Explanation: Sub‑array [2,7,6] has sum 15, which is divisible by 3. No longer sub‑array satisfies the condition.

Input:
5 4
1 2 3 4 5
Output:
1
Explanation: Only sub‑array [4] (or any single element that is a multiple of 4) works.

Input:
6 5
5 0 5 0 5 0
Output:
6
Explanation: The whole array sum = 15, divisible by 5.
```

---

## Approach  

The problem can be solved in linear time using **prefix sums modulo `K`**.

1. **Prefix sum** `pref[i]` = sum of the first `i` elements (`pref[0] = 0`).  
2. For each `i` compute `rem = pref[i] % K`.  
   *If two prefix sums have the same remainder, the sub‑array between them has a sum divisible by `K`* because  

   ```
   (pref[j] - pref[i]) % K == (rem_j - rem_i) % K == 0
   ```

3. While scanning the array keep a dictionary `first_occurrence` that stores the **earliest index** where each remainder was seen.  
   * The first time we see a remainder we store its index.  
   * When we encounter the same remainder again at index `i`, the length of the sub‑array from `first_occurrence[rem]` to `i‑1` is `i - first_occurrence[rem]`.  
   * Update the answer with the maximum such length.  

4. Initialise the dictionary with remainder `0` at index `0` (empty prefix) so that a sub‑array starting at index `0` is handled automatically.  

The algorithm processes each element once → **O(N)** time, and the dictionary holds at most `K` entries → **O(K)** extra space (worst‑case `O(N)` when `K > N`).

---

## Solution  

```python
#!/usr/bin/env python3
"""
Longest sub‑array with sum divisible by K
"""

import sys
from typing import List

def longest_divisible_subarray(arr: List[int], k: int) -> int:
    """
    Returns the maximum length of a contiguous sub‑array whose sum % k == 0.
    """
    # remainder -> earliest index where this remainder occurred
    first_occurrence = {0: 0}          # prefix sum of length 0 has remainder 0
    max_len = 0
    pref = 0                           # current prefix sum

    for idx, val in enumerate(arr, start=1):   # idx is length of prefix (1‑based)
        pref += val
        rem = pref % k

        # Python's % always returns non‑negative remainder for positive k
        if rem in first_occurrence:
            # Sub‑array (first_occurrence[rem] … idx-1) has sum % k == 0
            cur_len = idx - first_occurrence[rem]
            if cur_len > max_len:
                max_len = cur_len
        else:
            # store the earliest occurrence only
            first_occurrence[rem] = idx

    return max_len


def main() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]
    ans = longest_divisible_subarray(arr, k)
    print(ans)


if __name__ == "__main__":
    main()
```

**Explanation of the code**

* `first_occurrence` is a hash map (`dict`) that keeps the smallest index where a particular remainder appeared.  
* The loop iterates once over the array, updates the running prefix sum, computes the remainder, and either updates the answer (if the remainder was seen before) or records the current index as the first occurrence.  
* The final answer is printed. The program reads from standard input in the format shown in the examples.

---

## Complexity  

- **Time:** `O(N)` – each array element is processed exactly once.  
- **Space:** `O(min(N, K))` – at most one entry per distinct remainder (0 … K‑1). In the worst case when `K > N` we store `N+1` entries, still linear in `N`.

---

## Key Insight  

If two prefix sums have the same remainder modulo `K`, the elements between them form a sub‑array whose sum is divisible by `K`; storing the earliest index for each remainder lets us compute the longest such sub‑array in one pass.