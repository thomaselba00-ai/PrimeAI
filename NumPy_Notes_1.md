# 🐍 NumPy — AI Learning Series

<div>

**📂 Course:** AI &nbsp;|&nbsp; **📘 Topic:** NumPy &nbsp;|&nbsp; **📍 Now at:** Lecture 7

**Progress:** 🟩🟩🟩🟩🟩🟩⬜⬜⬜⬜ `6/10 lectures`

</div>

---

## 🗂️ Lecture Index

| # | Lecture | Difficulty | Status |
|:-:|---|:-:|:-:|
| 1 | [Introduction to NumPy](#-lecture-1--introduction-to-numpy) | 🟢 Easy | ✅ |
| 2 | [Installation and Use](#-lecture-2--installation-and-use) | 🟢 Easy | ✅ |
| 3 | [Python List VS NumPy Array](#-lecture-3--python-list-vs-numpy-array) | 🟢 Easy | ✅ |
| 4 | [Creating Array from List](#-lecture-4--creating-array-from-list) | 🟡 Medium | ✅ |
| 5 | [Creating Arrays Using Built-in Methods](#-lecture-5--creating-arrays-using-built-in-methods) | 🟡 Medium | ✅ |
| 6 | [Array Properties](#-lecture-6--array-properties) | 🟡 Medium | ✅ |

---
---

## 📖 Lecture 1 — Introduction to NumPy
`🟢 Easy`

> 💡 **One-line summary:** NumPy = a super-fast toolbox for doing math on big lists of numbers (called *arrays*).

### 🤔 Why does NumPy exist?
Imagine you have 1 million numbers and want to multiply each by 2.
- Normal Python list → loop through all 1 million → **slow** 🐢
- NumPy → one line of code, done **instantly** → **fast** 🚀

### 🔑 Key Points
| Concept | Explanation |
|---|---|
| **ndarray** | NumPy's core object — an N-dimensional array (1D, 2D, 3D...) |
| **Speed** | Written in C internally → much faster than pure Python |
| **Foundation** | Pandas, TensorFlow, PyTorch, Scikit-learn are all built on top of NumPy |
| **Use case** | Math, statistics, data science, machine learning, image processing |

> 🧠 **Analogy:** Python lists are a bicycle. NumPy arrays are a car — same job, way faster.

<details>
<summary>📝 <b>Assignment 1</b> — click to expand</summary>

1. In your own words (1-2 sentences), explain why NumPy is faster than a Python list.
2. Name 2 real-world fields where NumPy would be useful.
3. True or False: NumPy arrays can store multiple data types like a Python list.

<details>
<summary>✅ Check Answers</summary>

1. NumPy is faster because it's implemented in C internally and stores data in a fixed, compact format instead of Python's flexible (slower) object-based lists.
2. Any two of: Data Science, Machine Learning, Image Processing, Finance, Scientific Computing.
3. **False** — NumPy arrays must hold a single data type.

</details>
</details>

---

## 📖 Lecture 2 — Installation and Use
`🟢 Easy`

### ⚙️ Install
```bash
pip install numpy
```

### 📥 Import (always use this convention)
```python
import numpy as np
```
> 🌍 `np` is the industry-standard alias — every tutorial and codebase uses it.

### ✅ Check it worked
```python
print(np.__version__)
```

<details>
<summary>📝 <b>Assignment 2</b> — click to expand</summary>

1. Install NumPy on your system and print its version.
2. What would happen if you imported NumPy without the `as np` alias — would the code still work? Try `import numpy` and use `numpy.array([1,2,3])`.

<details>
<summary>✅ Check Answers</summary>

1. Output will be something like `2.0.1` depending on your installed version.
2. Yes, it would still work — `as np` is just a convention for shorter code, not a requirement.

</details>
</details>

---

## 📖 Lecture 3 — Python List VS NumPy Array
`🟢 Easy`

> 💡 **One-line summary:** Lists store *anything*, slowly. NumPy arrays store *one type of thing*, fast.

### ⚖️ Comparison Table
| Feature | 🐌 Python List | 🚀 NumPy Array |
|---|---|---|
| Speed | Slower | Much faster (C-optimized) |
| Memory | Uses more | Uses less (compact, fixed type) |
| Data types | Mixed types allowed | Single data type only |
| Math operations | No direct element-wise math | Full element-wise math support |
| Best for | General-purpose storage | Numerical / scientific computing |

### 🔍 See the difference
```python
# Python List → "*" REPEATS the list
list1 = [1, 2, 3]
print(list1 * 2)      # [1, 2, 3, 1, 2, 3]  😬

# NumPy Array → "*" MULTIPLIES each element
import numpy as np
arr1 = np.array([1, 2, 3])
print(arr1 * 2)        # [2 4 6]  ✅
```

> 🧠 **Memory trick:** Lists *repeat*, Arrays *calculate*.

<details>
<summary>📝 <b>Assignment 3</b> — click to expand</summary>

1. Predict the output (without running code): `[1, 2] + [3, 4]` for a Python list vs `np.array([1,2]) + np.array([3,4])` for a NumPy array.
2. Write code to create a list `[5, 10, 15]`, convert it to a NumPy array, and multiply it by 3.

<details>
<summary>✅ Check Answers</summary>

1. Python list: `[1, 2, 3, 4]` (concatenation). NumPy array: `[4 6]` (element-wise addition).
2.
```python
import numpy as np
lst = [5, 10, 15]
arr = np.array(lst)
print(arr * 3)   # [15 30 45]
```

</details>
</details>

---

## 📖 Lecture 4 — Creating Array from List
`🟡 Medium`

> 💡 **One-line summary:** `np.array()` turns a Python list into a NumPy array.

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

<details>
<summary>📝 <b>Assignment 4</b> — click to expand</summary>

1. Create a 1D array of your 5 favorite numbers.
2. Create a 2D array representing a 3x3 tic-tac-toe board using 0 (empty), 1 (X), 2 (O).
3. Challenge: create a 3D array representing 2 stacked 2x2 grids.

<details>
<summary>✅ Check Answers (sample)</summary>

```python
import numpy as np

# 1
arr = np.array([7, 14, 21, 42, 100])

# 2
board = np.array([[0,1,2],[1,0,0],[2,2,1]])

# 3 (challenge)
grid3d = np.array([[[1,2],[3,4]], [[5,6],[7,8]]])
```

</details>
</details>

---

## 📖 Lecture 5 — Creating Arrays Using Built-in Methods
`🟡 Medium`

> 💡 **One-line summary:** NumPy has shortcut functions so you never have to type out long arrays by hand.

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

> 🧠 **Memory trick:** `zeros/ones/full` = "fill it." `arange/linspace` = "give me a range." `eye` = "diagonal ID." `random.*` = "surprise me."

<details>
<summary>📝 <b>Assignment 5</b> — click to expand</summary>

1. Create a 4x4 identity matrix.
2. Create an array of even numbers from 0 to 20 using `arange`.
3. Create 10 evenly spaced values between 0 and 100 using `linspace`.
4. Generate 5 random integers between 50 and 100.

<details>
<summary>✅ Check Answers (sample)</summary>

```python
import numpy as np

# 1
np.eye(4)

# 2
np.arange(0, 21, 2)

# 3
np.linspace(0, 100, 10)

# 4
np.random.randint(50, 101, size=5)
```

</details>
</details>

---

## 📖 Lecture 6 — Array Properties
`🟡 Medium` &nbsp; ✅ **Done**

> 💡 **One-line summary:** Once an array exists, it carries built-in "properties" that tell you its shape, size, dimensions, and data type — no need to calculate these yourself.

### 🔑 Key Properties
| Property | What it tells you | Analogy |
|---|---|---|
| `.shape` | Rows & columns → e.g. `(3, 3)` | The dimensions of a box (like 3×3 tiles) |
| `.dtype` | The data type stored (int64, float64, etc.) | The "material" all elements are made of |
| `.size` | Total number of elements | Total tile count in the box |
| `.ndim` | Number of dimensions (1D/2D/3D...) | Is it a line, a sheet, or a cube? |

### 💻 Code (from lecture)
```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

print(arr.shape)   # (3, 3)  → 3 rows, 3 columns
print(arr, arr.dtype)   # int64 (whole numbers)
print(arr.size)    # 9  → total elements
print(arr.ndim)    # 2  → 2D array
```

**Output walkthrough:**
- `arr.shape` → `(3, 3)` — a 3×3 grid
- `arr.dtype` → `int64` — array holds integers
- `arr.size` → `9` — 3 rows × 3 columns = 9 total elements
- `arr.ndim` → `2` — it's a 2-dimensional array (a matrix)

### 🔄 Type Casting — `.astype()`

> 💡 **One-line summary:** `.astype()` converts an array's data type into another type (e.g., int → float).

```python
float_arr = arr.astype(np.float64)
print(float_arr, float_arr.dtype)
# [[1. 2. 3.]
#  [4. 5. 6.]
#  [7. 8. 9.]]  float64
```

**Why type casting matters:**
- Some operations (like division) need decimal precision → cast to `float64`
- Saving memory → cast a `float64` array down to `int32` if decimals aren't needed
- Compatibility → some ML/data libraries expect a specific dtype

> 🧠 **Memory trick:** `shape` = layout, `dtype` = material, `size` = total pieces, `ndim` = depth. `.astype()` = "change the material, keep the shape."

<details>
<summary>📝 <b>Assignment 6</b> — click to expand</summary>

1. Create a 2x4 array of your choice and print its `shape`, `size`, and `ndim`.
2. Check the `dtype` of an array created with decimal numbers like `[1.5, 2.5, 3.5]` — what dtype does NumPy assign automatically?
3. Take an integer array and cast it to `float32` instead of `float64`. Print the result and its dtype.
4. Challenge: What do you think `.ndim` would return for a 3D array like `np.array([[[1,2],[3,4]]])`? Verify by running the code.

<details>
<summary>✅ Check Answers (sample)</summary>

```python
import numpy as np

# 1
a = np.array([[1,2,3,4],[5,6,7,8]])
print(a.shape)   # (2, 4)
print(a.size)    # 8
print(a.ndim)    # 2

# 2
b = np.array([1.5, 2.5, 3.5])
print(b.dtype)   # float64 (NumPy auto-detects decimals as float)

# 3
c = np.array([10, 20, 30])
c32 = c.astype(np.float32)
print(c32, c32.dtype)   # [10. 20. 30.] float32

# 4 (challenge)
d = np.array([[[1,2],[3,4]]])
print(d.ndim)    # 3
```

</details>
</details>

---
---

## 📝 My Personal Notes / Doubts
*(Use freely — questions, confusions, things to revisit later)*

-

---

<div align="center">

**🎯 Next up:** Lecture 7

</div>
