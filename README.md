
# 🧠 Boolean Masking in NumPy

Boolean masking is a powerful feature in NumPy that allows you to **filter, select, and modify array elements using conditions**. It is widely used in **data analysis, machine learning, and scientific computing**.

---

## 📌 What is Boolean Masking?

Boolean masking means:

> Selecting or modifying elements of an array based on **True / False conditions**.

NumPy evaluates the condition and creates a **boolean mask**, which is then applied to the array.

---

## 🔹 Basic Syntax

```python
array[condition]
```

To modify values:

```python
array[condition] = new_value
```

---

## 1️⃣ Boolean Masking in a 1-D Array

### Example

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6, 7])
```

### Select elements greater than 5

```python
arr[arr > 5]
```

**Output**

```
[6 7]
```

---

### Replace elements greater than 5 with 0

```python
arr[arr > 5] = 0
print(arr)
```

**Output**

```
[1 2 3 4 5 0 0]
```

---

## 2️⃣ Boolean Masking in a 2-D Array

### Example

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])
```

---

### Select all values greater than 50

```python
arr[arr > 50]
```

**Output**

```
[60 70 80 90]
```

⚠️ Output becomes a **1-D array (flattened)**.

---

### Select rows where column 0 > 30

```python
arr[arr[:, 0] > 30]
```

**Output**

```
[[40 50 60]
 [70 80 90]]
```

### Explanation

* `arr[:, 0]` → first column → `[10, 40, 70]`
* Condition `> 30` → `[False, True, True]`
* Rows with `True` are selected

---

## 3️⃣ Boolean Masking in a 3-D Array

### Example

```python
arr = np.array([
    [[1, 2, 3], [4, 5, 6]],
    [[7, 8, 9], [10, 11, 12]]
])
```

### Select values greater than 6

```python
arr[arr > 6]
```

**Output**

```
[ 7  8  9 10 11 12]
```

---

## 4️⃣ Using Multiple Conditions

### AND condition

```python
arr[(arr > 20) & (arr < 80)]
```

### OR condition

```python
arr[(arr < 20) | (arr > 80)]
```

### NOT condition

```python
arr[~(arr > 50)]
```

⚠️ Always use:

* `&` instead of `and`
* `|` instead of `or`
* `~` instead of `not`

---

## 5️⃣ Modifying Values Using Boolean Masking

### Replace values greater than 50 with -1

```python
arr[arr > 50] = -1
```

---

## 🧠 Important Rules to Remember

* Boolean masks contain only `True` or `False`
* Mask shape must match the array dimension
* `array[condition]` returns a **copy**
* Assignment modifies the **original array**
* Conditions are evaluated **before indexing**

---

## 📋 Quick Cheat Sheet

| Task          | Code                 |          |
| ------------- | -------------------- | -------- |
| Filter values | `arr[arr > x]`       |          |
| Modify values | `arr[arr > x] = 0`   |          |
| Filter rows   | `arr[arr[:, i] > x]` |          |
| AND condition | `(cond1) & (cond2)`  |          |
| OR condition  | `(cond1)             | (cond2)` |
| NOT condition | `~cond`              |          |

---

## 🎯 Common Use Cases

* Data cleaning
* Removing outliers
* Feature selection
* Thresholding values
* Image pixel manipulation
* Machine learning preprocessing

---

## ✅ Key Takeaway

> **Boolean masking allows NumPy to filter and modify data efficiently using conditions.**

---


