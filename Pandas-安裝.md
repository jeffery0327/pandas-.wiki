# 使用 pip 安裝

```cmd
pip install pandas
```

## 使用簡單的 sample python code 測試安裝成功與得知 pandas 版本

```python
import pandas as pd

print(pd.__version__)

mydataset = {
    'cars' : ["BMW","Volvo","Ford"],
    'passings' : [3,7,2]
}

myvar = pd.DataFrame(mydataset)

print(myvar)
```