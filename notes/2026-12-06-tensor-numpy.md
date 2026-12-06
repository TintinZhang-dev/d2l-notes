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
