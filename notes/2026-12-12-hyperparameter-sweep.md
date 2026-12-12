> **In short:** A 3-epoch sweep on Fashion-MNIST: lr 0.1 wins, 0.001 barely moves, 0.5 overshoots; smaller batches converge faster per epoch only because they take more steps.

- **日期:** 2026-12-12
- **章节:** 3.6 超参数
- **来源:** 书上练习，实跑

## 问题：学习率在哪

代码里没有 `lr = ...` 这一行。
它藏在优化器的构造参数里：

```python
trainer = torch.optim.SGD(net.parameters(), lr=0.1)
```

要做对比，就把 lr 和 batch_size 提成函数的参数：

```python
def run(lr, batch_size):
    ...
    trainer = torch.optim.SGD(net.parameters(), lr=lr)
    ...
```

## 学习率（batch 256，3 轮）

| lr | epoch 1 | epoch 2 | epoch 3 |
| --- | --- | --- | --- |
| 0.001 | 2.081 | 1.755 | 1.546 |
| 0.01 | 1.370 | 0.918 | 0.804 |
| 0.1 | 0.788 | 0.570 | 0.525 |
| 0.5 | 1.573 | 1.020 | 0.875 |

- 0.001 太小，三轮几乎没动。
- 0.1 最快，曲线最顺。
- 0.5 第一轮冲高到 1.57，之后才下来。步子太大，跳过了谷底附近。

## 批量大小（lr 0.1，3 轮）

| batch | epoch 1 | epoch 2 | epoch 3 |
| --- | --- | --- | --- |
| 32 | 0.590 | 0.486 | 0.465 |
| 128 | 0.688 | 0.521 | 0.485 |
| 512 | 0.918 | 0.643 | 0.581 |

小 batch 每轮降得更多。
但这不是「小 batch 更好」。
60k 数据，batch 32 一轮 1875 步，batch 512 只有 117 步。
按 epoch 比不公平，按步数比才公平。

## 脚本

`code/Cha3/hparams.py`，在 Windows + RTX 5060 Ti 上跑，约 147 秒。
图：`media/d2l-hparams-2026-12-12.png`（workspace 里）。
