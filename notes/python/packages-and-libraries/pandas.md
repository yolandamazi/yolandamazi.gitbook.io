---
description: >-
  The Pandas library is built on NumPy and provides easy-to-use  data 
  structures and data analysis tools for the Python  programming language.
---

# Pandas

## Import declaration

```python
import pandas as pd
```

## Pandas Structures

### Series

A one dimensional labeled array&#x20;capable of holding any data type&#x20;

```python
# 
s = pd.Series([value_1, value_2, value_3, value_4],index=[label_A, label_B, label_C, label_C]) 
# Example:
s = pd.Series([3, -5, 7, 4], index=['a','b','c','d']) 
```

### Dataframe

A two dimensional labeled data structure with columns of potentially different types

```python
#
data = { 'Column_1' : [value_1, value_2, value_3],
         'Column_2' : [value_1, value_2, value_3],
         'Column_3' : [value_1, value_2, value_3]}
df = pd.DataFrame(data, columns=['Column_1', 'Column_2', 'Column_3'])
# Example
data = { 'Country'    : ['Belgium', 'India', 'Brazil'],
         'Capital'    : ['Brussels', 'New Delhi', 'Brasilia'],
         'Population' : [11190846, 1303171035, 207847528]}
df = pd.DataFrame(data, columns=['Country', 'Capital', 'Population'])
```

<div><figure><img src="../../../.gitbook/assets/Captura de pantalla 2026-12-21 091831.png" alt=""><figcaption><p>Series Example</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (6).png" alt=""><figcaption><p>DataFrame Example</p></figcaption></figure></div>

## Dropping

It removes or deletes data from a data structure

```python
#Drop values from rows (axis=0)
s.drop(['a','c'])
s.drop(['a','c'], axis=0)
df.drop([0, 1])
df.drop([0, 1], axis=0)
#Drop values from columns(axis=1)
df.drop('Country', axis=1)
```

## Sort & Rank

* **sort\_index()**: sorts the data according to its index labels, not its values.
* **sort\_values()**: sorts the data according to its actual values.
* **rank()**: assigns a ranking to each value based on its size.

```python
#Sort by labels along an axis
s.sort_index()
df.sort_index()
#Sort by the values along an axis
s.sort_values()
df.sort_values(by='Country') # The column must be selected on DF
#Assign ranks to entries
s.rank()
df.rank()
```

## I/O

### Read and Write to CSV

```python
#
pd.read_csv('filename.csv')
df.to_csv('filename.csv')
# Example
pd.read_csv('file.csv', header=None, nrows=5)
df.to_csv('myDataFrame.csv')
```

### Read and Write to Excel

```python
#
pd.read_excel('filename.xlsx')
df.to_excel('filename.xlsx', sheet_name='Sheet_Name')
# Read multiple sheets from the same file
xlsx = pd.ExcelFile('filename.xlsx')
df = pd.read_excel(xlsx, 'Sheet_Name')

# Example
pd.read_excel('file.xlsx')
df.to_excel('myDataFrame.xlsx', sheet_name='Sheet_1')
xlsx = pd.ExcelFile('file.xls') #.xls is also an option
df = pd.read_excel(xlsx, 'Sheet_1')
```

## Read and Write to SQL Query or Database Table

* read\_sql() is a convenience wrapper around read\_sql\_table() and read\_sql\_query()

```python
from sqlalchemy import create_engine

engine = create_engine('sqlite:///:memory:')
pd.read_sql("SELECT * FROM my_table;", engine)
pd.read_sql_table('my_table', engine)
pd.read_sql_query("SELECT * FROM my_table;", engine)
df.to_sql( , en 'myDf' gine)
```

## Selection

### Getting

```python
#Get one element 
s[label]
#Get row/subset of a DataFrame
df[range/index] 

#Example 
s['b']
>>> -5
df[1:] 
>>> Country Capital Population
  1 India New Delhi 1303171035
  2 Brazil Brasília 207847528
```
