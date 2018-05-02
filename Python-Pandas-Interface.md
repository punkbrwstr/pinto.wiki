It's easy to access Pinto's http interface from Python using Pandas.  

```
import pandas as pd
import urllib.parse

def pinto(expression):
    df = pd.read_csv("http://10.33.12.34:5556/pinto/csv?p="+urllib.parse.quote(expression),index_col=0,parse_dates=True)
    if len(df.index) > 0:
        df.index = pd.date_range(start=df.index[0],end=df.index[-1],freq=pd.infer_freq(df.index))
    return df
```