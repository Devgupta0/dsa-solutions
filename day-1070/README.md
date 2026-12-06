## Problem  

You are given an array `A` of `N` non‑negative integers and an integer `S`.  
Find the length of the longest **contiguous** sub‑array whose sum is **≤ S**.  
If no such sub‑array exists (i.e., every element is larger than `S`), output `0`.

**Input**  

```
N S
A1 A2 … AN
```

* `1 ≤ N ≤ 2·10⁵`
* `0 ≤ Ai ≤ 10⁹`
* `0 ≤ S ≤ 10¹⁵`

**Output**  

A single integer – the maximum possible length.

---

## Examples  

```
Input
7 8
2 1 5 1 3 2 1

Output
4
```
*The sub‑array `[2,1,5]` has sum 8 (length 3) and `[1,3,2,1]` has sum 7 (length 4). The longest valid length is 4.*

```
Input
5 3
4 5 6 7 8

Output
0
```
*Every single element exceeds `S = 3`; therefore no valid sub‑array exists.*

```
Input
6 10
1 2 3 4 5 6

Output
4
```
*The sub‑array `[1,2,3,4]` sums to 10 (length 4). Any longer sub‑array would have a sum > 10.*

---

## Approach  

Because all array elements are **non‑negative**, increasing the right end of a window can only increase its sum, and moving the left end forward can only decrease it. This monotonic behaviour allows a **two‑pointer / sliding‑window** technique:

1. Initialise two pointers `left = 0` and `right = 0`, a running sum `cur = 0`, and `best = 0`.
2. Expand the window by moving `right` forward:
   * Add `A[right]` to `cur`.
   * While `cur > S`, shrink the window from the left:
     * Subtract `A[left]` from `cur` and increment `left`.
3. After the inner loop, the window `[left, right]` satisfies `sum ≤ S`.  
   Update `best = max(best, right - left + 1)`.
4. Continue until `right` reaches the end of the array.
5. `best` is the answer (or `0` if never updated).

The algorithm processes each element at most twice (once when `right` visits it, once when `left` removes it), giving linear time.

---

## Solution  
```python
#!/usr/bin/env python3
"""
Longest sub‑array with sum ≤ S

Sliding‑window solution for non‑negative arrays.
"""

import sys

def longest_subarray_len(arr, S):
    """Return the maximum length of a contiguous sub‑array with sum ≤ S."""
    left = 0
    cur_sum = 0
    best = 0

    for right, val in enumerate(arr):
        cur_sum += val                     # expand window to the right

        # shrink from the left while sum exceeds S
        while cur_sum > S and left <= right:
            cur_sum -= arr[left]
            left += 1

        # now sum ≤ S, update answer
        best = max(best, right - left + 1)

    return best


def main() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    S = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    ans = longest_subarray_len(A, S)
    print(ans)


if __name__ == "__main__":
    main()
```

The code follows exactly the steps described above and includes helpful comments for readability.

---

## Complexity  

- **Time:** `O(N)` – each array element is added to the window once and removed at most once.  
- **Space:** `O(1)` – only a few integer variables are used irrespective of `N`.

---

## Key Insight  

Because the array contains only non‑negative numbers, a sliding window can be expanded and contracted greedily while maintaining the sum constraint, yielding a linear‑time solution.