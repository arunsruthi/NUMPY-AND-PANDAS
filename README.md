Link---https://colab.research.google.com/drive/1LkLU0ZFP6jbb3Cof7B9WAXQ7MtFrVSi0?usp=sharing.<br>

---

## 1. NumPy Array Operations

NumPy (`import numpy as np`) provides the `ndarray`—a fast, homogeneous, multidimensional array optimized for vectorized numerical computing.

* **Array Creation**
* **1D Array:** `arr = np.array([22.5, 25.3, ...])` creates a single-axis array of shape `(n,)`.
* **2D Array:** `arr2d = np.array([[row1], [row2]])` creates a matrix of shape `(rows, cols)`.


* **Inspection Attributes**
* `arr.shape` — Tuple showing dimensions (e.g., `(7,)` or `(2, 7)`).
* `arr.dtype` — Data type of elements (e.g., `float64`, `int64`).
* `arr.size` — Total number of elements in the array.


* **Vectorized Operations & Aggregations**
* Arithmetic runs element-wise without `for` loops: `fahrenheit = (celsius * 9 / 5) + 32`.
* Built-in summary functions: `np.max(arr)`, `np.min(arr)`, `np.mean(arr)`.


* **Indexing & Slicing (`start:stop:step`)**
* **1D Slicing:** `arr[:3]` (first 3), `arr[-2:]` (last 2), `arr[2:5]` (indices 2, 3, 4).
* **2D Slicing (`arr[row_slice, col_slice]`):** `arr[0]` selects Row 1; `arr[:, -2:]` selects the last 2 columns across all rows.





---

## 2. Pandas Series

A Pandas `Series` (`import pandas as pd`) is a 1D labeled array capable of holding any data type, pairing values with an explicit index.

* **Creation**
* `s = pd.Series(data_list, index=label_list)` attaches custom labels (e.g., `'Rank1'`, `'Rank2'`) to values.


* **Indexing & Filtering**
* `s[0]` / `s.iloc[0]` — Access by integer position (`0`-based).
* `s.loc['Rank1':'Rank3']` — Access by index label (note: `.loc` label slices are **inclusive** of the end label).
* **Boolean Masking:** `mask = s > 90` creates a `True`/`False` Series; `s[mask]` filters matching rows, and `s[mask].index` retrieves their labels.


* **Manipulation**
* **Update:** `s.loc['Rank1'] = 100` modifies a value in place by label.
* **Delete:** `s = s.drop('Rank5')` (or `s.drop(s.index[-1])`) returns a new Series without the specified label.
* **Vectorized Math:** `cgpa = s / 10` divides every value by `10` at once.





---

## 3. Pandas DataFrame

A `DataFrame` is a 2D labeled tabular data structure (rows and columns), similar to a spreadsheet or SQL table.

* **Creation**
* `df = pd.DataFrame({'Col1': [...], 'Col2': [...]})` builds a table from a dictionary of lists.


* **Inspection & Exploration**
* `df.head(n)` / `df.tail(n)` — First or last `n` rows (defaults to `5`).
* `df.shape` — `(rows, columns)` tuple.
* `df.columns` / `df.dtypes` — Column names and per-column data types.
* `df['Col'].unique()` — Distinct values in a column.
* `df['Col'].value_counts()` — Frequency count of each unique value.


* **Selection & Subsetting**
* `df[['ColA', 'ColB']]` — Select multiple columns by name.
* `df.iloc[:, -3:]` — Positional slicing for all rows (`:`) and the last 3 columns (`-3:`).
* **Compound Filtering:** `df[(df['Region'] == 'North') & (df['Amount'] > 200)]` — Wrap each condition in parentheses and use `&` (AND), `|` (OR), or `~` (NOT).


* **Grouping & Aggregation**
* `df.groupby('Region')['Amount'].mean()` — Splits data into groups by `'Region'` and computes the mean `'Amount'` per group.


* **Manipulation**
* **Conditional Update:** `df.loc[df['TransactionID'] == 102, 'Amount'] = 165` safely updates matching cells.
* **Add Column:** `df['Discount'] = df['Amount'] * 0.10` creates a new computed column.
* **Drop Rows:** `df = df[df['TransactionID'] != 109]` filters out unwanted rows.
* **Drop Columns:** `df = df.drop(columns=['Discount'])` removes specified columns.
# NUMPY-AND-PANDAS<BR>


