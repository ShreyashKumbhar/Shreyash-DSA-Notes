# Binary Search (Rotated Array)

---

# Core Idea

A rotated sorted array is still made up of **two sorted portions**.

Example:

```text
4 5 6 7 0 1 2
        ^
      Pivot (Minimum Element)
```

The **pivot** (minimum element) separates the two sorted parts.

Instead of comparing with the left side, compare:

```text
nums[mid]
```

with

```text
nums[right]
```

This tells you which half contains the minimum.

---

# 1. Find Pivot (Index of Minimum)

## Trigger

Need to find the minimum element or the pivot index in a rotated sorted array.

## Pattern

Use **Binary Search**.

Maintain:

```text
left
right
mid
```

At each step, compare:

```java
nums[mid]
```

with

```java
nums[right]
```

---

## Solution

### Case 1

If:

```java
nums[mid] > nums[right]
```

Then:

- The minimum **must** be to the right of `mid`.
- Move the left pointer.

```java
left = mid + 1;
```

---

### Case 2

If:

```java
nums[mid] <= nums[right]
```

Then:

- `mid` could be the minimum.
- Or the minimum lies to the left of `mid`.

Move the right pointer.

```java
right = mid;
```

---

## Mental Model

```text
4 5 6 7 0 1 2
      M     R

nums[mid] > nums[right]

↓

Minimum is on the RIGHT.
```

```text
6 7 0 1 2
  M     R

nums[mid] <= nums[right]

↓

Minimum is at MID
or on the LEFT.
```

---

# Decision Rule

At every iteration, ask:

```text
Is nums[mid] greater than nums[right]?
```

### Yes

```text
Minimum is on the RIGHT.

left = mid + 1
```

### No

```text
Minimum is at mid
or on the LEFT.

right = mid
```

---

# Why Compare with nums[right]?

The right side always tells you whether `mid` is in:

- the **left sorted portion**, or
- the **right sorted portion**.

This makes it easy to eliminate half of the search space while guaranteeing that the minimum is never discarded.

---

# Mental Checklist

Whenever you see a **Rotated Sorted Array** problem, ask:

1. Is the array rotated?
2. Am I looking for the pivot (minimum)?
3. Compare `nums[mid]` with `nums[right]`.
4. Which half can I safely discard?

Remember:

```text
nums[mid] > nums[right]
        ↓
Go Right

nums[mid] <= nums[right]
        ↓
Go Left (including mid)
```

---
