# Dissimilarities between TQs

## Definitions

Let a and b TQs, bin(a) a binarized version of the TQ a, and ∑a the total of the TQ a.

  * disAbs(a,b) = ∑|a-b|
  * disMax(a,b) = ∑(|a-b| / max(a,b))
  * disSum(a,b) = ∑(|a-b| / (a+b))
  * disJaccard(a,b) = 1 - ∑(bin(a)∩bin(b)) / ∑(bin(a)∪bin(b))

## Examples

```
a = [ (1,3,1), (5,8,2), (11,12,3) ]
```

[[https://github.com/bavla/TQ/blob/master/pics/a.png]] 
```
b = [ (2,3,3), (4,7,2), (10,14,1) ]
```
[[https://github.com/bavla/TQ/blob/master/pics/b.png]]

### disAbs

To compute the dissimilarity disAbs(a,b) we first determine the TQ d = |a-b|
```
d = [(1, 2, 1), (2, 3, 2), (4, 5, 2), (7, 8, 2), (10, 11, 1), (11, 12, 2), (12, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/a-b.png]]

and then disAbs(a,b) = ∑d = 12 .

### disMax

To compute the dissimilarity disMax(a,b) we first determine the TQ m = max(a,b)
```
m = [(1, 2, 1), (2, 3, 3), (4, 8, 2), (10, 11, 1), (11, 12, 3), (12, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/amb.png]] 

afterward the TQ p = d/m
```
p = [(1, 2, 1), (2, 3, 0.6667), (4, 5, 1), (7, 8, 1), (10, 11, 1),
     (11, 12, 0.6667), (12, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/max.png]]

and finally disMax(a,b) = ∑p = 7.3333 .

### disSum

To compute the dissimilarity disMax(a,b) we first determine the TQ s = a+b
```
s = [(1, 2, 1), (2, 3, 4), (4, 5, 2), (5, 7, 4), (7, 8, 2), (10, 11, 1),
     (11, 12, 4), (12, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/a+b.png]]

afterward the TQ q = d/s
```
q = [(1, 2, 1), (2, 3, 0.5), (4, 5, 1), (7, 8, 1), (10, 11, 1), 
     (11, 12, 0.5), (12, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/sum.png]]
and finally disSum(a,b) = ∑q = 7 .

### disJaccard

To compute the dissimilarity disJaccard(a,b) we first determine the binarized versions of TQs a and b: A = bin(a) and B = bin(b).
```
A = [(1, 3, 1), (5, 8, 1), (11, 12, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/bina.png]] 
```
B = [(2, 3, 1), (4, 7, 1), (10, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/binb.png]]
and their intersection i = A∩B and union u = A∪B : 
```
i = [(2, 3, 1), (5, 7, 1), (11, 12, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/aib.png]] 
```
u = [(1, 3, 1), (4, 8, 1), (10, 14, 1)]
```
[[https://github.com/bavla/TQ/blob/master/pics/aub.png]]

and finally  disJaccard(a,b) = 1 - ∑i / ∑u = 1 - 4/10 = 0.6 .