---

## 1. NumPy Array Operations

NumPy (`import numpy as np`) provides the `ndarray`—a fast, homogeneous, multidimensional array optimized for vectorized numerical computing.

* **Array Creation**
* **1D Array:** `arr = np.array([22.5, 25.3, ...])` creates a single-axis array of shape `(n,)`.
* **2D Array:** `arr2d = np.array([[row1], [row2]])` creates a matrix of shape `(rows, cols)`.


* **Inspection Attributes**
* `arr.shape` — Tuple showing dimensions (e.g., `(7,)` or `(2, 7)`).
* `arr.dtype` — Data type of elements (e.g., `float64`, `int64`).
* `arr.size` — Total number of elements in the array.


* **Vectorized Operations & Aggregations**
* Arithmetic runs element-wise without `for` loops: `fahrenheit = (celsius * 9 / 5) + 32`.
* Built-in summary functions: `np.max(arr)`, `np.min(arr)`, `np.mean(arr)`.


* **Indexing & Slicing (`start:stop:step`)**
* **1D Slicing:** `arr[:3]` (first 3), `arr[-2:]` (last 2), `arr[2:5]` (indices 2, 3, 4).
* **2D Slicing (`arr[row_slice, col_slice]`):** `arr[0]` selects Row 1; `arr[:, -2:]` selects the last 2 columns across all rows.





---

## 2. Pandas Series

A Pandas `Series` (`import pandas as pd`) is a 1D labeled array capable of holding any data type, pairing values with an explicit index.

* **Creation**
* `s = pd.Series(data_list, index=label_list)` attaches custom labels (e.g., `'Rank1'`, `'Rank2'`) to values.


* **Indexing & Filtering**
* `s[0]` / `s.iloc[0]` — Access by integer position (`0`-based).
* `s.loc['Rank1':'Rank3']` — Access by index label (note: `.loc` label slices are **inclusive** of the end label).
* **Boolean Masking:** `mask = s > 90` creates a `True`/`False` Series; `s[mask]` filters matching rows, and `s[mask].index` retrieves their labels.


* **Manipulation**
* **Update:** `s.loc['Rank1'] = 100` modifies a value in place by label.
* **Delete:** `s = s.drop('Rank5')` (or `s.drop(s.index[-1])`) returns a new Series without the specified label.
* **Vectorized Math:** `cgpa = s / 10` divides every value by `10` at once.

## 3. Pandas DataFrame

A `DataFrame` is a 2D labeled tabular data structure (rows and columns), similar to a spreadsheet or SQL table.

* **Creation**
* `df = pd.DataFrame({'Col1': [...], 'Col2': [...]})` builds a table from a dictionary of lists.


* **Inspection & Exploration**
* `df.head(n)` / `df.tail(n)` — First or last `n` rows (defaults to `5`).
* `df.shape` — `(rows, columns)` tuple.
* `df.columns` / `df.dtypes` — Column names and per-column data types.
* `df['Col'].unique()` — Distinct values in a column.
* `df['Col'].value_counts()` — Frequency count of each unique value.


* **Selection & Subsetting**
* `df[['ColA', 'ColB']]` — Select multiple columns by name.
* `df.iloc[:, -3:]` — Positional slicing for all rows (`:`) and the last 3 columns (`-3:`).
* **Compound Filtering:** `df[(df['Region'] == 'North') & (df['Amount'] > 200)]` — Wrap each condition in parentheses and use `&` (AND), `|` (OR), or `~` (NOT).


* **Grouping & Aggregation**
* `df.groupby('Region')['Amount'].mean()` — Splits data into groups by `'Region'` and computes the mean `'Amount'` per group.

* **Manipulation**
* **Conditional Update:** `df.loc[df['TransactionID'] == 102, 'Amount'] = 165` safely updates matching cells.
* **Add Column:** `df['Discount'] = df['Amount'] * 0.10` creates a new computed column.
* **Drop Rows:** `df = df[df['TransactionID'] != 109]` filters out unwanted rows.
* **Drop Columns:** `df = df.drop(columns=['Discount'])` removes specified columns.
