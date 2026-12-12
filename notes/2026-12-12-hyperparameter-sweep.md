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

### 他自己跑的 batch 128，10 轮，lr 0.1

```
epoch 2,  loss 0.521, train 0.825, test 0.812
epoch 3,  loss 0.486, train 0.836, test 0.827
epoch 4,  loss 0.468, train 0.840, test 0.830
epoch 5,  loss 0.456, train 0.844, test 0.831
epoch 6,  loss 0.447, train 0.848, test 0.832
epoch 7,  loss 0.441, train 0.849, test 0.830
epoch 8,  loss 0.435, train 0.851, test 0.838
epoch 9,  loss 0.431, train 0.853, test 0.838
epoch 10, loss 0.427, train 0.853, test 0.834
```

对比 batch 256 跑 10 轮：loss 0.447，train 0.848，test 0.809。
128 略好。
原因还是步数：469 步对 234 步，一轮干了双倍的活。

曲线已经平了，0.43 上下就是这批数据的噪声底。

### 他自己的 batch 512，10 轮，lr 0.1

```
epoch 2,  loss 0.641, train 0.794, test 0.795
epoch 3,  loss 0.581, train 0.812, test 0.796
epoch 4,  loss 0.550, train 0.821, test 0.812
epoch 5,  loss 0.529, train 0.826, test 0.814
epoch 6,  loss 0.514, train 0.830, test 0.815
epoch 7,  loss 0.502, train 0.832, test 0.822
epoch 8,  loss 0.493, train 0.835, test 0.821
epoch 9,  loss 0.485, train 0.839, test 0.824
epoch 10, loss 0.479, train 0.839, test 0.823
```

三组十轮放在一起：

```
batch  每轮步数   loss    train   test
128    469        0.427   0.853   0.834
256    234        0.447   0.848   0.809
512    117        0.479   0.839   0.823
```

步数越少，同样轮数下越差。
512 总共 1170 步，128 有 4690 步。

### 他自己的 batch 32，10 轮，lr 0.1

```
epoch 1,  loss 0.592, train 0.799, test 0.825
epoch 2,  loss 0.486, train 0.834, test 0.800
epoch 3,  loss 0.465, train 0.841, test 0.839
epoch 4,  loss 0.452, train 0.844, test 0.832
epoch 5,  loss 0.446, train 0.848, test 0.840
epoch 6,  loss 0.439, train 0.849, test 0.835
epoch 7,  loss 0.433, train 0.851, test 0.841
epoch 8,  loss 0.431, train 0.850, test 0.844
epoch 9,  loss 0.428, train 0.852, test 0.841
epoch 10, loss 0.422, train 0.855, test 0.838
```

四组：

```
batch  每轮步数  总步数    loss    train   test
32     1875      18750    0.422   0.855   0.838
128    469       4690     0.427   0.853   0.834
256    234       2340     0.447   0.848   0.809
512    117       1170     0.479   0.839   0.823
```

32 和 128 只差 0.005，收益递减。

反过来按步数看：512 走 1170 步就到 0.479。
32 走到 1170 步时才 0.59 左右。
同一步数下，大 batch 的一步信息更多。

两种说法都对：

- 固定轮数：小 batch 赢，步子多
- 固定步数：大 batch 赢，梯度噪声小

真正的账是墙钟时间。

### 他自己的 batch 1024，10 轮，lr 0.1

```
epoch 2,  loss 0.736, train 0.768, test 0.742
epoch 3,  loss 0.660, train 0.791, test 0.785
epoch 4,  loss 0.617, train 0.802, test 0.793
epoch 5,  loss 0.589, train 0.811, test 0.801
epoch 6,  loss 0.569, train 0.816, test 0.805
epoch 7,  loss 0.554, train 0.820, test 0.810
epoch 8,  loss 0.542, train 0.824, test 0.809
epoch 9,  loss 0.531, train 0.827, test 0.815
epoch 10, loss 0.523, train 0.828, test 0.818
```

五组齐了：

```
batch  每轮步数  总步数   loss    train   test
32     1875      18750    0.422   0.855   0.838
128    469       4690     0.427   0.853   0.834
256    234       2340     0.447   0.848   0.809
512    117       1170     0.479   0.839   0.823
1024   58        585      0.523   0.828   0.818
```

585 步只有 128 的八分之一，loss 差 0.1。
步数这条线还是直的。

1024 的 test acc 0.818 不算低，说明训练后期 acc 对步数不敏感，loss 才敏感。

## 脚本

`code/Cha3/hparams.py`，在 Windows + RTX 5060 Ti 上跑，约 147 秒。
图：`media/d2l-hparams-2026-12-12.png`（workspace 里）。
