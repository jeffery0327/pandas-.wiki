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

```python
import pandas as pd

data = {
    "calories": [420, 380, 390],
    "duration": [50, 40, 45]
}

myvar = pd.DataFrame(data)

print(myvar.loc[0])
```

> 範例回傳的為一個 Pandas **Series**