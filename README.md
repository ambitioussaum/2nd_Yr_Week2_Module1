# 2nd_Yr_Week2_Module1
Implemented fundamental searching (Linear, Binary) and sorting (Bubble, Insertion, Selection) algorithms in C.
# Searching and Sorting Algorithms (Week 2 - Module 1)

This repository contains the logic, approach, and original dry runs for five essential searching and sorting algorithms implemented in C.

---

### 1. Linear Search (Find Roll Number)

* **Logic & Approach:** Compares the target value against each element of the array sequentially from index $0$ to $N-1$. It stops and returns the index as soon as a match is found.
* **Original Dry Run:** Target $X = 110$ in `[101, 105, 113, 110, 130]`:
  * Index 0: `101 == 110` (False)
  * Index 1: `105 == 110` (False)
  * Index 2: `113 == 110` (False)
  * Index 3: `110 == 110` (True) $\rightarrow$ Prints **"Found at index 3"** and terminates.

---

### 2. Binary Search (Product ID)

* **Logic & Approach:** Divides the sorted search space in half during each step. It computes a middle index (`mid`). If the target matches `prod[mid]`, it stops. If the target is larger, it searches the right half (`low = mid + 1`); if smaller, it searches the left half (`high = mid - 1`).
* **Original Dry Run:** Target $= 40$ in `[10, 20, 30, 40, 50, 60]`:
  * **Pass 1:** `low = 0`, `high = 5`. `mid = (0 + 5) / 2 = 2`. `prod[2]` is `30`. Since $40 > 30$, `low` becomes $2 + 1 = 3$.
  * **Pass 2:** `low = 3`, `high = 5`. `mid = (3 + 5) / 2 = 4`. `prod[4]` is `50`. Since $40 < 50$, `high` becomes $4 - 1 = 3$.
  * **Pass 3:** `low = 3`, `high = 3`. `mid = (3 + 3) / 2 = 3`. `prod[3]` is `40`. Match found (`flag = 1`) $\rightarrow$ Prints **"Product Available"**.

---

### 3. Bubble Sort (Average Exam Scores)

* **Logic & Approach:** Steps through the list repeatedly, compares adjacent elements, and swaps them if they are in the wrong order (`res[j] > res[j+1]`). The largest unsorted element "bubbles" to its final position at the end of the array after each pass.
* **Original Dry Run:** Sorting `[89, 45, 78, 12, 99]`:
  * **Pass 1 ($i=0$):** 89 swaps with 45, then swaps with 78, then swaps with 12 $\rightarrow$ Array becomes `[45, 78, 12, 89, 99]`.
  * **Pass 2 ($i=1$):** 45 stays, 78 swaps with 12 $\rightarrow$ Array becomes `[45, 12, 78, 89, 99]`.
  * **Pass 3 ($i=2$):** 45 swaps with 12 $\rightarrow$ Array becomes `[12, 45, 78, 89, 99]`.
  * **Pass 4 ($i=3$):** No swaps needed $\rightarrow$ Final Array: **`[12, 45, 78, 89, 99]`**.

---

### 4. Insertion Sort (Library Book Numbers)

* **Logic & Approach:** Splits the array into sorted and unsorted portions. It takes an element from the unsorted part (`key`) and shifts all larger elements in the sorted part one position to the right to make room to insert the `key` in its correct spot.
* **Original Dry Run:** Sorting `[52, 23, 87, 11, 34]`:
  * **$j = 1$:** `key = 23`. 52 shifts right $\rightarrow$ `[23, 52, 87, 11, 34]`.
  * **$j = 2$:** `key = 87`. No shifts needed $\rightarrow$ `[23, 52, 87, 11, 34]`.
  * **$j = 3$:** `key = 11`. 87, 52, and 23 all shift right $\rightarrow$ `[11, 23, 52, 87, 34]`.
  * **$j = 4$:** `key = 34`. 87 and 52 shift right $\rightarrow$ Final Array: **`[11, 23, 34, 52, 87]`**.

---

### 5. Selection Sort (Rank Players by Score)

* **Logic & Approach:** Divides the array into sorted and unsorted regions. It scans the unsorted region to find the minimum element's index (`mid_idx`) and swaps it with the first element of that unsorted region.
* **Original Dry Run:** Sorting `[70, 20, 90, 10, 40]`:
  * **Pass 1 ($i=0$):** Min element found is `10` (at index 3). Swap `10` and `70` $\rightarrow$ `[10, 20, 90, 70, 40]`.
  * **Pass 2 ($i=1$):** Min element in unsorted part is `20` (at index 1). Already in place $\rightarrow$ `[10, 20, 90, 70, 40]`.
  * **Pass 3 ($i=2$):** Min element in unsorted part is `40` (at index 4). Swap `40` and `90` $\rightarrow$ `[10, 20, 40, 70, 90]`.
  * **Pass 4 ($i=3$):** Min element in unsorted part is `70` (at index 3). Already in place $\rightarrow$ Final Array: **`[10, 20, 40, 70, 90]`**.
