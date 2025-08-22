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


````markdown
## 🎯 Selection & Indexing in Pandas  

### 🔹 Selecting Columns  

**1. Single Column**  
```python
df["Name"]
````

**Output:**

```
0    Akash
1     Ravi
2     Neha
Name: Name, dtype: object
```

**2. Multiple Columns**

```python
df[["Name", "City"]]
```

**Output:**

| Name  | City   |
| ----- | ------ |
| Akash | Delhi  |
| Ravi  | Mumbai |
| Neha  | Pune   |

---

### 🔹 Selecting Rows

**1. By Index (iloc – integer location)**

```python
df.iloc[0]    # First row
```

**Output:**

```
Name    Akash
Age        25
City     Delhi
Name: 0, dtype: object
```

```python
df.iloc[0:2]  # First two rows
```

**2. By Label (loc – label based)**

```python
df.loc[0]     # Row with index 0
```

```python
df.loc[0:1, ["Name", "City"]]   # Rows 0–1, specific columns
```

---

### 🔹 Conditional Selection (Filtering)

**1. Simple Condition**

```python
df[df["Age"] > 24]
```

**Output:**

| Name  | Age | City   |
| ----- | --- | ------ |
| Akash | 25  | Delhi  |
| Ravi  | 30  | Mumbai |

**2. Multiple Conditions**

```python
df[(df["Age"] > 24) & (df["City"] == "Delhi")]
```

**Output:**

| Name  | Age | City  |
| ----- | --- | ----- |
| Akash | 25  | Delhi |

---

### 🔹 Slicing Rows

```python
df[1:3]   # Rows 1 to 2
```

---

### 🔹 Setting Index

```python
df.set_index("Name", inplace=True)
print(df)
```

**Output:**

| Name  | Age | City   |
| ----- | --- | ------ |
| Akash | 25  | Delhi  |
| Ravi  | 30  | Mumbai |
| Neha  | 22  | Pune   |

Now you can select by label:

```python
df.loc["Akash"]
```

````markdown
## 🧹 Data Cleaning in Pandas  

### 🔹 Handling Missing Values  

**1. Check Missing Values**  
```python
df.isnull().sum()
````

**2. Drop Missing Values**

```python
df.dropna(inplace=True)
```

**3. Fill Missing Values**

```python
df["Age"].fillna(df["Age"].mean(), inplace=True)
```

---

### 🔹 Removing Duplicates

**1. Check for Duplicates**

```python
df.duplicated()
```

**2. Drop Duplicates**

```python
df.drop_duplicates(inplace=True)
```

---

### 🔹 Renaming Columns

```python
df.rename(columns={"Name": "FullName", "City": "Location"}, inplace=True)
```

---

### 🔹 Replacing Values

```python
df["City"].replace({"Delhi": "New Delhi"}, inplace=True)
```

---

### 🔹 Changing Data Types

```python
df["Age"] = df["Age"].astype(float)
```

---

### 🔹 String Operations

```python
df["Name"] = df["Name"].str.upper()
df["City"] = df["City"].str.lower()
```

---

### 🔹 Removing Whitespace

```python
df["Name"] = df["Name"].str.strip()
```

---

### 🔹 Apply Functions

```python
df["AgeGroup"] = df["Age"].apply(lambda x: "Young" if x < 25 else "Adult")
```


````markdown
## 📊 Aggregation & GroupBy in Pandas  

### 🔹 Basic Aggregations  

