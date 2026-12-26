## Problem  

Given an array `A` of `N` positive integers and an integer `K`, count the number of **contiguous sub‑arrays** (i.e. sub‑segments) whose **product of all elements is strictly smaller than `K`**.

* If `K ≤ 1` there is no valid sub‑array because all elements are positive.  
* `1 ≤ N ≤ 10^5`  
* `1 ≤ A[i] ≤ 10^5`  
* `1 ≤ K ≤ 10^9`

Return the count as a 64‑bit integer (the answer can be up to `N·(N+1)/2`).

---

## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `N = 5, K = 100`<br>`A = [10, 5, 2, 6, 1]` | `12` | The valid sub‑arrays are:<br>`[10]`, `[5]`, `[2]`, `[6]`, `[1]`, `[10,5]`, `[5,2]`, `[2,6]`, `[6,1]`, `[5,2,6]`, `[2,6,1]`, `[5,2,6,1]`. |
| `N = 3, K = 2`<br>`A = [1, 1, 1]` | `6` | Every sub‑array has product `1 < 2`. There are `3·4/2 = 6` of them. |
| `N = 4, K = 1`<br>`A = [1, 2, 3, 4]` | `0` | Since `K ≤ 1` no positive‑product sub‑array can satisfy the condition. |

---

## Approach  

The product of a sliding window of positive numbers grows when we extend the window to the right and shrinks when we move the left border to the right.  
This monotonic behaviour allows a **two‑pointer (sliding‑window)** technique:

1. Keep two indices `left` and `right` (both start at `0`).  
2. Maintain the product `prod` of the current window `A[left … right‑1]`.  
3. Expand the window by moving `right` one step at a time and multiply `prod` by `A[right]`.  
4. While `prod ≥ K` the window is invalid – shrink it from the left: divide `prod` by `A[left]` and increment `left`.  
5. After the inner loop finishes, **all** sub‑arrays that end at `right` and start anywhere between `left` and `right` are valid. Their count is `right - left + 1`. Add this to the answer.  
6. Continue until `right` reaches the end of the array.

The algorithm never moves a pointer backwards, each element is multiplied into `prod` once and divided out once, giving linear time.

Edge case: if `K ≤ 1` we can return `0` immediately because even the smallest possible product (`1`) is not `< K`.

---

## Solution  

```python
# ------------------------------------------------------------
#  Count sub‑arrays with product less than K
#  ------------------------------------------------------------
#  The solution follows the sliding‑window approach described
#  in the README.  It runs in O(N) time and O(1) extra space.
# ------------------------------------------------------------

import sys

def count_subarrays_product_less_than_k(arr, k):
    """
    Returns the number of contiguous sub‑arrays whose product < k.
    arr : list[int]   (positive integers)
    k   : int         (target product)
    """
    # No sub‑array can satisfy the condition when k <= 1
    if k <= 1:
        return 0

    left = 0               # left border of the window
    prod = 1               # product of elements in the current window
    answer = 0

    for right, value in enumerate(arr):
        prod *= value                     # extend window to the right

        # Shrink from the left while product is too large
        while prod >= k and left <= right:
            prod //= arr[left]            # all numbers are ints > 0
            left += 1

        # All windows that end at 'right' and start at any index
        # between 'left' and 'right' are valid.
        answer += right - left + 1

    return answer


def solve() -> None:
    """
    Reads input from stdin.
    Expected format:
        N K
        a1 a2 ... aN
    Prints the answer.
    """
    data = sys.stdin.read().strip().split()
    if not data:
        return

    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]

    ans = count_subarrays_product_less_than_k(arr, k)
    print(ans)


if __name__ == "__main__":
    solve()
```

---

## Complexity  

- **Time:** `O(N)` – each array element is processed a constant number of times (once when `right` moves forward, at most once when `left` moves forward).  
- **Space:** `O(1)` – only a few integer variables are kept regardless of `N`.

---

## Key Insight  

The product of a window of positive numbers is monotonic with respect to its borders, allowing a linear two‑pointer scan that counts all valid sub‑arrays on the fly.