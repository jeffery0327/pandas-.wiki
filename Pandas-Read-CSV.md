# Read CSV Files

CSV(用逗點分隔的資料格式)是一種簡單的儲存大數據的方法

CSV 使用純文字與容易理解的格式，使得大家容易閱讀，而 Pandas 也是如此

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.to_string()) 
```

> `to_string()` 可以印出全部的 DataFramesd

如果你的資料很多列，Pandas 預設印出前五列和後五列

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df) 
```

```cmd
     Duration  Pulse  Maxpulse  Calories
0          60    110       130     409.1
1          60    117       145     479.0
2          60    103       135     340.0
3          45    109       175     282.4
4          45    117       148     406.0
..        ...    ...       ...       ...
164        60    105       140     290.8
165        60    110       145     300.0
166        60    115       145     310.2
167        75    120       150     320.4
168        75    125       150     330.4
```

# max_rows

最大能顯示的資料列數量定義於 Pandas options 設定

可以印出 `pd.options.display.max_rows` 來確認你的系統中的最大顯示資料列數

```python
print(pd.options.display.max_rows)
```

```
60
```

可以自己設定最大顯示資料列數

```python
import pandas as pd

pd.options.display.max_rows = 9999

df = pd.read_csv('data.csv')

print(df)
```

將預設顯示列數更改為9999