```python
df["Age"].sum()        # Sum of values
df["Age"].mean()       # Average
df["Age"].min()        # Minimum
df["Age"].max()        # Maximum
df["Age"].count()      # Count of non-null values
df["Age"].median()     # Median
df["Age"].std()        # Standard deviation
````

---

### 🔹 Multiple Aggregations with `agg()`

```python
df["Age"].agg(["min", "max", "mean", "std"])
```

---

### 🔹 Grouping Data

```python
df.groupby("City")["Age"].mean()
```

➡ Groups by city and calculates average age.

---

### 🔹 Multiple Aggregations per Group

```python
df.groupby("City")["Age"].agg(["min", "max", "mean"])
```

---

### 🔹 Group By Multiple Columns

```python
df.groupby(["City", "Gender"])["Age"].mean()
```

---

### 🔹 Value Counts (Frequency Count)

```python
df["City"].value_counts()
```

---

### 🔹 Pivot Table

```python
pd.pivot_table(df, values="Age", index="City", columns="Gender", aggfunc="mean")
```


````markdown
## 🔗 Merging & Joining in Pandas  

In real-world datasets, you often need to combine multiple tables. Pandas provides powerful functions like `merge()`, `join()`, and `concat()` to handle relational-style data operations.  

---

### 🔹 1. Merging DataFrames (like SQL JOINs)  

Use `pd.merge()` to combine DataFrames on common keys.  

```python
import pandas as pd  

# Example DataFrames
employees = pd.DataFrame({
    "EmpID": [1, 2, 3, 4],
    "Name": ["Alice", "Bob", "Charlie", "David"],
    "DeptID": [101, 102, 101, 103]
})

departments = pd.DataFrame({
    "DeptID": [101, 102, 103],
    "Department": ["HR", "IT", "Finance"]
})

# Inner Join (default)
pd.merge(employees, departments, on="DeptID")
````

✅ **Output Example:**

```
   EmpID    Name  DeptID Department
0      1   Alice     101        HR
1      3 Charlie     101        HR
2      2     Bob     102        IT
3      4   David     103   Finance
```

---

### 🔹 2. Different Types of Joins

Just like SQL:

```python
# Left Join
pd.merge(employees, departments, on="DeptID", how="left")

# Right Join
pd.merge(employees, departments, on="DeptID", how="right")

# Outer Join
pd.merge(employees, departments, on="DeptID", how="outer")
```

✅ **Join Types Summary:**

* `inner` → keeps only matching rows (default).
* `left` → keeps all rows from left DataFrame.
* `right` → keeps all rows from right DataFrame.
* `outer` → keeps all rows from both DataFrames (fills missing with NaN).

---

### 🔹 3. Joining on Multiple Keys

You can merge using multiple columns.

```python
# Example with multiple keys
sales = pd.DataFrame({
    "Store": ["A", "A", "B", "B"],
    "Year": [2021, 2022, 2021, 2022],
    "Revenue": [100, 150, 80, 120]
})

targets = pd.DataFrame({
    "Store": ["A", "A", "B", "B"],
    "Year": [2021, 2022, 2021, 2022],
    "Target": [90, 160, 100, 110]
})

pd.merge(sales, targets, on=["Store", "Year"])
```

✅ **Output Example:**

```
  Store  Year  Revenue  Target
0     A  2021      100      90
1     A  2022      150     160
2     B  2021       80     100
3     B  2022      120     110
```

---

### 🔹 4. Joining Using `DataFrame.join()`

`join()` is a convenient way to combine DataFrames by index.

```python
# Index-based join
salaries = pd.DataFrame({"Salary": [4000, 5000, 6000]}, index=["Alice", "Bob", "Charlie"])
bonuses = pd.DataFrame({"Bonus": [400, 600, 800]}, index=["Alice", "Bob", "Charlie"])

salaries.join(bonuses)
```

✅ **Output Example:**

```
         Salary  Bonus
Alice      4000    400
Bob        5000    600
Charlie    6000    800
```

---

### 🔹 5. Concatenation

`pd.concat()` stacks DataFrames either vertically (rows) or horizontally (columns).

```python
# Vertical stacking
df1 = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
df2 = pd.DataFrame({"A": [5, 6], "B": [7, 8]})

pd.concat([df1, df2], ignore_index=True)

# Horizontal stacking
pd.concat([df1, df2], axis=1)
```

✅ **Output Example (Vertical):**

```
   A  B
0  1  3
1  2  4
2  5  7
3  6  8
```

---

📌 **Summary of Merge/Join Functions:**

* `merge()` → SQL-style joins on columns or indexes.
* `join()` → Convenient index-based join.
* `concat()` → Stack DataFrames vertically/horizontally.

