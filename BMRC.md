# Blockmodeling and clustering with relational constraints

In Python we create a Pajek file `Terror50tot.net` with totals of TQs as weights
```
gdir = 'D:/vlado/work/Python/graph/Nets'
ndir = 'D:/vlado/work/Python/graph/JSON/tcores/json'
wdir = 'D:/vlado/work/Python/graph/JSON/tBM'
import sys, os, json, random
sys.path = [gdir]+sys.path; os.chdir(wdir)
from Nets import Network as N
from TQ import *
from datetime import datetime
import numpy as np
fJSON = ndir+'/Terror50.json'
G = N.loadNetsJSON(fJSON); G.delLoops(); G.Info()
for e in G._links:
    u,v,d,r,w = G._links[e]
    tq = w['tq']
    G.setLink(e,'tot',TQ.total(tq))
G.savePajek(file='Terror50tot.net',key='tot',coord=False)
```
In Pajek we make a hierarchical clustering with relational constraints. The dissimilarity is d(u,v) = 1 / tot(u,v) .
```
read Terror50tot.net
Network/Create new network/Transform/Line values/Power [-1]
Network/Create hierarchy/Clustering with RC/Run [Average, Tolerant, RUN]
Save partition (button) Terr50aveTol.clu
Select vector heights
Save vector (button) Terr50aveTolH.vec
```
We continue in R
```

```

```

```