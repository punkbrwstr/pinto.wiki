It's easy to access Pinto's http interface from Python.  

```
def pintoFetch(statement):
    import urllib
    import urllib2
    import json
    import pandas as pd
    import numpy as np

    url = 'http://127.0.0.1:5556/pinto?'
    params = urllib.urlencode({
      'statement': statement, 'omit_dates' : True
    })
    response = json.loads(urllib2.urlopen(url + params).read())
    if response['responseType'] == 'data':
        return pd.DataFrame(np.asarray(response['data']).T,columns=response['columns'],
                            index=pd.date_range(response['date_range']['start'],
                                response['date_range']['end'],freq=response['date_range']['freq']))
    elif response['responseType'] == 'messages':
        return response['messages']
    elif response['responseType'] == 'error':   
        raise Exception(response['exception']['detailMessage'])
```