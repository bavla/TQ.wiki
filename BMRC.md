# Blockmodeling and clustering with relational constraints
August/September 2021 for EUSN 2021

We will illustrate the approach by analyzing the file [Terror50.json](https://github.com/bavla/TQ/blob/master/BM/Terror50.json).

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

We continue in R following the scheme from
[cluster](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:clu:cluster):
```
> wdir <- "D:/vlado/work/Python/graph/JSON/tBM"
> setwd(wdir)
> source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")
> Net <- net2matrix("Terror50tot.net")
> dim(Net) 
> n <- nrow(Net); nm <- n-1
> # Max / Tolerant
> RM <- RC2dendro("Terr50maxTol.clu")
> HM <- read.csv("Terr50maxTolH.vec",header=FALSE,skip=51)[[1]]
> RM$height <- HM
> RM$method <- "Maximum/Tolerant"
> RM$dist.method <- "Total"
> class(RM) <- "hclust"
> RM$call <- "Pajek.data"
> RM$labels <- rownames(Net)
> RM$order <- orDendro(RM$merge,nm)
> plot(RM,hang=-1,cex=0.7,main="Terror 50/Maximum/Tolerant",lwd=1)
> CMT5 <- cutree(RM, k = 5)
> table(CMT5)
> # Average / Tolerant
> RI <- RC2dendro("Terr50avgTol.clu")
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
[[https://github.com/bavla/TQ/blob/master/BM/Terr50maxiTolDendro.png]]  [[https://github.com/bavla/TQ/blob/master/BM/Terr50miniTolDendro.png]][[https://github.com/bavla/TQ/blob/master/BM/Terr50avgTolDendro.png]]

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

To produce heatmaps we will use the package 
[plot.matrix](https://cran.r-project.org/web/packages/plot.matrix/vignettes/plot.matrix.html):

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
> Tmin <- Core$time[1]; Tmax <- Core$time[2]
> # construct the matrix 
> n <- (k*(k+1))%/%2; m <- Tmax-Tmin
> T <- matrix(NA,nrow=n,ncol=m)
> ind <- as.integer(names(L))
> cnam <- rep("",m); cnam[ind] <- unname(L)
> colnames(T) <- cnam
> i <- 0; rnam <- rep("",n)
> for(u in 1:k) { 
+   R <- Act[[u]]
+   for(v in u:k) {
+     i <- i+1; rnam[i] <- paste(u,":",v,sep=""); L <- R[[v]]  
+     for(j in 1:nrow(L)){
+       tq <- L[j,]; s <- tq[1]; f <- tq[2]; w <- tq[3]
+       for(t in (s-Tmin+1):(f-Tmin)) T[i,t] <- w
+ } } }
> rownames(T) <- rnam
> T[,1:12]
    sep-11 sep-12 sep-13 sep-14 sep-15 sep-16 sep-17 sep-18 sep-19 sep-20 sep-21 sep-22
1:1    191    279    155    151    321    229    115    115    125    105    119     70
1:2     86     93     32     47     83     66     29     30     31     21     23     13
1:3     34     50     22     10     21     12     10      6      7      6      7      6
1:4    145    183     79     49    131     87     36     51     55     54     32     22
1:5     44     21     11     18     24     12     12     17     18     13      7      8
1:6      5      3     NA     NA     NA     NA     NA      1      1     NA     NA      2
2:2     70     56     10     20     34     29     22     31     31     18     23     17
2:3      6      1      1      9      6     NA     NA      2      2     NA     NA     NA
2:4     42     44     20     18     16     18     11     13     14     11      5      5
2:5      8     28      3      9     12      4      3      6      7      7      8      2
2:6     NA     NA     NA     NA      2      1     NA      2      2     NA     NA     NA
3:3     53     77     42     17     28     16      5      6      6     10      5      1
3:4     30     44     29     26     25     18      8      1      1      4      8      3
3:5      1      1     NA      1     NA     NA     NA     NA     NA     NA     NA     NA
3:6     NA     NA     NA      1     NA     NA     NA     NA     NA     NA     NA     NA
4:4    378    373    172    138    209    139     60     65     68     68     65     27
4:5     16     30     12      8      8     NA      5      2      2      5      3      1
4:6     NA      3     NA     NA     NA     NA     NA     NA     NA     NA     NA     NA
5:5     66     44     19      6     20     12     18     17     18     16     12      4
5:6     NA      1     NA     NA     NA      1     NA     NA     NA     NA     NA     NA
6:6     NA     NA     NA     NA     NA      2     NA     NA     NA     NA     NA     NA
> Tot <- matrix(0,nrow=k,ncol=k)
> i <- 0; rs <- rowSums(T,na.rm=TRUE)
> for(u in 1:k) for(v in u:k) {i <- i+1; Tot[u,v] <- Tot[v,u] <- rs[i]} 
> rownames(Tot) <- colnames(Tot) <- as.character(1:k)
> Tot
     1    2   3    4   5  6
1 5511 1398 539 1931 514 69
2 1398 1001  44  503 211 22
3  539   44 382  301   7  1
4 1931  503 301 3043 206  8
5  514  211   7  206 576 32
6   69   22   1    8  32 26
> matrix2net(Tot,Net="Total6.net")
```
We draw it in Pajek (the weights are transformed by sqrt) and export it in SVG. We improve the picture (positions of loops) using Inkscape.


[[https://github.com/bavla/TQ/blob/master/BM/Terr50tot6IS.png]]


```
> library('plot.matrix')
> opar <- par()
> par(mar=c(5.1, 4.5, 4.1, 4.5))
> plot(T,axis.col=list(side=1,las=2),axis.row=list(side=2,las=1),cex.axis=0.6,border=NA,
+  col=hc,na.col="cyan",main="Terror 50",xlab="",ylab="")
> Tlog <- log2(T)
> plot(Tlog,axis.col=list(side=1,las=2),axis.row=list(side=2,las=1),cex.axis=0.6,border=NA,
+  col=hc,na.col="cyan",main="Terror 50 / log2",xlab="",ylab="")
> TM <- t(apply(T,1,function(x) x/max(x,na.rm = TRUE)))
> plot(TM,axis.col=list(side=1,las=2),axis.row=list(side=2,las=1),cex.axis=0.6,border=NA,
+  col=hc,na.col="cyan",main="Terror 50 / max",xlab="",ylab="")
> 
```


[[https://github.com/bavla/TQ/blob/master/BM/Terr50act6.png]]
[[https://github.com/bavla/TQ/blob/master/BM/Terr50act6log.png]]
[[https://github.com/bavla/TQ/blob/master/BM/Terr50act6max.png]]


To compare the details we can use the overlapping histograms
https://github.com/bavla/Nets/wiki/hist
https://github.com/bavla/SocNet/wiki/CombHist#overlapping-histograms

```
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
> TQ1 <- list("1:1",Act[[1]][[1]]); TQ2 <- list("4:4",Act[[4]][[4]])
> siHist(TQ1,1,66,xlab=10)
> coHist(TQ1,TQ2,1,66,xlab=10)
```
[[https://github.com/bavla/TQ/blob/master/BM/Terr50sihist11.png]]
[[https://github.com/bavla/TQ/blob/master/BM/Terr50cohist11-44.png]]

```
> TQnormal <- function(tq,units=100){
+   tot <- sum(tq[,3],na.rm=TRUE)
+   if(tot == 0) return(tq)
+   tq[,3] = tq[,3]*(units/tot)
+   return(tq)
+ }
> TQ1n <- list("1:1",TQnormal(Act[[1]][[1]],1000))
> siHist(TQ1n,1,66,xlab=10)
> TQ2n <- list("4:4",TQnormal(Act[[4]][[4]],1000))
> coHist(TQ1n,TQ2n,1,66,xlab=10)
> TQ3n <- list("3:4",TQnormal(Act[[3]][[4]],1000))
> TQ4n <- list("4:5",TQnormal(Act[[4]][[5]],1000))
> coHist(TQ3n,TQ4n,1,66,xlab=10)
```

[[https://github.com/bavla/TQ/blob/master/BM/Terr50sihist11n.png]]
[[https://github.com/bavla/TQ/blob/master/BM/Terr50cohist11-44n.png]]
[[https://github.com/bavla/TQ/blob/master/BM/Terr50cohist34-45n.png]]

```
> TQ1n <- list("1:1",TQnormal(Act[[1]][[1]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("1:2",TQnormal(Act[[1]][[2]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("1:3",TQnormal(Act[[1]][[3]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("1:4",TQnormal(Act[[1]][[4]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("1:5",TQnormal(Act[[1]][[5]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("1:6",TQnormal(Act[[1]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("2:2",TQnormal(Act[[2]][[2]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("2:3",TQnormal(Act[[2]][[3]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("2:4",TQnormal(Act[[2]][[4]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("2:5",TQnormal(Act[[2]][[5]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("2:6",TQnormal(Act[[2]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("3:3",TQnormal(Act[[3]][[3]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("3:4",TQnormal(Act[[3]][[4]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("3:5",TQnormal(Act[[3]][[5]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("3:6",TQnormal(Act[[3]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("4:4",TQnormal(Act[[4]][[4]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("4:5",TQnormal(Act[[4]][[5]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("4:6",TQnormal(Act[[4]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("5:5",TQnormal(Act[[5]][[5]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("5:6",TQnormal(Act[[5]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
> TQ1n <- list("6:6",TQnormal(Act[[6]][[6]],1000)); siHist(TQ1n,1,66,xlab=63)
```
