# 张量转 NumPy：`x.numpy()`

> **In short:** `x.numpy()` turns a tensor into a NumPy array with the same shape, sharing the same memory.

- **日期:** 2026-12-06
- **章节:** PyTorch ↔ NumPy
- **来源:** 看书

## 我的问题

向量 `x` 调用 `x.numpy()` 会得到什么？

## 想通了

它把 PyTorch 张量转成 NumPy 数组。

形状不变。`(3,)` 进去，`(3,)` 出来。

不是标量，也不是 Python 列表。

两者共用同一块内存。改数组，张量跟着变。

想断开就用 `.copy()`。

如果 `x.requires_grad=True`，要先 `.detach()`，否则报错。

## 代码验证

```python
import torch
x = torch.tensor([1., 2., 3.])
a = x.numpy()
print(a)        # [1. 2. 3.]
print(a.shape)  # (3,)
a[0] = 99.
print(x)        # tensor([99.,  2.,  3.])
```

## 追问：为什么 `d2l.plt.plot(x.numpy())` 要转？

`d2l.plt` 就是 `matplotlib.pyplot`。

它画图吃的是 NumPy 数组，不认 PyTorch 张量。

所以先 `.numpy()` 翻译过去。

只给一组数时，plot 把它们当 y 值，x 轴自动用 0、1、2……

二维数组时，每一列画一条线。

新版 matplotlib 有时能直接吃张量，但书上这样写更稳。

