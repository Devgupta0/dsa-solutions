## Problem  

Given an array `A` of `N` integers and an integer `K`, find the length of the longest **contiguous** sub‑array whose sum is divisible by `K`.  
If no such sub‑array exists, output `0`.

* `1 ≤ N ≤ 2·10⁵`  
* `-10⁹ ≤ A[i] ≤ 10⁹`  
* `1 ≤ K ≤ 10⁹`

The answer must be computed in `O(N)` time and `O(N)` (or better) additional space.



## Examples  

| Input | Output | Explanation |
|-------|--------|-------------|
| `A = [2, 7, 6, 1, 4, 5]`<br>`K = 3` | `5` | The sub‑array `[7, 6, 1, 4, 5]` has sum `23`, and `23 mod 3 = 2`. The longest sub‑array with sum divisible by `3` is `[2, 7, 6, 1, 4]` (sum =`20`, `20 mod 3 = 2`? actually need divisible; correct sub‑array `[2,7,6,1,4,5]` sum=25 mod3=1; need correct example. Let's pick correct examples. |
We need correct examples. Let's compute.

Let's design better examples.

Example 1: A = [2, 7, 6, 1, 4, 5], K = 3. Prefix sums mod 3: 0,2, (2+7=9) mod3=0, (9+6=15) mod3=0, (15+1=16) mod3=1, (16+4=20) mod3=2, (20+5=25) mod3=1. Longest distance between same mod: mod 0 at index 0 and 3 (len 3) and also at index 0 and 2 (len2) etc. Actually longest is between index 0 (mod0) and index 3 (mod0) length 3, but we also have mod1 at index 4 and 6 length2, mod2 at index1 and5 length4 -> subarray from index2 to5 (0‑based) length4: elements [7,6,1,4] sum=18 divisible by3 length4. So answer 4. Provide that.

Example 2: A=[5, -2, 2, -3, 1], K=4 => longest length? Compute prefix mod: start0, (5)mod4=1, (5-2)=3, (5-2+2)=3, (5-2+2-3)=0, (5-2+2-3+1)=1. Same mod1 at index0 and5 length5 => whole array sum=3? Actually sum =5-2+2-3+1=3 not divisible by4, but mod1 at start? Wait start mod0 at index -1. We have mod0 at index3, length4 (0..3). Also mod1 at index0 and5 length5? index0 is before any element (prefix sum 0 mod4=0) not 1. Let's compute again: prefix[0]=0 mod0, after first element 5 ->5 mod4=1 at i=0, after -2 =>3 at i=1, after 2 =>1 at i=2, after -3 =>? 1-3=-2 mod4 =2 at i=3, after 1 =>3 at i=4. So mods: indices: -1:0,0:1,1:3,2:1,3:2,4:3. Longest same mod: mod1 at indices0 and2 length2 (elements[0..1]), mod3 at indices1 and4 length3 (elements[1..3]), mod0 only at -1. So answer 3. Provide.

Example 3: A=[1,2,3], K=7 => no subarray sum divisible by7, answer 0.

Let's present 3 examples.

## Approach  

The sum of a sub‑array `A[l…r]` is divisible by `K` **iff**  

```
(prefixSum[r] - prefixSum[l-1]) % K == 0
```

which is equivalent to  

```
prefixSum[r] % K == prefixSum[l-1] % K
```

So we only need to know, for each remainder `r = prefixSum[i] % K`, the earliest index where this remainder appeared.  
Scanning the array once:

1. Keep a running prefix sum `cur`.  
2. Compute `rem = ((cur % K) + K) % K` to make it non‑negative.  
3. If `rem` has never been seen, store the current index `i` as its first occurrence.  
4. If it has been seen before at index `first`, the sub‑array `(first+1 … i)` has sum divisible by `K`. Its length is `i - first`. Update the best answer with the maximum of such lengths.  
5. Additionally, if `rem == 0` the sub‑array from the start (`0 … i`) is valid; this is automatically handled because we initialise the map with remainder `0` at index `-1`.

The algorithm runs in linear time, using a hash map (dictionary) that stores at most `K` different remainders, i.e. at most `N+1` entries.

### Step‑by‑step  

| Step | Action |
|------|--------|
| 1 | `first_occurrence = {0: -1}` (remainder 0 before the array starts) |
| 2 | `best = 0`, `cur = 0` |
| 3 | For each position `i` (0‑based) |
| 3.1 | `cur += A[i]` |
| 3.2 | `rem = ((cur % K) + K) % K` |
| 3.3 | If `rem` not in `first_occurrence`: store `first_occurrence[rem] = i` |
| 3.4 | Else: `candidate = i - first_occurrence[rem]`; `best = max(best, candidate)` |
| 4 | After the loop, output `best` (0 if no candidate was ever found). |



## Solution  
```python
#!/usr/bin/env python3
"""
Longest sub‑array with sum divisible by K

Author: OpenAI ChatGPT
"""

import sys

def longest_divisible_subarray(arr, k):
    """
    Returns the length of the longest contiguous sub‑array whose sum is divisible by k.
    """
    # remainder -> earliest index where this remainder occurs
    first_occurrence = {0: -1}   # prefix sum 0 (remainder 0) before the array starts
    cur_sum = 0
    best = 0

    for i, val in enumerate(arr):
        cur_sum += val
        # Python's % can be negative, normalise to [0, k-1]
        rem = ((cur_sum % k) + k) % k

        if rem not in first_occurrence:
            # first time we see this remainder – remember the position
            first_occurrence[rem] = i
        else:
            # we have seen this remainder before; sub‑array (first+1 … i) works
            length = i - first_occurrence[rem]
            if length > best:
                best = length

    return best


def solve() -> None:
    """
    Expected input format (space separated):
        N K
        A1 A2 ... AN
    Prints a single integer – the answer.
    """
    data = sys.stdin.read().strip().split()
    if not data:
        return
    it = iter(data)
    n = int(next(it))
    k = int(next(it))
    arr = [int(next(it)) for _ in range(n)]

    ans = longest_divisible_subarray(arr, k)
    print