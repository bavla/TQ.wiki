# Blockmodeling and clustering with relational constraints

## Creating a file with TQs totals in Python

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

## Clustering with relational constraints in Pajek

In Pajek we make a hierarchical clustering with relational constraints. The dissimilarity is d(u,v) = 1 / tot(u,v) .
```
read Terror50tot.net
Network/Create new network/Transform/Line values/Power [-1]
Network/Create hierarchy/Clustering with RC/Run [Average, Tolerant, RUN]
Save partition (button) Terr50aveTol.clu
Select vector heights
Save vector (button) Terr50aveTolH.vec
```

## Visualization in R

We continue in R
```
> wdir <- "D:/vlado/work/Python/graph/JSON/tBM"
> setwd(wdir)
> source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")
> Net <- net2matrix("Terror50tot.net")
> dim(Net) 
> # Max / Tolerant
> RM <- RC2dendro("Terr50maxTol.clu")
> HM <- read.csv("Terr50maxTolH.vec",header=FALSE,skip=51)[[1]]
> RM$height <- HM
> RM$method <- "Maximum/Tolerant"
> RM$dist.method <- "Total"
> class(RM) <- "hclust"
> RM$call <- "Pajek.data"
> RM$labels <- rownames(Net)
> n <- nrow(Net); nm <- n-1
> RM$order <- orDendro(RM$merge,nm)
> plot(RM,hang=-1,cex=0.7,main="Terror 50/Maximum/Tolerant",lwd=1)
> CMT5 <- cutree(RM, k = 5)
> table(CMT5)
> # Average / Tolerant
> RI <- Pajek2R("Terr50avgTol.clu")
> HI <- read.csv("Terr50avgTolH.vec",header=FALSE,skip=51)[[1]]
> RI$height <- HI
> RI$method <- "Average/Tolerant"
> RI$dist.method <- "Total"
> class(RI) <- "hclust"
> RI$call <- "Pajek.data"
> RI$labels <- rownames(Net)
> RI$order <- orDendro(RI$merge,nm)
> plot(RI,hang=-1,cex=0.7,main="Terror 50/Average/Tolerant",lwd=1)
> CIT5 <- cutree(RI,k=5)
> table(CIT5)

```
[[https://github.com/bavla/TQ/blob/master/BM/Terr50maxTolDendro.png]]  [[https://github.com/bavla/TQ/blob/master/BM/Terr50avgTolDendro.png]]

It seems that the clustering space is not homogenous. We replace heights with the corresponding ranks.
```
> tmp <- RI$height; RI$height <- derivedTree(RI,'rank')
> plot(RI,hang=-1,cex=0.7,main="Terror 50/Average/Tolerant",lwd=1)
> RC <- list(merge=RI$merge,n=n)
> rC <- varCutree(RC,rep(1,50),1,15)
> table(rC$part)
 1  2  3  4  5  6 
15  8  3 13  9  2 
> RI$labels[rC$part==1]
 [1] "united_states" "attack"        "taliban"       "afghanistan"   "bin_laden"    
 [6] "military"      "country"       "tuesday"       "force"         "day"          
[11] "week"          "air"           "strike"        "pakistan"      "bomb"         
> RI$labels[rC$part==2]
[1] "people"    "pres_bush" "american"  "war"       "terrorism" "group"     "terrorist"
[8] "nation"   
> RI$labels[rC$part==3]
[1] "plane"  "hijack" "flight"
> RI$labels[rC$part==4]
 [1] "new_york"        "washington"      "official"        "world_trade_ctr" "security"       
 [6] "city"            "pentagon"        "time"            "tell"            "airport"        
[11] "tower"           "wednesday"       "police"         
> RI$labels[rC$part==5]
[1] "government" "leader"     "world"      "worker"     "office"     "minister"   "afghan"    
[8] "buildng"    "foreign"   
> RI$labels[rC$part==6]
[1] "anthrax" "new"    
> 
> vector2clu(rC$part,Clu="Terr50rank6.clu")
```
[[https://github.com/bavla/TQ/blob/master/BM/Terr50avgTolRankDendro.png]]

From the dendrogram, we see that there are 6 clusters. We save the partition in the file `Terr50rank6.clu`.

## Visualizing the network matrix - heatmap

https://cran.r-project.org/web/packages/plot.matrix/vignettes/plot.matrix.html

```
> library('plot.matrix')
> NN <- log2(Net)
> NN[NN == -Inf] <- NA 
> N <- NN[RI$order,RI$order]
> hc <- rev(heat.colors(50))
> plot(N,axis.col=list(side=1,las=2),axis.row=list(side=2,las=1),cex.axis=0.6,border=NA,
+ col=hc,na.col="cyan",main="Terror 50",xlab="",ylab="")
```
[[https://github.com/bavla/TQ/blob/master/BM/Terr50avgTolRankMat.png]]

https://www.rdocumentation.org/packages/grDevices/versions/3.6.2/topics/pdf

```
> pdf("matrix.pdf",width=12,height=12,paper="special")
> opar <- par()
> par(mar=c(7.0, 6.5, 4.1, 4.8))
> plot(N,axis.col=list(side=1,las=2),axis.row=list(side=2,las=1),cex.axis=0.9,border=NA,
+ col=hc,na.col="cyan",main="Terror 50",xlab="",ylab="")
> dev.off()
> par(opar)

```

## Activities between clusters

Back to Python

[W3 schools:numpy:arrays](https://www.w3schools.com/python/numpy/numpy_creating_arrays.asp); [Numpy:doc:basics](https://numpy.org/doc/stable/user/basics.rec.html#)
```
G.loadPajekClu(key="rank",file="Terr50rank6.clu")
C =   [ G.getNode(u,key="rank") for u in G._nodes ]

k = max(C)
A = np.empty((k, k),dtype='O')
for r in range(k):
    for c in range(k): A[r,c] = []
for e in G._links:
    u,v,d,r,w = G._links[e]
    i = C[u-1]-1; j = C[v-1]-1
    A[i,j] = TQ.sum(A[i,j],w['tq']) 
JS = json.dumps(A.tolist())
js = open("Activity6.json","w")
js.write(JS); js.close()
```

and back to R

```
> JSON <- "Activity6.json"
> library(jsonlite)
> Act <- fromJSON(JSON,flatten=TRUE)
> k <- length(Act)
```
We will use the approach from https://github.com/bavla/Cores/wiki/papTervis

```
> # get column labels
> ddir <- "D:/vlado/work/Python/graph/JSON/tcores/"
> JS <- paste(ddir,"terror/Ter12core.json",sep="")
> Core <- fromJSON(JS,flatten=TRUE)
> L <- unlist(Core$Tlabs)
> ind <- as.integer(names(L))
> cnam <- rep("",m); cnam[ind] <- unname(L)
> Tmin <- Core$time[1]; Tmax <- Core$time[2]
> # construct the matrix 
> n <- (k*(k+1))%/%2; m <- Tmax-Tmin
> T <- matrix(NA,nrow=n,ncol=m)

> colnames(T) <- cnam

```