# Read JSON

大數據集通常儲存或提取為 JSON 格式

JSON 是純文字格式，但是有物件的特性，Pandas 可以相容

```python
import pandas as pd

df = pd.read_json('data.json')

print(df.to_string)
```

```

> `to_string` 可以顯示完整的 DataFrame

# Dictionary as JSON

> JSON = PYTHON Dictionary
> JSON 和 PYTHON 的 Dictionary 有相同的資料格式

如果 JSON 資料為 Python Dictionary，Pandas 可以直接轉換為 DataFrame.

```python
import pandas as pd

data = {
  "Duration":{
    "0":60,
    "1":60,
    "2":60,
    "3":45,
    "4":45,
    "5":60
  },
  "Pulse":{
    "0":110,
    "1":117,
    "2":103,
    "3":109,
    "4":117,
    "5":102
  },
  "Maxpulse":{
    "0":130,
    "1":145,
    "2":135,
    "3":175,
    "4":148,
    "5":127
  },
  "Calories":{
    "0":409,
    "1":479,
    "2":340,
    "3":282,
    "4":406,
    "5":300
  }
}

df = pd.DataFrame(data)

print(df) 
```

```cmd
   Duration  Pulse  Maxpulse  Calories
0        60    110       130       409
1        60    117       145       479
2        60    103       135       340
3        45    109       175       282
4        45    117       148       406
5        60    102       127       300
```