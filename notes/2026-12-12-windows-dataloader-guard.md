> **In short:** On Windows the DataLoader uses 4 worker processes, and spawn re-imports the main module — so the training code must sit under `if __name__ == '__main__':`.

- **日期:** 2026-12-12
- **章节:** 3.6 运行
- **来源:** 跑代码报错

## 现象

```
RuntimeError: An attempt has been made to start a new process
before the current process has finished its bootstrapping phase.
```

报错位置是 `train_epoch_ch3` 里的 `y_hat = net(X)`，也就是第一次取 batch。

## 原因

`d2l.load_data_fashion_mnist` 建 DataLoader 时用了：

```python
num_workers=get_dataloader_workers()   # 返回 4
```

Windows 起子进程用 spawn。
子进程会重新 import 主模块。
主模块顶层的训练代码又跑一遍，于是报错。

Linux 默认 fork，不 import 主模块，所以书上的代码直接能跑。

## 修法 A：加 main 保护

```python
def main():
    # 原来的全部代码，缩进进来
    ...

if __name__ == '__main__':
    main()
```

## 修法 B：单进程读数据

在 `load_data_fashion_mnist` 之前加一行：

```python
d2l.get_dataloader_workers = lambda: 0
```

少 4 个进程，读数据慢一点，但不会有 spawn 问题。

调试阶段先用 B，正式跑再换 A。
