# 🐍 NumPy Notes — AI Learning Series

> 📌 **Course:** AI &nbsp;→&nbsp; **Topic:** NumPy &nbsp;→&nbsp; **Status:** Lecture 6 in progress
> 🕒 Last updated: Lecture 5 complete

---

### 📑 Jump to a Lecture
| # | Topic | Status |
|---|---|---|
| 1 | [Introduction to NumPy](#-lecture-1--introduction-to-numpy) | ✅ Done |
| 2 | [Installation and Use](#-lecture-2--installation-and-use) | ✅ Done |
| 3 | [Python List VS NumPy Array](#-lecture-3--python-list-vs-numpy-array) | ✅ Done |
| 4 | [Creating Array from List](#-lecture-4--creating-array-from-list) | ✅ Done |
| 5 | [Creating Arrays Using Built-in Methods](#-lecture-5--creating-arrays-using-built-in-methods) | ✅ Done |
| 6 | [Array Properties](#-lecture-6--array-properties) | 🔄 In Progress |

---
---

## 📖 Lecture 1 — Introduction to NumPy

> 💡 **In one line:** NumPy = a super-fast toolbox for doing math on big lists of numbers (called *arrays*).

### 🤔 Why does NumPy exist?
Imagine you have 1 million numbers and want to multiply each by 2.
- With a normal Python list → you'd loop through all 1 million, one by one → **slow** 🐢
- With NumPy → one line of code does it **instantly** → **fast** 🚀

### 🔑 Key Points
| Concept | Explanation |
|---|---|
| **ndarray** | NumPy's core object — an N-dimensional array (1D, 2D, 3D...) |
| **Speed** | Written in C internally → much faster than pure Python |
| **Foundation** | Pandas, TensorFlow, PyTorch, Scikit-learn — all built on top of NumPy |
| **Use case** | Math, statistics, data science, machine learning, image processing |

> 🧠 **Think of it like:** Python lists are like a bicycle. NumPy arrays are like a car — same job (getting numbers from A to B), way faster.

---

## 📖 Lecture 2 — Installation and Use

### ⚙️ Install
```bash
pip install numpy
```

### 📥 Import (always use this convention)
```python
import numpy as np
```
> 🌍 `np` is the industry-standard alias — every tutorial, every codebase uses it. Always follow this.

### ✅ Check it worked
```python
print(np.__version__)
```

---

## 📖 Lecture 3 — Python List VS NumPy Array

> 💡 **In one line:** Lists store *anything*, slowly. NumPy arrays store *one type of thing*, fast.

### ⚖️ Comparison Table
| Feature | 🐌 Python List | 🚀 NumPy Array |
|---|---|---|
| Speed | Slower | Much faster (C-optimized) |
| Memory | Uses more | Uses less (compact, fixed type) |
| Data types | Mixed types allowed | Must be a single data type |
| Math operations | No direct element-wise math | Full element-wise math support |
| Best for | General-purpose storage | Numerical / scientific computing |

### 🔍 See the difference yourself
```python
# Python List → "*" REPEATS the list
list1 = [1, 2, 3]
print(list1 * 2)      # [1, 2, 3, 1, 2, 3]  😬 not what you'd expect

# NumPy Array → "*" MULTIPLIES each element
import numpy as np
arr1 = np.array([1, 2, 3])
print(arr1 * 2)        # [2 4 6]  ✅ true math operation
```

> 🧠 **Easy way to remember:** Lists *repeat*, Arrays *calculate*.

---

## 📖 Lecture 4 — Creating Array from List

> 💡 **In one line:** `np.array()` turns a Python list into a NumPy array.

### 🧱 Dimensions, explained simply
| Dimension | Looks like | Real-world analogy |
|---|---|---|
| **1D** | `[1, 2, 3]` | A single row of numbers (a vector) |
| **2D** | `[[1,2,3],[4,5,6]]` | A spreadsheet / table (a matrix) |
| **3D** | list of 2D arrays | A stack of spreadsheets (a cube of data) |

### 💻 Code
```python
import numpy as np

# 1D array
arr = np.array([1, 2, 3, 4])
print(arr)          # [1 2 3 4]

# 2D array
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print(arr2d)
# [[1 2 3]
#  [4 5 6]]

# 3D array
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(arr3d)
```

---

## 📖 Lecture 5 — Creating Arrays Using Built-in Methods

> 💡 **In one line:** NumPy has shortcut functions so you never have to type out long arrays by hand.

### 🧰 The Toolbox
| Function | What it does | Example |
|---|---|---|
| `np.zeros(shape)` | Fills with 0s | `np.zeros(5)` → `[0. 0. 0. 0. 0.]` |
| `np.ones(shape)` | Fills with 1s | `np.ones((2,2))` → 2×2 grid of 1s |
| `np.full(shape, val)` | Fills with a custom value | `np.full((2,2), 7)` → 2×2 grid of 7s |
| `np.arange(start, stop, step)` | A range of numbers | `np.arange(0,10,2)` → `[0 2 4 6 8]` |
| `np.linspace(start, stop, num)` | Evenly spaced values | `np.linspace(0,1,5)` → `[0. .25 .5 .75 1.]` |
| `np.eye(n)` | Identity matrix | `np.eye(3)` → 3×3 diagonal of 1s |
| `np.random.rand(n)` | Random floats (0–1) | `np.random.rand(3)` |
| `np.random.randint(low, high, size)` | Random integers | `np.random.randint(1,10,5)` |

### 💻 Full Code Reference
```python
import numpy as np

np.zeros(5)                        # [0. 0. 0. 0. 0.]
np.zeros((2,3))                    # 2x3 matrix of zeros

np.ones(4)                          # [1. 1. 1. 1.]
np.ones((3,3))                      # 3x3 matrix of ones

np.arange(0, 10, 2)                 # [0 2 4 6 8]

np.linspace(0, 1, 5)                # [0. 0.25 0.5 0.75 1.]

np.eye(3)
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

np.full((2,2), 7)
# [[7 7]
#  [7 7]]

np.random.rand(3)                   # e.g. [0.42 0.87 0.15]
np.random.randint(1, 10, size=5)    # e.g. [3 7 1 9 5]
```

> 🧠 **Memory trick:** `zeros`, `ones`, `full` = "fill it with something." `arange`, `linspace` = "give me a range." `eye` = "diagonal ID." `random.*` = "surprise me."

---

## 📖 Lecture 6 — Array Properties
> 🔄 **Status: In Progress** — share your notes/code from this lecture and I'll merge them here with clear explanations.

---
---

## 📝 My Personal Notes / Doubts
*(Use this space anytime — questions, confusions, things to revisit)*

-

---
