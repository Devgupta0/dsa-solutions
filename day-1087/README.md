## Problem  

You are given an array `A` of `N` positive integers and an integer `K`.  
A **subarray** is a contiguous segment of `A`.  

Count the number of subarrays whose sum is **strictly less** than `K`.  
Return the count as a 64‑bit integer (the answer can be larger than `2³¹‑1`).  

**Input format (for a single test case)**  

```
N K
A1 A2 … AN
```

* `1 ≤ N ≤ 200 000`
* `1 ≤ Ai ≤ 10⁹`
* `1 ≤ K ≤ 10¹⁸`

**Output format**  

```
answer
```

The solution must run in `O(N)` time and `O(1)` additional memory.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5 8`<br>`1 2 3 4 5` | `10` | All subarrays with sum `< 8` are: `[1]`, `[2]`, `[3]`, `[4]`, `[1,2]`, `[2,3]`, `[3,4]`, `[1,2,3]`, `[2,3,4]`, `[1,2,3,4]`. |
| `3 4`<br>`5 1 2` | `2` | Only `[1]` and `[2]` have sum `< 4`. |
| `6 100`<br>`10 20 30 40 50 60` | `15` | Every possible subarray (there are `N·(N+1)/2 = 21`) except the three that contain `60` together with any other element exceed `100`. |



## Approach  

The array contains only positive numbers, therefore the sum of a sliding window **never decreases** when we extend the window to the right.  
This monotonicity lets us use a two‑pointer (sliding‑window) technique:

1. Keep two indices `left` and `right` (`right` is the current end of the window) and the sum of the window `curr`.
2. Move `right` from `0` to `N‑1`, adding `A[right]` to `curr`.
3. While `curr ≥ K`, shrink the window from the left: subtract `A[left]` and increment `left`.
4. After the shrinking loop, the window `[left … right]` is the **longest** subarray ending at `right` whose sum is `< K`.  
   Every subarray that ends at `right` and starts anywhere between `left` and `right` (inclusive) also satisfies the condition.  
   There are `right - left + 1` such subarrays; add this amount to the answer.
5. Continue until `right` reaches the end of the array.

Because each element is added to `curr` once and removed once, the total work is linear.



## Solution  

```python
#!/usr/bin/env python3
"""
Count subarrays with sum strictly less than K.
Two‑pointer (sliding window) solution – O(N) time, O(1) extra space.
"""

import sys

def count_subarrays_less_than_k(arr, K):
    """Return the number of subarrays whose sum < K."""
    n = len(arr)
    left = 0               # left boundary of the current window
    curr_sum = 0           # sum of elements in [left, right]
    answer = 0

    for right in range(n):
        curr_sum += arr[right]          # extend window to the right

        # shrink from the left while sum is too large
        while left <= right and curr_sum >= K:
            curr_sum -= arr[left]
            left += 1

        # all subarrays ending at `right` and starting at any index
        # between left..right are valid
        answer += (right - left + 1)

    return answer


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    K = int(next(it))
    A = [int(next(it)) for _ in range(N)]

    ans = count_subarrays_less_than_k(A, K)
    print(ans)


if __name__ == "__main__":
    solve()
```

The program reads the input, applies the sliding‑window routine, and prints the required count.  
All operations use Python's built‑in arbitrary‑precision integers, so the 64‑bit guarantee is satisfied automatically.



## Complexity  

- **Time:** `O(N)` – each array element is added to the window once and removed at most once.
- **Space:** `O(1)` – only a few integer variables are stored regardless of `N`.



## Key Insight  

Because all numbers are positive, a growing right end can only increase the window sum, so a sliding window that contracts from the left whenever the sum reaches `K` enumerates all valid subarrays in linear time.