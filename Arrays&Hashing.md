# Arrays & Hashing

---

# 1. Contains Duplicate

## Trigger
Need to know if something has already been seen.

## Pattern
**HashSet**

```java
if (set.contains(x))
```

---

# 2. Valid Anagram / Character Frequency

## Trigger
Compare character composition of strings.

## Solution 1: Frequency Map

- Count characters using `HashMap`
- Compare maps

## Solution 2: Frequency Array

- `count[c - 'a']`
- Array size = `26`
- Faster and simpler for lowercase English letters

## Variant / Extra

A frequency array can be converted into a unique signature/key for **Group Anagrams**.

Example:

```java
Arrays.toString(arr)
```

---

# 3. Group Anagrams

## Trigger
Group strings with the same character composition.

## Pattern

- Build a signature for each string.
- Use:

```java
HashMap<Signature, List>
```

## Possible Signature Solutions

### Solution 1: Sorted String

Sort each string and use it as the key.

### Solution 2: Frequency Array

Use the character frequency array as the key.

---

# 4. Top K Frequent Elements

## Trigger
Need the highest frequency elements.

## Step 1

Build a **Frequency Map**.

## Step 2

Choose one of the following solutions:

### Solution 1: Sort

Sort elements based on frequency.

### Solution 2: Heap

Use a Heap / Priority Queue.

### Solution 3: Bucket Sort

#### Bucket Sort Idea

Frequency range = **1 to n**

Use:

```java
List<Integer>[] bucket;
```

Store elements at:

```text
bucket[frequency]
```

Then scan buckets from the highest frequency to the lowest.

---

# 5. Product of Array Except Self

## Trigger
Need the product excluding the current element.

## Naive Solution

```text
Total Product ÷ Current Element
```

### Problems

- Zero handling
- Multiple zeros

## Interview Pattern

### Prefix + Suffix

#### Prefix[i]

Product of all elements before `i`.

#### Suffix[i]

Product of all elements after `i`.

#### Final Answer

```text
prefix[i] * suffix[i]
```

---

# 6. Longest Consecutive Sequence

## Trigger
Consecutive numbers in an unsorted array.

## Main Pattern (Remember This One)

Use a **HashSet**.

Only start counting if:

```java
!set.contains(num - 1)
```

Meaning:

Current number is the **start of a sequence**.

Then keep extending.

## Variant Solution

### HashMap Interval Merging

Know it exists.

Don't memorize the implementation.

---
