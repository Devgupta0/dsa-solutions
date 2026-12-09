## Problem  

Given an array `nums` of **positive** integers and an integer `K`, return the number of (contiguous) sub‑arrays where the product of all the elements in the sub‑array is **strictly less** than `K`.

Formally, count the pairs of indices `(l, r)` (`0 ≤ l ≤ r < len(nums)`) such that  

```
nums[l] * nums[l+1] * … * nums[r] < K
```

If `K <= 1` there is no valid sub‑array because every element is at least `1`.

**Constraints** (typical for the original problem, but any reasonable limits are fine):

* `1 ≤ len(nums) ≤ 10⁵`
* `1 ≤ nums[i] ≤ 1000`
* `0 ≤ K ≤ 10⁹`

The algorithm must run in **O(N)** time.



## Examples  

| nums                 | K   | Output | Explanation                                                                 |
|----------------------|-----|--------|-----------------------------------------------------------------------------|
| `[10, 5, 2, 6]`      | 100 | 8      | The 8 sub‑arrays are `[10]`, `[5]`, `[2]`, `[6]`, `[5,2]`, `[2,6]`, `[5,2,6]`, `[10,5,2]`. |
| `[1, 2, 3]`          | 0   | 0      | No product can be `< 0`.                                                    |
| `[1, 1, 1]`          | 2   | 6      | All possible sub‑arrays (3 of length 1, 2 of length 2, 1 of length 3).      |



## Approach  

The product grows (or stays the same) when we extend a window to the right, and it shrinks when we move the left border forward.  
This monotonic behaviour lets us use a **sliding window** (two‑pointer) technique:

1. Keep a window `[left, right]` whose product is always `< K`.  
2. Expand `right` one step at a time, multiplying `nums[right]` into the current product.  
3. While the product `≥ K`, move `left` forward, dividing out `nums[left]` each time.  
4. After the inner loop finishes, the window `[left, right]` is the longest suffix ending at `right` that satisfies the condition.  
   Every sub‑array that ends at `right` and starts anywhere between `left` and `right` (inclusive) is valid.  
   Hence, add `right - left + 1` to the answer.  

The process touches each element at most twice (once when `right` moves, once when `left` moves), giving linear time.



### Step‑by‑step  

```
if K <= 1: return 0
prod = 1
left = 0
ans = 0
for right in range(len(nums)):
    prod *= nums[right]                # extend window
    while prod >= K:                   # shrink until valid
        prod //= nums[left]
        left += 1
    ans += right - left + 1            # all windows ending at right
return ans
```

All operations are O(1), and the loops together run O(N).



## Solution  

```python
# full working Python solution with comments
def num_subarray_product_less_than_k(nums, k):
    """
    Returns the number of contiguous sub‑arrays where the product of the
    elements is strictly less than k.

    Parameters
    ----------
    nums : List[int]
        List of positive integers.
    k : int
        Threshold value.

    Returns
    -------
    int
        Count of qualifying sub‑arrays.
    """
    # Edge case: if k <= 1 no positive product can be smaller
    if k <= 1:
        return 0

    prod = 1          # product of the current window
    left = 0          # left border of the window
    count = 0         # answer accumulator

    for right, val in enumerate(nums):
        prod *= val                     # expand the window to the right

        # shrink from the left while the product is too large
        while prod >= k and left <= right:
            prod //= nums[left]         # remove nums[left] from product
            left += 1

        # all sub‑arrays ending at `right` and starting anywhere between
        # `left` and `right` are valid
        count += right - left + 1

    return count


# ------------------------------------------------------------
# Example usage (can be removed when submitting to an online judge)
if __name__ == "__main__":
    print(num_subarray_product_less_than_k([10, 5, 2, 6], 100))   # → 8
    print(num_subarray_product_less_than_k([1, 2, 3], 0))        # → 0
    print(num_subarray_product_less_than_k([1, 1, 1], 2))        # → 6
```

The function follows exactly the algorithm described above and conforms to the required `O(N)` time bound.



## Complexity  

- **Time:** `O(N)` – each array element is processed at most twice (once by `right`, once by `left`).  
- **Space:** `O(1)` – only a few integer variables are used regardless of input size.



## Key Insight  

Maintain a sliding window whose product stays below `K`; the number of valid sub‑arrays ending at each position is simply the window’s length.