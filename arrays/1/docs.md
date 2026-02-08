# Array Rotation by K Steps (In-Place)

## Problem Description

Given an array and an integer `k`, rotate the array to the right by `k` steps **in-place** (without using extra space for another array).

**What "rotate right by k steps" means:**
- Each element moves `k` positions to the right
- Elements that fall off the end wrap around to the beginning

**Example:**
```
Array: [1, 2, 3, 4, 5, 6, 7]
k = 3

After rotation: [5, 6, 7, 1, 2, 3, 4]

Explanation:
- 1 moves to index 3
- 2 moves to index 4
- ...
- 5 moves to index 0 (wraps around)
- 6 moves to index 1
- 7 moves to index 2
```

**Constraints:**
- Must be done in-place (O(1) extra space, excluding a few variables)
- Handle k > len(array) by using k % len(array)

---

## Solution 1: Naive (Using Pop and Insert)

**Approach:** Remove the last element and insert it at the beginning, repeat k times.

```python
def rotate_naive(nums, k):
    """
    Time: O(n * k) - each pop/insert is O(n)
    Space: O(1)
    """
    if not nums:
        return
    
    n = len(nums)
    k = k % n  # Handle k > n
    
    for _ in range(k):
        # Remove last element and insert at beginning
        last = nums.pop()
        nums.insert(0, last)

# Test
arr = [1, 2, 3, 4, 5, 6, 7]
rotate_naive(arr, 3)
print(arr)  # [5, 6, 7, 1, 2, 3, 4]
```

**Pros:** Simple to understand  
**Cons:** Very inefficient - O(n*k) time due to list operations

---

## Solution 2: Easy (Using Extra Array)

**Approach:** Calculate where each element should go, use a temporary array.

```python
def rotate_easy(nums, k):
    """
    Time: O(n)
    Space: O(n) - uses extra array (technically not "in-place")
    """
    if not nums:
        return
    
    n = len(nums)
    k = k % n
    
    # Create temporary array
    temp = [0] * n
    
    # Place each element at its new position
    for i in range(n):
        new_pos = (i + k) % n
        temp[new_pos] = nums[i]
    
    # Copy back to original array
    for i in range(n):
        nums[i] = temp[i]

# Test
arr = [1, 2, 3, 4, 5, 6, 7]
rotate_easy(arr, 3)
print(arr)  # [5, 6, 7, 1, 2, 3, 4]
```

**Pros:** Easy to understand, O(n) time  
**Cons:** Not truly in-place (uses O(n) extra space)

---

## Solution 3: Medium (Reverse Algorithm)

**Approach:** Use three reversals to achieve rotation without extra space.

**Key Insight:**
```
Original: [1, 2, 3, 4, 5, 6, 7], k=3

Step 1: Reverse entire array
[7, 6, 5, 4, 3, 2, 1]

Step 2: Reverse first k elements
[5, 6, 7, 4, 3, 2, 1]

Step 3: Reverse remaining n-k elements
[5, 6, 7, 1, 2, 3, 4] ✓
```

```python
def rotate_medium(nums, k):
    """
    Time: O(n)
    Space: O(1)
    """
    if not nums:
        return
    
    n = len(nums)
    k = k % n
    
    def reverse(start, end):
        while start < end:
            nums[start], nums[end] = nums[end], nums[start]
            start += 1
            end -= 1
    
    # Three reversals
    reverse(0, n - 1)      # Reverse entire array
    reverse(0, k - 1)      # Reverse first k elements
    reverse(k, n - 1)      # Reverse remaining elements

# Test
arr = [1, 2, 3, 4, 5, 6, 7]
rotate_medium(arr, 3)
print(arr)  # [5, 6, 7, 1, 2, 3, 4]
```

**Pros:** True O(1) space, O(n) time, elegant  
**Cons:** Less intuitive at first

---

## Solution 4: Hard (Cyclic Replacements)

**Approach:** Follow cycles - place each element directly in its final position, handle all cycles.

**Key Insight:** When we place an element at its destination, we need to save what was there. We continue until we complete all cycles.

```python
def rotate_hard(nums, k):
    """
    Time: O(n)
    Space: O(1)
    
    Uses cyclic replacement with GCD to handle all cycles
    """
    if not nums:
        return
    
    n = len(nums)
    k = k % n
    
    import math
    cycles = math.gcd(n, k)  # Number of separate cycles
    
    for start in range(cycles):
        current_idx = start
        current_val = nums[start]
        
        while True:
            # Calculate where current element should go
            next_idx = (current_idx + k) % n
            
            # Swap: place current_val at next_idx, save what was there
            nums[next_idx], current_val = current_val, nums[next_idx]
            current_idx = next_idx
            
            # If we've completed the cycle
            if current_idx == start:
                break

# Test
arr = [1, 2, 3, 4, 5, 6, 7]
rotate_hard(arr, 3)
print(arr)  # [5, 6, 7, 1, 2, 3, 4]
```

**Pros:** O(1) space, each element moved exactly once  
**Cons:** Complex to understand, requires GCD knowledge

---

## Solution 5: Creative (Slice Reassignment)

**Approach:** Use Python's slice assignment for a one-liner rotation.

```python
def rotate_creative(nums, k):
    """
    Time: O(n)
    Space: O(n) temporarily during slice operation
    
    Uses Python's slice magic for elegant solution
    """
    if not nums:
        return
    
    k = k % len(nums)
    
    # Slice reassignment: moves last k elements to front
    nums[:] = nums[-k:] + nums[:-k]

# Alternative creative approach: using deque rotation
from collections import deque

def rotate_creative_deque(nums, k):
    """
    Time: O(n) 
    Space: O(n) for deque conversion
    """
    if not nums:
        return
    
    k = k % len(nums)
    d = deque(nums)
    d.rotate(k)  # Built-in rotation
    nums[:] = list(d)

# Test
arr = [1, 2, 3, 4, 5, 6, 7]
rotate_creative(arr, 3)
print(arr)  # [5, 6, 7, 1, 2, 3, 4]
```

**Pros:** Pythonic, concise, readable  
**Cons:** Creates temporary lists (not truly O(1) space)

---

## Comparison Summary

| Solution | Time | Space | Difficulty | In-Place? |
|----------|------|-------|------------|-----------|
| Naive | O(n·k) | O(1) | Easy | ✓ |
| Easy | O(n) | O(n) | Easy | ✗ |
| Medium (Reverse) | O(n) | O(1) | Medium | ✓ |
| Hard (Cyclic) | O(n) | O(1) | Hard | ✓ |
| Creative (Slice) | O(n) | O(n) | Easy | ✗ |

**Best solution for interviews:** The **reverse algorithm (Medium)** - optimal time/space complexity with clear logic.