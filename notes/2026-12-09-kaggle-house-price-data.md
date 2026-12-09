# Kaggle 房价数据放哪：`data/` 加 Path

> **In short:** Unzip the CSVs into a `data/` folder beside the script, define `data = Path(__file__).parent / "data"`, and read with `data / "train.csv"`.

- **日期:** 2026-12-09
- **章节:** 4.10 实战Kaggle比赛：预测房价
- **来源:** 跑代码

## 我的问题

从 Kaggle 下的 zip 解压后放哪？

和 py 文件一个目录行不行？

## 第一反应

直接解压在 py 旁边，读的时候写 `data / 'train.csv'`。

## 卡在哪

`data` 根本没定义。

跑第一行就 `NameError`。

`/` 是 pathlib 的路径拼接，不是字符串相加。

## 想通了

建一个 `data/` 子目录，把四个 csv 解压进去。

脚本里用 `Path(__file__).parent / "data"`。

路径跟着文件走，和当前目录无关。

Jupyter 没有 `__file__`。

改用 `Path.cwd() / "data"` 或写绝对路径。

## 代码验证

```python
from pathlib import Path
import pandas as pd

data = Path(__file__).parent / "data"

train_data = pd.read_csv(data / "train.csv")
test_data = pd.read_csv(data / "test.csv")

print(train_data.shape)  # (1460, 81)
print(test_data.shape)   # (1459, 80)
```

解压：

```powershell
Expand-Archive .\house-prices-advanced-regression-techniques.zip -DestinationPath .\data
```

## 还没解决的

`data/` 要进 `.gitignore`。

别把 csv 提交进仓库。
