# 📊 Pandas DataFrame Cheat Sheet

This repository contains a **comprehensive Pandas DataFrame cheat sheet** with examples.  
You can use it as a quick reference while working with data in Python.

---
## 🏗️ Create & Inspect DataFrames
Perfect 👍 You want the **README style with explanations + code examples + sample output**.
Here’s the **full Section 2 (Create & Inspect DataFrames)** written as it should appear in your `README.md`:

---

## 🏗️ Create & Inspect DataFrames

### 🔹 Creating DataFrames

**1. From Dictionary**

```python
import pandas as pd

data = {
    "Name": ["Akash", "Ravi", "Neha"],
    "Age": [25, 30, 22],
    "City": ["Delhi", "Mumbai", "Pune"]
}

df = pd.DataFrame(data)
print(df)
```

**Output:**

| Name  | Age | City   |
| ----- | --- | ------ |
| Akash | 25  | Delhi  |
| Ravi  | 30  | Mumbai |
| Neha  | 22  | Pune   |

---

**2. From List of Lists**

```python
data = [
    ["Akash", 25, "Delhi"],
    ["Ravi", 30, "Mumbai"],
    ["Neha", 22, "Pune"]
]

df = pd.DataFrame(data, columns=["Name", "Age", "City"])
print(df)
```

---

**3. From CSV Files**

```python
# Read from CSV
df = pd.read_csv("data.csv")

# Write to CSV
df.to_csv("output.csv", index=False)
```

---

### 🔹 Inspecting DataFrames

**1. View First/Last Rows**

```python
df.head()    # First 5 rows
df.tail(2)   # Last 2 rows
```

---

**2. Shape of DataFrame**

```python
df.shape
# Output: (3, 3)  → 3 rows, 3 columns
```

---

**3. Column Names**

```python
df.columns
# Output: Index(['Name', 'Age', 'City'], dtype='object')
```

---

**4. Data Types**

```python
df.dtypes
```

---

**5. Info Summary**

```python
df.info()
```

---

**6. Statistical Summary**

```python
df.describe()
```

---

✅ That completes the **Create & Inspect** section.

Do you want me to continue with **Section 3: Selection & Indexing (loc, iloc, slicing, filtering, etc.)** in the same README style (with code + explanations + sample outputs)?
