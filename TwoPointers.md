# Two Pointers

---

# Core Idea

Two Pointers is mostly about answering these questions:

1. **When does the left pointer move?**
2. **When does the right pointer move?**

Everything else depends on the problem.

---

# 1. Palindrome Problems

## Trigger

Compare characters from both ends.

## Pattern

Use **Two Pointers**:

- Left starts at the beginning.
- Right starts at the end.
- Compare both characters.
- Move both pointers inward.

## Common Requirements

- Ignore special characters.
- Ignore case.

May need:

```java
Character.isLetterOrDigit()
```

---

# 2. Sorted Array Problems

## Trigger

Need to find a pair or triplet relationship in a sorted array.

## Pattern

1. Sort the array (if it isn't already sorted).
2. Use Two Pointers.

## Common Examples

- Two Sum II
- 3Sum

---

# 3. Container With Most Water

## Trigger

Area depends on both ends of the array.

## Pattern

Calculate the area using the two boundary heights.

After calculating:

- Move the pointer with the **smaller height**.

## Why?

The smaller wall limits the area.

Moving the taller wall cannot increase the height limit, so the only chance of finding a larger area is by moving the shorter wall.

## Mental Model

```text
Short wall  Tall wall

    |
    |        |
----|--------|----

Move the SHORTER wall.
```

---

# Two Pointer Mental Checklist

Whenever you see a Two Pointer problem, ask yourself:

1. Where do the pointers start?
2. What condition am I checking?
3. When should the left pointer move?
4. When should the right pointer move?
5. When should both pointers move?

These five questions usually determine the entire algorithm.

---
