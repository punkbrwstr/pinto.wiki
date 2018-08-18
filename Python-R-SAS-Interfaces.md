It's easy to access Pinto's http interface from other languages.

Python using Pandas:

```
import pandas as pd
import urllib.parse

def pinto(expression):
    df = pd.read_csv("http://127.0.0.1:5556/pinto/csv?p="+urllib.parse.quote(expression),index_col=0,parse_dates=True)
    if len(df.index) > 2:
        df.index = pd.date_range(start=df.index[0],end=df.index[-1],freq=pd.infer_freq(df.index))
    return df
```

R using tidyverse:

```
library(tidyverse)

pinto <- function(expr) {
  data <- read_csv(paste0('http://127.0.0.1:5556/pinto/csv?p=', URLencode(expr)),guess_max=2000)
  return(data)
```


SAS:

```

%macro pinto(statement, dataset);
    data _NULL_;
    call symput('url',urlencode (&statement));
    run;
    %let urlname = url&sysindex ;
    filename &urlname url "http://127.0.0.1:5556/pinto/sas?p=&url" ;
    %put &url;
    %if not(%sysevalf(%superq(dataset)=,boolean)) %then %do ;
        proc import datafile=&urlname out=&dataset dbms=csv replace ;
        run ;
    %end ; %else %do ;
        data _NULL_ ;
            infile &urlname ;
        run;
    %end ;
%mend ;
```