# Dissimilarities between TQs

Let a and b TQs, bin(a) a binarized version of the TQ a, and ∑a the total of the TQ a.

  * disAbs(a,b) = ∑|a-b|
  * disJaccard(a,b) = 1 - ∑(bin(a)∩bin(b)) / ∑(bin(a)∪bin(b))
  * disMax(a,b) = ∑(|a-b| / max(a,b))
  * disSum(a,b) = ∑(|a-b| / (a+b))

[[https://github.com/bavla/TQ/blob/master/pics/a.png]] [[https://github.com/bavla/TQ/blob/master/pics/b.png]]

[[https://github.com/bavla/TQ/blob/master/pics/a-b.png]] [[https://github.com/bavla/TQ/blob/master/pics/a+b.png]]

[[https://github.com/bavla/TQ/blob/master/pics/bina.png]] [[https://github.com/bavla/TQ/blob/master/pics/binb.png]]

[[https://github.com/bavla/TQ/blob/master/pics/aib.png]] [[https://github.com/bavla/TQ/blob/master/pics/aub.png]]

[[https://github.com/bavla/TQ/blob/master/pics/max.png]] [[https://github.com/bavla/TQ/blob/master/pics/sum.png]]

[[https://github.com/bavla/TQ/blob/master/pics/amb.png]] 