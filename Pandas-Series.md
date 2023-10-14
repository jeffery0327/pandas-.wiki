# Series 是什麼

Pandas Series 就像是 table 的欄位(Column)，是一個任意型態的一維陣列

```python
import pandas as pd

a = [1,7,2]

myvar = pd.Series(a)

print(myvar)
```

|label|value|
|-----|-----|
|0    |1    |
|1    |7    |
|2    |2    |

# Labels 

如果沒有特別指定 Label 會是資料的 index，index從0開始，**可以使用label值讀取特定資料**

```python
print(myvar[0])
```

# Create Labels

使用 `index` 參數，可以為你的 Label 命名

```python
import pandas as pd

a = [1,7,2]

|output|
|-|
|1|

myvar = pd.Series(a,index = ['x','y','z'])

print(myvar)
```

|label|value|
|-----|-----|
|x    |1    |
|y    |7    |
|z    |2    |

當有為 Label 命名時，可以使用名稱找尋指定值

```python
print(myvar["y"])
```
|output |
|-|
|7|

# Key/Value Objects as Series
創建 Series 時，可以直接使用由 key/Value 組成的結構，例如 dictionary

```python
import pandas as pd

calories = {"day1":420, "day2": 380, "day3": 390}

myvar = pd.Series(calories)

print(myvar)
```
|label|value|
|-----|-----|
|day1 |420  |
|day2 |380  |
|day3 |390  |

> dictionary 的 key 會轉變成 label

可以藉由 `index` 來指定要轉變的資料

```python
import pandas as pd

calories = {"day1":420, "day2": 380, "day3": 390}

myvar = pd.Series(calories,index=["day1","day2"])

print(myvar)


```

|label|value|
|-----|-----|
|day1 |420  |
|day2 |380  |

# DataFrames

DataFrames 為 pandas 中的多維度資料集

Series 像是 table 中的欄位(Column)，而 DataFrames 是整個 table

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
