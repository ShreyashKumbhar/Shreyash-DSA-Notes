# Sliding Window

---

# Core Idea

A Sliding Window maintains a window:

```text
[left ... right]
```

Every Sliding Window problem can usually be solved by answering three questions:

1. **What makes the window valid?**
2. **What makes the window invalid?**
3. **When should the left pointer move?**

---

# General Pattern

```text
Expand right
        ↓
Update window state
        ↓
Is the window valid?
        ↓
Yes → Update answer (or shrink if needed)
No  → Move left until valid
```

---

# 1. Best Time to Buy and Sell Stock

## Trigger

Need the maximum profit.

## Pattern

Maintain:

- Buy pointer
- Current price

If:

```text
current price < buy price
```

Move the buy pointer to the current position.

---

# 2. Longest Substring Without Repeating Characters

## Trigger

Duplicate character inside the current window.

## Pattern

Sliding Window + HashMap

```java
HashMap<Character, Integer>
```

Store the **last seen index** of every character.

## Solution

When a duplicate is found:

Move the left pointer directly to:

```java
left = Math.max(left, lastSeen + 1);
```

instead of shrinking one character at a time.

Update:

- Last seen index
- Maximum window length

```java
windowLength = right - left + 1;
```

## Mental Model

```text
Have I seen this character before?

Yes
↓

Jump the left pointer
just after its previous occurrence.
```

---

# 3. Longest Repeating Character Replacement

## Trigger

Find the longest substring where at most **k** characters can be replaced.

## Pattern

Sliding Window + Frequency Map

## Solution

### Step 1

Expand the right pointer.

Update character frequency.

### Step 2

Keep track of the highest frequency character seen.

```text
maxFreq
```

### Step 3

Calculate replacements needed.

```text
window size - maxFreq
```

### Step 4

If

```text
window size - maxFreq > k
```

the window is invalid.

### Step 5

While invalid:

- Remove the left character from the frequency map.
- Move the left pointer.

### Step 6

Update the answer using the current window size.

## Mental Model

```text
Expand right
      ↓
Update frequencies
      ↓
How many characters are NOT
the majority character?

(window size - maxFreq)

If > k
    shrink from left

Else
    update answer
```

---

# 4. Minimum Window Substring

## Trigger

Find the **smallest** substring containing all characters of another string (including duplicates).

## Pattern

Sliding Window + Frequency Maps

Maintain:

- Target frequencies
- Current window frequencies

Track:

```text
need = number of unique characters required
have = number of characters currently satisfied
```

The window is **valid** when:

```text
have == need
```

## Solution

### Step 1

Return an empty string if `t` is empty.

### Step 2

Build a frequency map for `t`.

### Step 3

Expand the right pointer.

Update the frequency map for the current window.

### Step 4

Whenever a character's frequency becomes equal to its required frequency:

```text
have++
```

### Step 5

When

```text
have == need
```

the window becomes **valid**.

### Step 6

While the window is valid:

- Check whether it is the smallest window so far.
- Save the left and right indices if it is.
- Remove the left character.
- If a required frequency is no longer satisfied:

```text
have--
```

The window becomes invalid.

### Step 7

Continue expanding the right pointer.

### Step 8

Return:

- The smallest valid window found.
- Otherwise:

```text
""
```

## Mental Model

```text
Expand right
      ↓
Build a valid window
      ↓
Once valid,
shrink from left
as much as possible
      ↓
Save minimum length
      ↓
Repeat
```

---

# Important Difference

## Longest Substring Problems

```text
Expand right

If invalid
↓

Shrink
```

Examples:

- Longest Substring Without Repeating Characters
- Longest Repeating Character Replacement

---

## Minimum Window Problems

```text
Expand right
until valid

↓

Shrink while
still valid
```

Goal:

Not just to find **a** valid window.

Find the **smallest** valid window.

---

# Important Variables

## need

Number of unique characters required.

## have

Number of character requirements currently satisfied.

## targetCount

Frequency map of characters in `t`.

## windowCount

Frequency map of characters inside the current window.

## Valid Condition

```text
have == need
```

---
