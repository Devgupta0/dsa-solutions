# Custom Problem – Sliding Window with Bounded Difference  

## Problem  
Given an array `A` of `N` integers and an integer `D`, find the length of the longest **contiguous** sub‑array such that  

```
max(subarray) – min(subarray) ≤ D
```

In other words, the difference between the largest and the smallest element inside the sub‑array must not exceed `D`.  

**Input**  
- The first line contains two integers `N` and `D` (`1 ≤ N ≤ 2·10⁵`, `0 ≤ D ≤ 10⁹`).  
- The second line contains `N` space‑separated integers `A₁ … A_N` (`|A_i| ≤ 10⁹`).  

**Output**  
- A single integer: the maximum possible length of a sub‑array satisfying the condition.  

If no sub‑array satisfies the condition (which can only happen when `N = 0`), output `0`.  

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `7 3`<br>`1 5 2 4 6 2 1` | `4` | The sub‑array `[2,4,6,2]` has max = 6, min = 2, difference = 4 > 3, so it's invalid. The longest valid sub‑array is `[2,4,2,1]` (indices 3‑6) with max = 4, min = 1, diff = 3, length = 4. |
| `5 0`<br>`4 4 4 4 4` | `5` | All elements are equal, so the whole array is valid. |
| `6 2`<br>`1 3 5 7 9 11` | `2` | Any two consecutive numbers differ by 2, which meets the bound. No longer sub‑array works. |

---

## Approach  
The condition depends only on the **minimum** and **maximum** values inside the current window.  
We can slide a window `[L, R]` from left to right while keeping track of the current minimum and maximum in **O(1)** time using two monotonic deques:

1. **Monotonic max‑deque** – stores indices of elements in decreasing order; the front always holds the index of the current window’s maximum.  
2. **Monotonic min‑deque** – stores indices in increasing order; the front always holds the index of the current window’s minimum.

While extending the right end `R`:
* Insert `A[R]` into both deques, discarding elements that break monotonicity.  
* If `max – min > D`, the window is too wide: move the left pointer `L` forward until the condition holds again. While moving `L`, remove its index from the fronts of the deques if they equal `L`.  

During the process, after each successful expansion we update the answer with `R‑L+1`. Because each array element is inserted and removed at most once from each deque, the total work is linear.

**Step‑by‑step algorithm**

```
initialize L = 0, answer = 0
create empty deque maxDQ, minDQ

for R from 0 to N‑1:
    # insert A[R] into max deque (decreasing)
    while maxDQ not empty and A[R] >= A[maxDQ.back]:
        maxDQ.pop_back()
    maxDQ.push_back(R)

    # insert A[R] into min deque (increasing)
    while minDQ not empty and A[R] <= A[minDQ.back]:
        minDQ.pop_back()
    minDQ.push_back(R)

    # shrink window while condition violated
    while A[maxDQ.front] - A[minDQ.front] > D:
        if maxDQ.front == L: maxDQ.pop_front()
        if minDQ.front == L: minDQ.pop_front()
        L += 1          # move left border

    # now window [L, R] is valid
    answer = max(answer, R - L + 1)

print answer
```

---

## Solution  
```python
# full working Python solution with comments
import sys
from collections import deque

def longest_subarray_with_bounded_diff(arr, D):
    """
    Returns the length of the longest contiguous sub‑array where
    max(subarray) - min(subarray) <= D.
    """
    n = len(arr)
    if n == 0:
        return 0

    max_dq = deque()   # stores indices, values decreasing
    min_dq = deque()   # stores indices, values increasing

    left = 0
    best = 0

    for right in range(n):
        # ---- maintain max deque (decreasing) ----
        while max_dq and arr[right] >= arr[max_dq[-1]]:
            max_dq.pop()
        max_dq.append(right)

        # ---- maintain min deque (increasing) ----
        while min_dq and arr[right] <= arr[min_dq[-1]]:
            min_dq.pop()
        min_dq.append(right)

        # ---- shrink left side while constraint is broken ----
        while arr[max_dq[0]] - arr[min_dq[0]] > D:
            # remove leftmost element from deques if it is leaving the window
            if max_dq[0] == left:
                max_dq.popleft()
            if min_dq[0] == left:
                min_dq.popleft()
            left += 1   # move window start

        # ---- update answer ----
        current_len = right - left + 1
        if current_len > best:
            best = current_len

    return best


def solve() -> None:
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    N = int(next(it))
    D = int(next(it))
    A = [int(next(it)) for _ in range(N)]
    ans = longest_subarray_with_bounded_diff(A, D)
    print(ans)


if __name__ == "__main__":
    solve()
```

---

## Complexity  
- **Time:** `O(N)` – each index is pushed and popped at most once from both deques, giving linear work.  
- **Space:** `O(N)` in the worst case for the deques (when the window never shrinks, both deques may hold up to `N` indices). The algorithm otherwise uses only `O(1)` extra variables.

---

## Key Insight  
Maintain the current window’s minimum and maximum with two monotonic deques, allowing the window to be expanded and contracted in amortized `O(1)` time.