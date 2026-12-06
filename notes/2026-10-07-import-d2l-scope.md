# import d2l 之后,math / torch 还需要导入吗?

> **In short:** `import d2l` and `from d2l import torch as d2l` are different statements, and imports live in one file's namespace only.

- **日期:** 2026-10-07
- **章节:** 前置 / 环境准备
- **来源:** 接着上一条问题

## 我的问题

> 那也就是说,我 import d2l 之后,math、os、torch 都不需要导入了?但我看书中还是多次导入 math、torch。

## 卡在哪

两个误解:一是把 `import d2l` 和书里的写法当成同一件事;二是以为 import 是「全局生效」的开关。

## 想通了

### 一、书里从来不是 `import d2l`

书里写的是:

```python
from d2l import torch as d2l
```

两个**完全不同**的语句:

| 写法 | 拿到什么 |
| --- | --- |
| `import d2l` | 一个空壳包。`d2l/__init__.py` 里除了注释,只有一行 `__version__ = "2.0.0"` |
| `from d2l import torch as d2l` | 子模块 `d2l/torch.py`,并把它绑到名字 `d2l` |

### 二、那个子模块自己导了一堆东西

实测 `d2l/torch.py` 开头:

```python
import math
import os
import torch
import numpy as np
from matplotlib import pyplot as plt
```

模块级的 import 把名字绑在**那个模块自己的命名空间**里。所以技术上:

```python
d2l.math.pi        # 能用
d2l.os.path        # 能用
d2l.torch.tensor   # 能用(注意是 d2l.torch,不是 torch)
d2l.np.array       # 能用
d2l.plt.plot       # 能用 ← 书里最常见的就是这个
```

### 三、但它管不到你自己的文件

```python
from d2l import torch as d2l

print(math.pi)              # ❌ NameError
print(torch.tensor([1, 2])) # ❌ NameError
print(d2l.math.pi)          # ✅ 必须带前缀
```

**import 的作用域是「文件」,不是全局开关。** d2l 里 import 了 torch,不等于你的文件里也有 `torch` 这个名字。

### 四、这是副作用,不是设计意图

d2l 只承诺给你 `d2l.Timer`、`d2l.plot`、`d2l.synthetic_data` 这类书的辅助函数。`d2l.math` 能用纯属巧合,**别依赖**。

### 那书里为什么还反复导入?

1. **每章 notebook 独立可跑** — 单独打开某一章就能运行,不依赖前面章节的状态,所以每章都带完整导入
2. **可读性** — `d2l.math.pi` 比 `math.pi` 啰嗦,作者宁可多写一行 import
3. `d2l.torch.xxx` 也少见,书里一般直接 `import torch` 然后写 `torch.tensor`

## 代码验证

```python
from d2l import torch as d2l

print(type(d2l))    # <class 'module'> → 就是 d2l/torch.py
print(d2l.__name__) # d2l.torch
print(d2l.math.pi)  # 3.141592653589793
print(d2l.torch is __import__("torch"))  # True
```

## 还没解决的

无。

## 追问：d2l 里的 torch 和 import torch 是同一个吗？

模块不是同一个。里面装的是同一个。

- `torch.__file__` → `.../site-packages/torch/__init__.py`
- `d2l.__file__` → `.../site-packages/d2l/torch.py`

两个文件，两个模块。

但 `d2l/torch.py` 开头写了 `import torch`。

所以：

```python
from d2l import torch as d2l
d2l.torch is torch   # True
```

打个比方：`d2l/torch.py` 是一个也叫「torch」的箱子。

箱子里放着真正的 PyTorch，外加作者写的辅助函数。

`from d2l import torch as d2l` 拿的是这个箱子。

`import torch` 拿的是箱子里的 PyTorch 本体。

## 追问：这行到底有什么用？

它把 d2l 包里的助手函数绑到短名字 `d2l`。

之后书里所有 `d2l.xxx` 都从这里来。

常用的：

- `d2l.plt`：matplotlib 的 pyplot
- `d2l.synthetic_data`、`d2l.load_array`：造数据、装数据
- `d2l.Timer`、`d2l.Accumulator`：计时、累加
- `d2l.train_ch3`：训练循环
- `d2l.load_data_fashion_mnist`：下载数据集
- `d2l.try_gpu`：挑 GPU

它不替代 `import torch`。torch 还是要单独导入。

`as d2l` 是为了让书里能写 `d2l.xxx`。不写就是 `torch.xxx`，和 PyTorch 撞名。

