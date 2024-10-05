Backtracking is a **general algorithmic technique** and does not have a specific mathematical formula. However, it follows a recursive approach that can be described in steps. The essence of backtracking can be formulated based on **decision trees** or **state spaces**, but it doesn't boil down to a single mathematical equation like a typical optimization formula. 

### Pseudo-Mathematical Description

Backtracking solves a problem by incrementally building candidates to the solutions and discarding each partial candidate (state) as soon as it determines that this candidate cannot lead to a valid solution.

Let:
- $P$ be a problem that can be divided into multiple decisions or steps.
- $S$ be the set of all potential candidates.
- $f(x)$ be a function that evaluates whether a candidate $x$ is a **solution**.
- $C(x)$ be a function that generates all possible **children** (next candidates) from the current candidate $x$.
- $isValid(x)$ be a function that determines whether a candidate $x$ is valid according to problem constraints.

The general steps of backtracking are

1. **Base Case (Stopping Condition):**  
   If $f(x) = \text{True}$ (i.e., candidate $x$ is a solution), stop and return $x$.

2. **Recursive Exploration:**  
   For each candidate $x \in S$, do the following:
   - If $isValid(x) = \text{True}$, recursively try to extend the candidate by considering $C(x)$, the children of $x$.

3. **Backtrack:**  
   If extending candidate $x$ does not lead to a valid solution, discard or "backtrack" by returning to the previous state and exploring other potential candidates.

### Recursive Representation:

We can describe the backtracking process in terms of a recursive function:

```math
\text{Backtrack}(x) =
\left\{
\begin{aligned}
    &\text{Return } x, \text{ if } f(x) = \text{True (solution found)} \\
    &\text{For each child } y \in C(x), \text{ if } isValid(y): \\
    &\quad \text{Backtrack}(y) \\
    &\text{Otherwise, backtrack to previous state.}
\end{aligned}
\right.
```

### Example: Finding Combinations in an Array of Note Values

Suppose you are given an array of note values:

```math
\text{Array} = [0.25, 0.25, 0.25, 0.25, 0.25, 0.5, 0.25, 2]
```

The goal is to find **combinations** of note values that sum up to a specific target duration (e.g., 2 beats). This can be solved using backtracking by trying different subsets of the array, checking if their sum matches the target.

#### High-Level Steps:

1. Start with an empty combination.
2. Try adding a note value from the array to the combination.
3. Check if the sum of the current combination equals the target duration:
   - If the sum matches the target, this combination is a solution.
   - If the sum exceeds the target, discard this combination (backtrack) and try a different note value.
4. Repeat the process, recursively exploring different combinations of note values.
5. Backtrack if the current combination does not lead to a valid solution, and explore other possibilities.

#### Example Workflow:

- Start with an empty set: $[]$
- Add $0.25$: $[0.25]$
- Add another $0.25$: $[0.25, 0.25]$
- Continue adding values and checking if the sum equals the target (2 beats).

This process systematically explores all possible combinations of note values that sum to 2, using backtracking to eliminate invalid combinations and explore valid ones.
