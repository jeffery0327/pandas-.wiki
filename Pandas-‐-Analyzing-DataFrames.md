# Viewing the Data

`head()` 為快速取得 DataFrame 概貌的其中一種方法。
`head(n: int)` 會列出前 n 個資料

```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.head(10))
```

```cmd
```
