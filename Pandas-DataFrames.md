# DataFrame 是什麼

Pandas 的 DataFrame 是一個2維的資料結構，如同一個二維陣列，或是含有行(Column)、列(Row)的 table。

```python
import pandas as pd

data = {
    "calories": [420, 380, 390],
    "duration": [50, 40, 45]
}

myvar = pd.DataFrame(data)

print(myvar)
```

|label|calories|duration|
|-----|--------|--------|
|0    |420    |50|
|1    |380    |40|
|2    |390    |45|

# Locate Row

如上結果所示，DataFrames就像是含有行(Column)、列(Row)的 table。</br>
Pandas 使用 `loc` 的屬性值，回傳一個或多個特定的資料列

**範例一**

```python
print(myvar.loc[0])
```

```cmd
calories    420
duration     50
Name: 0, dtype: int64
```
> 範例一回傳的為一個 Pandas **Series**

**範例二**

```python
print(myvar.loc[[0,1]])
```

```cmd
   calories  duration
0       420        50
1       380        40
```
> 範例一回傳的為一個 Pandas **DataFrame**

# Named indexes

使用 `index` 參數，為 index 命名

```python
import pandas as pd

data = {
  "calories": [420, 380, 390],
  "duration": [50, 40, 45]
}

df = pd.DataFrame(data, index = ["day1", "day2", "day3"])

print(df) 
```

```cmd
        calories  duration
  day1       420        50
  day2       380        40
  day3       390        45
```

# Locate Named Indexes

使用 `loc` 指定被命名的 index 取得特定值

```python
print(df.loc["day2"])
```

```cmd
  calories    380
  duration     40
  Name: day2, dtype: int64
```

# Load Files Into a DataFrame

Pandas 支援載入檔案中的資料，轉變成 DataFrame

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df) 
```
> 後續有專門講述載入檔案資料的章節