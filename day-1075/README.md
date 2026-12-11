# README

## Problem
Given an array `A` of **positive** integers and an integer `S`, find the length of the **smallest** contiguous sub‑array whose sum is **greater than or equal to** `S`.  
If there is no such sub‑array, output `0`.

**Input format**

```
N S               # N – number of elements (1 ≤ N ≤ 10⁶), S – target sum (1 ≤ S ≤ 10⁹)
A1 A2 … AN        # N positive integers (1 ≤ Ai ≤ 10⁶)
```

**Output format**

```
L                 # length of the minimal qualifying sub‑array, or 0 if none exists
```

The solution must run efficiently for the maximal constraints.

---

## Examples

### Example 1
```
Input
7 15
5 1 3 5 10 7 4

Output
2
```
The sub‑array `[10, 7]` (or `[5,10]`) has sum `≥ 15` and length `2`, which is minimal.

### Example 2
```
Input
5 100
1 2 3 4 5

Output
0
```
No contiguous sub‑array reaches a sum of `100`.

### Example 3
```
Input
8 11
1 2 3 4 5 6 7 8

Output
2
```
Sub‑array `[5,6]` (or `[6,5]`) sums to `11` and has length `2`.

---

## Approach
Because all array elements are **positive**, the sum of a window can only increase when we extend its right end and can only decrease when we shrink its left end. This monotonic behaviour lets us use a **sliding‑window (two‑pointer)** technique:

1. Initialise two pointers `left = 0`, `right = 0`, a running `current_sum = 0`, and `best = INF`.
2. Expand the window by moving `right` forward, adding `A[right]` to `current_sum`.
3. Whenever `current_sum ≥ S`, the window `[left … right]` already satisfies the requirement.  
   - Record its length `right - left + 1` and try to shrink the window from the left to possibly obtain a shorter valid sub‑array: subtract `A[left]` from `current_sum` and increment `left`.
   - Keep shrinking while the condition still holds.
4. Continue moving `right` until the end of the array.
5. If `best` stayed `INF`, no sub‑array satisfied the condition → answer `0`; otherwise output `best`.

The algorithm visits each element at most twice (once when `right` moves forward, once when `left` moves forward), guaranteeing linear time.

---

## Solution
```python
#!/usr/bin/env python3
"""
Minimal length sub‑array with sum ≥ S.

Author: OpenAI ChatGPT
"""

import sys

def min_subarray_len(arr, target):
    """
    Returns the minimal length of a contiguous sub‑array whose sum is
    at least target. If none exists, returns 0.
    """
    n = len(arr)
    left = 0
    cur_sum = 0
    best = n + 1          # sentinel larger than any possible answer

    for right in range(n):
        cur_sum += arr[right]

        # shrink from the left while we already satisfy the target
        while cur_sum >= target:
            best = min(best, right - left + 1)
            cur_sum -= arr[left]
            left += 1

    return 0 if best == n + 1 else best


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    S = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    ans = min_subarray_len(A, S)
    print(ans)


if __name__ == "__main__":
    solve()
```

**Explanation of the code**
* `min_subarray_len` implements the sliding‑window described above.
* The outer `for` loop moves the right pointer, the inner `while` loop moves the left pointer as long as the current window already meets the sum requirement.
* `best` stores the smallest length seen so far; if it never changes we return `0`.

---

## Complexity
- **Time:** `O(N)` – each array element is added to the window once (`right` moves forward) and removed at most once (`left` moves forward).
- **Space:** `O(1)` – only a few integer variables are used regardless of `N`.

---

## Key Insight
Because all numbers are positive, a contiguous window’s sum is monotonic with respect to its boundaries, allowing a linear‑time sliding‑window that shrinks the left side as soon as the sum meets the target.