---




````markdown
## 📊 Sorting & Ranking in Pandas  

### 🔹 Sorting by Values  

```python
import pandas as pd  

df = pd.DataFrame({
    "Name": ["A", "B", "C", "D"],
    "Age": [24, 19, 27, 22],
    "Score": [85, 90, 78, 95]
})

# Sort by a single column
df.sort_values(by="Age")

# Sort descending
df.sort_values(by="Score", ascending=False)

# Sort by multiple columns
df.sort_values(by=["Age", "Score"], ascending=[True, False])
````

---

### 🔹 Sorting by Index

```python
# Sort rows by index
df.sort_index()

# Sort columns by name
df.sort_index(axis=1)
```

---

### 🔹 Ranking

```python
# Rank values (default: average ranking for ties)
df["Rank_Score"] = df["Score"].rank()

# Rank with method = "first" (tie-breaking by order)
df["Rank_Age"] = df["Age"].rank(method="first")

# Rank in descending order
df["Rank_Desc"] = df["Score"].rank(ascending=False)
```



````markdown
## 📊 Grouping & Aggregation in Pandas  

Grouping and aggregation are powerful tools in Pandas to summarize and analyze datasets.  

---

### 🔹 1. Grouping Data  

Use `groupby()` to split data into groups based on column values.  

```python
import pandas as pd  

df = pd.DataFrame({
    "Department": ["HR", "IT", "HR", "Finance", "IT", "Finance"],
    "Employee": ["A", "B", "C", "D", "E", "F"],
    "Salary": [4000, 6000, 4200, 5200, 5800, 4900],
    "Bonus": [400, 600, 500, 700, 650, 550]
})

# Group by one column → Average salary per department
df.groupby("Department")["Salary"].mean()

# Group by multiple columns → Count employees per Department+Bonus
df.groupby(["Department", "Bonus"]).size()
````

✅ **Output Example (group by Department, Salary mean):**

```
Department
Finance    5050.0
HR         4100.0
IT         5900.0
Name: Salary, dtype: float64
```

---

### 🔹 2. Aggregation

Aggregation applies functions like `mean`, `sum`, `max`, etc. on groups.

```python
# Multiple aggregations
df.groupby("Department")["Salary"].agg(["mean", "sum", "max"])

# Named aggregations (custom column names)
df.groupby("Department").agg(
    avg_salary=("Salary", "mean"),
    total_bonus=("Bonus", "sum")
)
```

✅ **Output Example (named aggregations):**

```
           avg_salary  total_bonus
Department                        
Finance        5050.0         1250
HR             4100.0          900
IT             5900.0         1250
```

---

### 🔹 3. Transformation

`transform()` returns a DataFrame with the same shape as input, applying functions inside groups.

```python
# Normalize salary within each department
df["Salary_Normalized"] = df.groupby("Department")["Salary"].transform(lambda x: x / x.max())
print(df)
```

✅ **Output Example:**

```
  Department Employee  Salary  Bonus  Salary_Normalized
0        HR        A    4000    400           0.952381
1        IT        B    6000    600           1.000000
2        HR        C    4200    500           1.000000
3   Finance        D    5200    700           1.000000
4        IT        E    5800    650           0.966667
5   Finance        F    4900    550           0.942308
```

---

### 🔹 4. Filtering Groups

You can remove groups that don’t satisfy a condition using `filter()`.

```python
# Keep only groups with average salary > 5000
filtered = df.groupby("Department").filter(lambda x: x["Salary"].mean() > 5000)
print(filtered)
```

✅ **Output Example:**

```
  Department Employee  Salary  Bonus  Salary_Normalized
1        IT        B    6000    600           1.000000
4        IT        E    5800    650           0.966667
3   Finance        D    5200    700           1.000000
5   Finance        F    4900    550           0.942308
```

---

📌 **Summary of Grouping Functions:**

* `groupby()` → Split dataset by column(s).
* `agg()` → Apply one or many aggregation functions.
* `transform()` → Apply function, return same shape.
* `filter()` → Keep/remove groups based on condition.

---









