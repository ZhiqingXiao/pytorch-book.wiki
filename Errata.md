# 《神经网络与PyTorch实战》勘误

### 行数计算方法

本勘误文档中，行数计算“第![i]行”（![i]=0,1,2,...）是从0开始计数的。标题、公式、内联代码记入行数，图、表、代码清单及它们的题注不计入行数。

[i]: https://latex.codecogs.com/gif.latex?i

## 第49页第6行

在某次迭代时![P49L6+0]，这时![P49L6-1]

[P49L6-1]: https://latex.codecogs.com/gif.latex?\nabla{f}\left(x_{t-1}\right)=-2

### 改为

在某次迭代时![P49L6+0]，这时![P49L6+1]

[P49L6+0]: https://latex.codecogs.com/gif.latex?{x_{t-1}}=1
[P49L6+1]: https://latex.codecogs.com/gif.latex?\nabla{f}\left(x_{t-1}\right)=2

## 第49页第7行

在![P49L7+0]次迭代时，![P49L7-1]

[P49L7-1]: https://latex.codecogs.com/gif.latex?\nabla{f}\left(x_t\right)=2

### 改为

在![P49L7+0]次迭代时，![P49L7+1]

[P49L7+0]: https://latex.codecogs.com/gif.latex?t&plus;1
[P49L7+1]: https://latex.codecogs.com/gif.latex?\nabla{f}\left(x_t\right)=-2

## 第61页第1行

![P61L1-0]

[P61L1-0]: https://latex.codecogs.com/gif.latex?X\left[:\right]i,=

### 改为

![P61L1+0]

[P61L1+0]: https://latex.codecogs.com/gif.latex?X\left[:,i\right]=

## 第62页第13行

![P64L13-0]

[P64L13-0]: https://latex.codecogs.com/gif.latex?=Y\cdot&space;Y-\left({X\cdot&space;W}\right)\cdot&space;Y-Y\cdot\left({X\cdot&space;W}\right)&plus;(X\cdot&space;W\cdot\left({X\cdot&space;W}\right)

### 改为

![P64L13+0]

[P64L13+0]: https://latex.codecogs.com/gif.latex?=Y\cdot&space;Y-\left({X\cdot&space;W}\right)\cdot&space;Y-Y\cdot\left({X\cdot&space;W}\right)&plus;\left({X\cdot&space;W}\right)\cdot\left({X\cdot&space;W}\right)

## 第62页第23行

![P64L23-0]

[P64L23-0]: https://latex.codecogs.com/gif.latex?=\frac{1}{n}\left({-2{X^{\textrm{T}}}\cdot{Y}&plus;{X^{\textrm{T}}}\cdot\left({X\cdot&space;W}\right)}\right)

### 改为

![P64L23+0]

[P64L23+0]: https://latex.codecogs.com/gif.latex?=\frac{1}{n}\left({-2{X^{\textrm{T}}}\cdot{Y}&plus;2{X^{\textrm{T}}}\cdot\left({X\cdot&space;W}\right)}\right)

## 第83页第6行

![P83L6-0]

[P83L6-0]: https://latex.codecogs.com/gif.latex?p\left[0]&plus;p\left[1]&plus;\cdots&plus;p\left[c-1]=0

### 改为

![P83L6+0]

[P83L6+0]: https://latex.codecogs.com/gif.latex?p\left[0]&plus;p\left[1]&plus;\cdots&plus;p\left[c-1]=1

## 第89页代码清单6-8

由于软件版本更新，这个代码已经无法运行。更新后的代码见GitHub。

## 第89页6.5.2节正文第3行

自2012年5月18以来的

### 改为

自2012年5月18日以来的

## 第115页第22行

+1=3

### 改为

+1=5

## 第115页第26行

1=5

### 改为

1=7

## 第134页第11行

因为这个神经网络种

### 改为

因为这个神经网络中

## 第144页第7行

其中，![P144L7+2]的大小为![P144L7-0]，![P144L7+2]的大小为![P144L7+1]，

### 改为

其中，![P144L7+0]的大小为![P144L7+1]，![P144L7+2]的大小为![P144L7+3]，

[P144L7-0]: https://latex.codecogs.com/gif.latex?\left(s_x,4s_h\right)
[P144L7+0]: https://latex.codecogs.com/gif.latex?W_{hh}
[P144L7+1]: https://latex.codecogs.com/gif.latex?\left(s_h,3s_h\right)
[P144L7+2]: https://latex.codecogs.com/gif.latex?W_{ih}
[P144L7+3]: https://latex.codecogs.com/gif.latex?\left(s_x,3s_h\right)

## 第150页代码清单9-6

```
    test_preds = preds[-test_seq_len]
    test_labels = labels[-test_seq_len]
```

### 改为

```
    test_preds = preds[train_seq_len:]
    test_labels = labels[train_seq_len:]
```
