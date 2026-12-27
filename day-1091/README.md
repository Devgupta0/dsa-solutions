## Problem  

Given an array `A` of `N` integers (which may be positive, zero or negative) and an integer `K`, find the length of the longest **contiguous** sub‑array whose sum is **at most** `K`.  

If no sub‑array satisfies the condition, output `0`.

**Input format** (read from standard input)  

```
N K
A1 A2 … AN
```

* `1 ≤ N ≤ 2·10⁵`  
* `‑10⁹ ≤ Ai ≤ 10⁹`  
* `‑10¹⁸ ≤ K ≤ 10¹⁸`

**Output format** (write to standard output)  

```
L
```

where `L` is the maximum length of a sub‑array with sum ≤ `K`.

---

## Examples  

```
Input
5 7
2 1 3 4 2

Output
3
```
*The sub‑array `[2,1,3]` (sum = 6) or `[1,3,4]` (sum = 8 > 7) is not allowed, so the longest valid length is `3`.*

```
Input
4 0
-1 -2 -3 -4

Output
4
```
*All sums are ≤ 0, therefore the whole array is valid.*

```
Input
3 5
6 7 8

Output
0
```
*Every element is larger than `K`, so no sub‑array qualifies.*

---

## Approach  

The task is to locate the longest window `[l, r]` (inclusive) whose sum does not exceed `K`.  
Because the array can contain negative numbers, a naive two‑pointer “shrink‑only‑when‑overflow” technique is **not** sufficient – a negative element could later bring the sum back under the limit without moving the left pointer.

The classic solution is to use a **prefix‑sum + monotonic queue** (also known as the “deque trick” for longest sub‑array with sum ≤ K).  

1. Compute the prefix sums `P[0] = 0`, `P[i] = A₁ + … + Aᵢ` for `i = 1 … N`.  
2. For each index `i` we need the smallest earlier index `j` (`j < i`) such that  
   `P[i] - P[j] ≤ K`  →  `P[j] ≥ P[i] - K`.  
   The farther left `j` is, the longer the sub‑array `i‑j`.  
3. Maintain a deque of candidate indices `j` in **increasing order of prefix sum**.  
   * When moving to a new `i`, discard indices from the front while they satisfy the condition `P[i] - P[deque[0]] ≤ K`; the first such `j` gives the longest possible length ending at `i`.  
   * Before inserting `i` into the deque, remove indices from the back whose prefix sum is **greater or equal** to `P[i]`; they will never be optimal for future positions because a later smaller (or equal) prefix sum dominates them.  

Scanning the array once while maintaining the deque yields the answer in linear time.

---

## Solution  
```python
#!/usr/bin/env python3
import sys
from collections import deque

def longest_subarray_le_k(arr, K):
    """
    Returns the maximum length of a contiguous sub‑array with sum ≤ K.
    """
    n = len(arr)
    # Prefix sums: P[0] = 0, P[i] = sum of first i elements
    prefix = [0] * (n + 1)
    for i in range(1, n + 1):
        prefix[i] = prefix[i - 1] + arr[i - 1]

    dq = deque()          # stores indices of prefix sums, increasing by value
    max_len = 0

    for i in range(n + 1):
        # 1) Find the earliest j that makes the sub‑array sum ≤ K
        while dq and prefix[i] - prefix[dq[0]] <= K:
            # this j gives a valid sub‑array; its length is i - j
            max_len = max(max_len, i - dq[0])
            dq.popleft()   # later j's will give shorter lengths, so discard

        # 2) Maintain monotonicity of prefix sums in the deque
        while dq and prefix[dq[-1]] >= prefix[i]:
            dq.pop()

        dq.append(i)

    return max_len

def main() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    ans = longest_subarray_le_k(A, K)
    print(ans)

if __name__ == "__main__":
    main()
```

The program follows exactly the algorithm described above and conforms to the required input / output format.

---

## Complexity  

- **Time:** `O(N)` – each index is inserted into and removed from the deque at most once.  
- **Space:** `O(N)` for the prefix‑sum array; the deque itself holds at most `N+1` indices, so overall `O(N)` auxiliary space.

---

## Key Insight  

By turning the problem into a prefix‑sum inequality `P[i] - P[j] ≤ K` and keeping a monotonic deque of candidate `P[j]`, we can obtain the longest valid sub‑array in a single linear pass.