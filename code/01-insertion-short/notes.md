# Problem definition

Given an: 

**Input**: A sequence of n numbers $a_1; a_2; ... ... ;a_i$

We create an:

**Output**: A permutation (reordering): $a_{o1}$; $a_{o2}$; $... ...$ ;$a_{on}$ of the input sequence such that:

$a_{01}$ <= $a_{02}$ <= $... ...$ <= $a_{0n}$

The numbers that we wish to sort are also known as the **keys**. Although conceptually we are sorting a sequence, the input comes to us in the form of an **array** with **n** elements.

## Insertion Sort

An efficient algorithm for sorting a small number of elements. 

Insertion sort takes as a parameter an array **A[1..n]** containing a sequence of length **n** that is to be sorted. The algorithm sorts the input numbers in place: it rearranges the
numbers within the array **A**, with at most a constant number of them stored outside the array at any time. The input array **A** contains the sorted output sequence when the **INSERTION-SORT** procedure is finished.

## How it works

Insertion sort works by taking an element of the array, and comparing it with all elements on the left slice of the array(moving from right to left), until it finds one bigger than itself or all elements have been checked. 

## Pseudocode

```
for j = 2 to A.length
    key = A[j]
    // insert A[j] into the sorted sequence A[1..j-1]
    i = j -1
    while i > 0 and A[i] > key
        A[i + 1] = A[i]
        i = i - 1
    A[i + 1] = key
```