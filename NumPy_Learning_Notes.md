# 📘 NumPy Learning Notes

> A running notebook — updated lecture by lecture as I learn NumPy.
> Last updated: Lecture 5 (Currently starting Lecture 6: Array Properties)

---

## 📑 Table of Contents
1. [Introduction to NumPy](#1-introduction-to-numpy)
2. [Installation and Use](#2-installation-and-use)
3. [Python List VS NumPy Array](#3-python-list-vs-numpy-array)
4. [Creating Array from List](#4-creating-array-from-list)
5. [Creating Arrays Using Built-in Methods](#5-creating-arrays-using-built-in-methods)
6. [Array Properties](#6-array-properties) *(in progress)*

---

## 1. Introduction to NumPy

**NumPy (Numerical Python)** is a Python library used for working with **arrays** and performing fast numerical/mathematical operations.

**Why NumPy?**
- Python lists are slow for large-scale numerical computations.
- NumPy arrays are much **faster** and use **less memory** than lists.
- It's the foundation for most data science / machine learning / AI libraries (Pandas, TensorFlow, PyTorch, Scikit-learn all use NumPy under the hood).

**Key Features:**
- Provides a powerful N-dimensional array object (`ndarray`)
- Supports mathematical, logical, and statistical operations
- Enables broadcasting (operating on arrays of different shapes)
- Written in C internally → very fast execution

---

## 2. Installation and Use

**Installation:**
```bash
pip install numpy
```

**Importing NumPy (standard convention):**
```python
import numpy as np
```

> `np` is the universally used alias for NumPy — always use it so your code is readable and consistent with the community standard.

**Checking version:**
```python
print(np.__version__)
```

---

## 3. Python List VS NumPy Array

| Feature | Python List | NumPy Array |
|---|---|---|
| Speed | Slower | Much faster (optimized in C) |
| Memory usage | More memory | Less memory (fixed type, compact storage) |
| Data type | Can hold mixed types | Must hold a single data type |
| Operations | No direct element-wise math | Supports element-wise math (vectorized) |
| Functionality | Limited built-in math | Rich set of mathematical functions |

**Example — element-wise operation difference:**
```python
# Python List
list1 = [1, 2, 3]
# list1 * 2 → [1, 2, 3, 1, 2, 3]  (repeats the list, doesn't multiply each element)

# NumPy Array
import numpy as np
arr1 = np.array([1, 2, 3])
print(arr1 * 2)   # Output: [2 4 6]  (multiplies each element)
```

**Why this matters:** NumPy allows true mathematical/vectorized operations on entire arrays without writing loops.

---

## 4. Creating Array from List

You can convert a Python list (or list of lists) into a NumPy array using `np.array()`.

```python
import numpy as np

# 1D array
arr = np.array([1, 2, 3, 4])
print(arr)          # [1 2 3 4]
print(type(arr))    # <class 'numpy.ndarray'>

# 2D array (list of lists)
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print(arr2d)
# [[1 2 3]
#  [4 5 6]]

# 3D array
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(arr3d)
```

**Notes:**
- 1D array → simple list → vector
- 2D array → list of lists → matrix
- 3D array → list of list of lists → tensor

---

## 5. Creating Arrays Using Built-in Methods

NumPy provides several handy functions to create arrays without manually listing values.

```python
import numpy as np

# Array of zeros
np.zeros(5)              # [0. 0. 0. 0. 0.]
np.zeros((2,3))          # 2x3 matrix of zeros

# Array of ones
np.ones(4)                # [1. 1. 1. 1.]
np.ones((3,3))            # 3x3 matrix of ones

# Array with a range of values
np.arange(0, 10, 2)       # [0 2 4 6 8]  → (start, stop, step)

# Array with evenly spaced values
np.linspace(0, 1, 5)      # [0. 0.25 0.5 0.75 1.]  → (start, stop, num_of_values)

# Identity matrix
np.eye(3)
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

# Array filled with a constant value
np.full((2,2), 7)
# [[7 7]
#  [7 7]]

# Random array (values between 0 and 1)
np.random.rand(3)         # e.g. [0.42 0.87 0.15]

# Random integers
np.random.randint(1, 10, size=5)   # e.g. [3 7 1 9 5]
```

**Quick Reference Table:**

| Function | Purpose |
|---|---|
| `np.zeros(shape)` | Array filled with 0s |
| `np.ones(shape)` | Array filled with 1s |
| `np.full(shape, value)` | Array filled with a custom value |
| `np.arange(start, stop, step)` | Array with a range of values |
| `np.linspace(start, stop, num)` | Evenly spaced values over a range |
| `np.eye(n)` | Identity matrix (n x n) |
| `np.random.rand(shape)` | Random floats (0 to 1) |
| `np.random.randint(low, high, size)` | Random integers |

---

## 6. Array Properties
*(🔄 In Progress — Lecture 6)*

> Notes for this section will be added once we cover it together.

---

## 📝 My Notes / Questions
*(Space for personal thoughts, doubts, or things to revisit)*

-

---
