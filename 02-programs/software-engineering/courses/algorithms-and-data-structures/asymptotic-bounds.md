---
title: Running time and asymptotic bounds
type: lecture
program: software-engineering
course: Algorithms and Data Structures
status: draft
created: 2026-12-27
updated: 2026-12-27
---
# Running time and asymptotic bounds

[Algorithms and Data Structures](algorithms-and-data-structures.md) · [Source](../../../../05-sources/sources.md#algorithm-analysis)

The lecture date is unknown. Several formulas were missing from the supplied text. The counts below follow from the two loops.

## What to measure

Elapsed time in seconds answers a question about a specific run. Hardware, system load and the implementation can change the result.
An operation count answers a different question. How does the work change when the input grows?

Let $n$ be the number of array elements. Select one operation and one input case. Let $T(n)$ be its count.
For nonnegative functions, the following inequalities must hold for every $n$ at or above a fixed threshold $n_0$. All constants are positive.

| Bound | Condition | Meaning |
| --- | --- | --- |
| $O(g(n))$ | $T(n) \le c g(n)$ | Upper bound |
| $\Omega(g(n))$ | $T(n) \ge c g(n)$ | Lower bound |
| $\Theta(g(n))$ | $c_1 g(n) \le T(n) \le c_2 g(n)$ | Tight bound |

The input case and the bound are separate choices. You can give a tight bound for the worst case or for the best case.

## Skills for assessed work

1. Trace the first pass. Bubble sort compares neighbors and moves a maximum to the right. The lecture's selection sort moves a minimum to the left.
2. Count the comparisons on each pass. For five elements, the counts are 4, 3, 2 and 1.
3. Add the counts. For $n \ge 1$, both loops make $C(n)=(n-1)+(n-2)+\cdots+1=n(n-1)/2$ comparisons.
4. Bound the result. For $n \ge 2$, $n/2 \le n-1 \le n$. Multiply by $n/2$ to get $n^2/4 \le C(n) \le n^2/2$.
5. Conclude that $C(n)$ is in $\Theta(n^2)$. Doubling a large input gives approximately four times as many comparisons.

## Checked examples

The agent added counters to the supplied Java loops. Both methods sorted ascending and descending inputs of sizes 1, 5 and 100 correctly.
Each execution of the swap code counts once, even when both indices are equal.

| Input | Comparisons per method | Bubble sort swaps | Selection sort swaps |
| --- | ---: | ---: | ---: |
| 5 ascending | 10 | 0 | 4 |
| 5 descending | 10 | 10 | 4 |
| 100 ascending | 4,950 | 0 | 99 |
| 100 descending | 4,950 | 4,950 | 99 |

For 100 distinct elements in reverse order, give one unit to each comparison and each swap.
The totals are 9,900 for bubble sort and 5,049 for selection sort. Both totals grow quadratically.

## Source corrections

| Claim or common error | Correction |
| --- | --- |
| Selection sort is always faster. | On the sorted input of size 100, bubble sort used fewer counted operations. The counts do not measure seconds. |
| Selection sort always exchanges different elements. | The supplied loop executes the swap code even when the minimum is already in place. |
| Big O means worst case. | Big O gives an upper bound on the function you selected. A linear function also has a quadratic upper bound. |
| Equal growth rates imply equal running times. | A tight bound permits different constant factors. |

## Practice

[CS50 algorithms](https://cs50.harvard.edu/x/2025/weeks/3/) · [OpenDSA bounds exercise](https://opendsa-server.cs.vt.edu/ODSA/Books/duke/cs201/spring-2025/MW/html/AnalLower.html#summary-exercise)

[Runestone selection sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheSelectionSort.html) moves a maximum to the right.
[Runestone bubble sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheBubbleSort.html) also discusses an early stop. The lecture loop has no early stop.

## Recall questions

1. Why does the sorted input still require 4,950 comparisons?
2. Which two constants and threshold prove the tight bound above?
3. What changes if bubble sort stops after a pass without a swap?

## Open question

Does the assessment count a swap with the same index? State the counting rule when you give an exact result.
