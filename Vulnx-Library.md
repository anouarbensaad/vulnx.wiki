Vulnx is available as a library for both Python 2 & Python 3.

To install vulnx as a library, you can simply do
```bash
pip install vulnx --user
```
## example
```Python
import photon
vulnx.webhosting_info('http://example.com')
```

To make the gathering as flexible as possible, following optional arguments are present

|   Argument   |  Type | Default |
|:------------:|:-----:|:-------:|
|    timeout   |  int  |    3    |
|    threads   | float |    2    |
|     dorks    |  str  |   None  |
|   cms-info   |  str  |   None  |
| number-pages |  int  |    1    |
|   dork-list  |  str  |   None  |
|   port-scan  |  int  |    22   |