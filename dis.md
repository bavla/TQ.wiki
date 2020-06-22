# Dissimilarities between TQs

Let a and b TQs, bin(a) a binarized version of the TQ a, and ∑a the total of the TQ a.

  * disAbs(a,b) = ∑|a-b|
  * disJaccard(a,b) = 1 - ∑(bin(a)∩bin(b)) / ∑(bin(a)∪bin(b))
  * disMax(a,b) = ∑(|a-b| / max(a,b))
  * disSum(a,b) = ∑(|a-b| / (a+b))

[[https://github.com/bavla/SocNet/raw/master/pics/siDunbar.png]]