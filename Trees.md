# Trees

---

# Core Ideas

You love **Recursive DFS**.

Use it first unless:

- **BFS** is more appropriate.
- The **BST property** provides a simpler solution.

When solving a tree problem, first ask:

```text
Am I:
- Traversing?
- Comparing?
- Searching?
- Calculating height?
- Modifying the tree?
```

---

# 1. Invert Binary Tree

## Trigger

Need to mirror a binary tree.

## Pattern

**Recursive DFS**

## Solution

At every node:

### Step 1

Swap the left and right child.

### Step 2

Recursively invert:

- Left subtree
- Right subtree

## Mental Model

Before:

```text
    root
   /    \
  L      R
```

After:

```text
    root
   /    \
  R      L
```

---

# 2. Maximum Depth of Binary Tree

## Trigger

Need the height or maximum depth of a tree.

## Pattern

**Recursive DFS**

## Base Case

```text
null → 0
```

## Solution

Return:

```text
1 + max(left depth, right depth)
```

## Mental Model

```text
Depth of a node

=

1 + deepest child
```

---

# 3. Same Tree

## Trigger

Need to determine whether two trees are identical.

## Pattern

**Simultaneous DFS**

Traverse both trees at the same time.

## Solution

### Case 1

Both nodes are `null`.

```text
true
```

### Case 2

One node is `null`.

```text
false
```

### Case 3

Values are different.

```text
false
```

### Otherwise

Both subtrees must match.

```text
left same
AND
right same
```

## Mental Model

```text
Structure
      +
Values

Both must match.
```

---

# 4. Subtree of Another Tree

## Trigger

Need to determine whether one tree exists inside another tree.

## Pattern

**Double DFS**

## Solution

At every node:

```java
if (isSameTree(root, subRoot))
    return true;
```

Otherwise:

- Search the left subtree.
- OR search the right subtree.

## Mental Model

```text
Traverse Tree
      ↓
Node values match?
      ↓
Run Same Tree
      ↓
Match found?
      ↓
Yes → Return true
No  → Continue searching
```

## Dependency

This problem uses the **Same Tree** pattern as a helper.

---

# Tree Pattern Summary

| Problem | Main Pattern |
|----------|--------------|
| Invert Binary Tree | Recursive DFS |
| Maximum Depth | Recursive DFS |
| Same Tree | Simultaneous DFS |
| Subtree of Another Tree | Double DFS + Same Tree |

---

# Recursive DFS Template

Most tree DFS problems follow this structure:

```java
public ReturnType dfs(TreeNode node) {

    if (node == null) {
        // Base case
    }

    ReturnType left = dfs(node.left);
    ReturnType right = dfs(node.right);

    // Process current node

    return ...;
}
```

---

# Tree Mental Checklist

Whenever you see a Tree problem, ask:

1. Is this a traversal problem?
2. Can I solve it with **Recursive DFS**?
3. What is the base case?
4. What should the recursive call return?
5. How do I combine the left and right results?

If none of these fit, then consider:

- BFS (level-order traversal)
- BST properties
- Iterative traversal

---

# 5. Lowest Common Ancestor of a Binary Search Tree

## Trigger

Need to find the Lowest Common Ancestor (LCA) of two nodes in a **Binary Search Tree**.

## Pattern

**Use the BST Property**

No need to traverse the entire tree.

## Solution

At every node:

### Case 1

Both `p` and `q` are smaller than the current node.

```text
Move left.
```

### Case 2

Both `p` and `q` are greater than the current node.

```text
Move right.
```

### Case 3

`p` and `q` are on different sides of the current node.

```text
Current node is the LCA.
```

Use `<=` and `>=` comparisons to handle the case where the current node is either `p` or `q`.

### Base Case

```text
null → return null
```

## Mental Model

```text
          root
         /    \
        p      q
```

or

```text
        root (= p)
              \
               q
```

The first node where the search paths split is the Lowest Common Ancestor.

## Key Insight

```text
Both on left?
    ↓
Move left.

Both on right?
    ↓
Move right.

Different sides (or current node is p/q)?
    ↓
Found the LCA.
```

---

# Tree Pattern Summary

| Problem | Main Pattern |
|----------|--------------|
| Invert Binary Tree | Recursive DFS |
| Maximum Depth | Recursive DFS |
| Same Tree | Simultaneous DFS |
| Subtree of Another Tree | Double DFS + Same Tree |
| Lowest Common Ancestor of a BST | BST Property |
