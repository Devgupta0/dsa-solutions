## Problem  

Given an array `A` of `N` integers (the elements may be positive, negative or zero), find the **maximum possible sum** of a **non‑empty contiguous sub‑array** of `A`.  

A *sub‑array* is a sequence of consecutive elements `A[l], A[l+1], …, A[r]` with `0 ≤ l ≤ r < N`.  
Return the largest sum among all such sub‑arrays.

**Input**  
- The first line contains a single integer `N` – the size of the array.  
- The second line contains `N` space‑separated integers `A[0] … A[N‑1]`.

**Output**  
- A single integer – the maximum sub‑array sum.

**Constraints**  
- `1 ≤ N ≤ 10⁶`  
- `-10⁹ ≤ A[i] ≤ 10⁹`  

The solution must run in `O(N)` time and `O(1)` extra memory.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `5`<br>`-2 1 -3 4 -1` | `4` | The best sub‑array is `[4]` with sum 4. |
| `8`<br>`-1 2 3 -2 5 -3 2 2` | `9` | Sub‑array `[2,3,-2,5]` has sum 8, but `[2,3,-2,5,-3,2,2]` has sum 9, which is maximal. |
| `3`<br>`-5 -2 -7` | `-2` | All numbers are negative, so we pick the largest single element `-2`. |



## Approach  

The classic **Kadane’s algorithm** solves this problem in a single left‑to‑right pass.

1. Keep two variables while scanning the array:  
   - `current` – the maximum sum of a sub‑array that **must end** at the current position.  
   - `best` – the maximum sum seen so far over all positions.
2. When we move to a new element `x`, we can either  
   - extend the previous sub‑array (`current + x`), or  
   - start a new sub‑array at `x`.  
   The better choice is `current = max(x, current + x)`.
3. Update `best = max(best, current)` after processing each element.
4. After the loop, `best` holds the answer.

The algorithm works because any optimal sub‑array either starts at the first element or at a position where extending the previous sum would make it smaller than the element itself. By maintaining the best prefix ending at each index we guarantee that the global optimum is captured.



## Solution  
```python
#!/usr/bin/env python3
"""
Maximum Sub‑array Sum (Kadane's algorithm)

Given an integer array A, returns the maximum sum over all non‑empty
contiguous sub‑arrays.
"""

import sys

def max_subarray_sum(arr):
    """Return the maximum sub‑array sum using Kadane's algorithm."""
    # Initialise both variables with the first element.
    current = best = arr[0]

    # Process the rest of the array.
    for x in arr[1:]:
        # Either extend the previous sub‑array or start fresh at x.
        current = max(x, current + x)
        # Keep the best value seen so far.
        best = max(best, current)

    return best

def main():
    data = sys.stdin.read().strip().split()
    if not data:
        return
    n = int(data[0])
    # Convert the next n tokens to integers.
    a = list(map(int, data[1:1 + n]))
    # According to constraints n >= 1, so a is non‑empty.
    ans = max_subarray_sum(a)
    print(ans)

if __name__ == "__main__":
    main()
```

*The script reads from standard input, computes the answer with Kadane’s algorithm, and prints the result.*



## Complexity  

- **Time:** `O(N)` – each element is visited exactly once.  
- **Space:** `O(1)` – only a few scalar variables are used regardless of `N`.



## Key Insight  

The optimal sub‑array either continues the previous best prefix or starts anew at the current element; tracking this locally with two variables yields a linear‑time solution.