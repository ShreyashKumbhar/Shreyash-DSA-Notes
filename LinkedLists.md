# Linked Lists

---

# Core Ideas

Most Linked List problems are built around a few reusable patterns:

- Pointer Reversal
- Dummy Node
- Fast & Slow Pointers
- Two Pointers with a Gap
- Merge Pattern
- Min Heap

When solving a problem, first ask:

```text
Am I:
- Reversing?
- Merging?
- Finding the middle?
- Detecting a cycle?
- Removing from the end?
- Processing multiple sorted lists?
```

---

# 1. Reverse Linked List

## Trigger

Need to reverse the direction or order of nodes.

## Pattern

**Pointer Reversal**

```text
prev <- curr -> next
```

## Solution

### Step 1

Save the next node.

```java
next = curr.next;
```

### Step 2

Reverse the link.

```java
curr.next = prev;
```

### Step 3

Move pointers forward.

```java
prev = curr;
curr = next;
```

Repeat until `curr == null`.

## Mental Model

```text
1 -> 2 -> 3
```

becomes

```text
1 <- 2 <- 3
```

---

# 2. Merge Two Sorted Lists

## Trigger

Merge two already sorted linked lists.

## Pattern

**Dummy Node + Two Pointers**

## Why Use a Dummy Node?

Avoids special cases for the head node.

## Solution

1. Create a dummy node.
2. Compare current values.
3. Attach the smaller node.
4. Move that pointer forward.
5. At the end, attach the remaining list.

## Mental Model

```text
L1: 1 -> 3 -> 5
L2: 2 -> 4 -> 6
```

Result:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6
```

---

# 3. Linked List Cycle

## Trigger

Need to detect whether a cycle exists.

## Pattern

**Fast and Slow Pointers (Floyd's Algorithm)**

## Solution

Start both pointers at `head`.

```text
slow → moves 1 step
fast → moves 2 steps
```

### If:

```text
slow == fast
```

Cycle exists.

### If:

```text
fast == null
or
fast.next == null
```

No cycle exists.

## Mental Model

The fast pointer eventually catches the slow pointer inside the cycle.

---

# 4. Reorder List

## Trigger

Need alternating nodes from front and back.

Example:

```text
1 → 2 → 3 → 4 → 5
```

becomes

```text
1 → 5 → 2 → 4 → 3
```

## Pattern

This problem combines multiple Linked List patterns.

### Step 1: Find Midpoint

Use:

```text
Slow + Fast Pointer
```

### Step 2: Split the List

Separate the second half.

### Step 3: Reverse the Right Half

Use:

```text
Reverse Linked List
```

### Step 4: Merge Alternately

Merge:

```text
Left → Right → Left → Right
```

## Mental Model

```text
Find Middle
      ↓
Reverse Right Half
      ↓
Alternate Merge
```

---

# 5. Remove Nth Node From End

## Trigger

Need to remove a node counting from the end.

---

## Solution 1: Count Nodes (Easy / OA Method)

### Pattern

Count total nodes.

### Steps

1. Count the length.
2. Go to:

```text
length - n
```

3. Remove the next node.

### Complexity

```text
Time: O(n)
Space: O(1)
```

---

## Solution 2: Gap of N (Interview Method)

### Pattern

**Two Pointers with a Gap**

## Solution

### Step 1

Advance the front pointer by `n` nodes.

### Step 2

Move both pointers together.

### Step 3

When the front pointer reaches `null`:

```text
back pointer
```

is just before the node to remove.

### Step 4

Delete:

```java
back.next
```

## Mental Model

```text
Front ---- N nodes ---- Back
```

Move both together until:

```text
Front reaches null
```

Then:

```text
Back is at the answer.
```

---

# 6. Merge K Sorted Lists

## Trigger

Multiple sorted lists, arrays, or streams.

## Pattern

**Min Heap / Priority Queue**

```java
PriorityQueue<ListNode> minHeap =
new PriorityQueue<>((a,b) -> a.val - b.val);
```

## Solution

### Step 1

Insert the head of each list into the heap.

### Step 2

While the heap is not empty:

1. Poll the smallest node.
2. Attach it to the result.
3. Add its next node into the heap.

## Mental Model

```text
Heap always gives
the smallest available node.
```

## Complexity

```text
Time: O(N log K)
Space: O(K)
```

---

# Linked List Pattern Summary

| Problem | Main Pattern |
|----------|-------------|
| Reverse Linked List | Pointer Reversal |
| Merge Two Lists | Dummy Node + Two Pointers |
| Linked List Cycle | Fast & Slow Pointers |
| Reorder List | Middle + Reverse + Merge |
| Remove Nth From End | Gap of N |
| Merge K Lists | Min Heap |

---
