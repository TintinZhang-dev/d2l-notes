# Progress

Self-studying *Dive into Deep Learning* (d2l.ai), PyTorch edition.

## Note index

| Date | Section | Note |
| --- | --- | --- |
| 2026-10-07 | Prerequisites / Environment | [What a PyTorch environment actually is](notes/2026-10-07-pytorch-environment.md) |
| 2026-10-07 | Prerequisites / Environment | [Why the book never writes `import PyTorch`](notes/2026-10-07-import-torch.md) |
| 2026-10-07 | Prerequisites / Environment | [What `import d2l` gives you, and what it does not](notes/2026-10-07-import-d2l-scope.md) |
| 2026-10-07 | Prerequisites / Environment | [What `from ... import ...` does](notes/2026-10-07-from-import.md) |
| 2026-10-07 | Prerequisites / Environment | [How to set the environment up](notes/2026-10-07-environment-setup.md) |
| 2026-10-07 | Prerequisites / Math | [`torch.exp`: how many times do you multiply?](notes/2026-10-07-torch-exp.md) |
| 2026-10-07 | Prerequisites / Math | [Why `exp(1.0)` prints as `2.7183e+00`](notes/2026-10-07-scientific-notation.md) |
| 2026-10-07 | 2.5.3 Detaching computation | [What `z.sum().backward()` means](notes/2026-10-07-sum-backward.md) |
| 2026-10-07 | 2.5 Automatic differentiation | [What `backward()` actually does](notes/2026-10-07-backward.md) |
| 2026-10-07 | Python syntax | [`for ... in ...`: what can go after `in`](notes/2026-10-07-python-for-loop.md) |
| 2026-10-07 | 3.1.3 Normal distribution and squared loss | [Likelihood, and why the loss is squared](notes/2026-10-07-likelihood.md) |
| 2026-10-07 | 3.2.1 Generating the dataset | [What `#@save` means](notes/2026-10-07-save-directive.md) |
| 2026-10-07 | 3.2 Implementation from scratch | [What `net` and `loss` are](notes/2026-10-07-net-loss.md) |
| 2026-10-07 | 3.2 Implementation from scratch | [`torch.matmul`, `with`, and `sgd`](notes/2026-10-07-matmul-with-sgd.md) |
| 2026-10-17 | 2.2 Data preprocessing | [`iloc` and `fillna`](notes/2026-10-17-iloc-fillna.md) |
| 2026-10-17 | 2.3.6 / 2.3.8 | [Row sum vs matrix-vector, and the 1-D trap](notes/2026-10-17-row-sum-vs-matvec.md) |
| 2026-10-17 | 2.3.8 Matrix-vector | [`torch.mv` and friends](notes/2026-10-17-torch-mv.md) |
| 2026-10-17 | 2.3.9 Matrix-matrix | [Shape rule and three properties](notes/2026-10-17-matmul.md) |
| 2026-11-14 | 2.1.5 Saving memory | [`id()` and `Y[:]` are plain Python](notes/2026-11-14-id-and-slice-assign.md) |
| 2026-11-14 | 2.1.2 Indexing and slicing | [0-based, half-open, comma = axis](notes/2026-11-14-indexing-slices.md) |
| 2026-11-14 | 2.1 Exercises (discussion) | [Data vs algorithm: evidence vs compression](notes/2026-11-14-data-and-algorithm.md) |
| 2026-11-14 | 2.1 code / Jupyter | [`%matplotlib inline` is a magic, not Python](notes/2026-11-14-matplotlib-inline.md) |
| 2026-11-14 | 3.2.1–3.2.2 code | [synthetic_data, labels, scatter, shuffle, yield](notes/2026-11-14-3.2-code-walkthrough.md) |
| 2026-11-14 | Python syntax | [`yield` and generators, in detail](notes/2026-11-14-yield-generator.md) |
| 2026-11-14 | 3.2.6 Defining the optimization algorithm | [`sgd`: no_grad, /batch_size, zero_()](notes/2026-11-14-3.2.6-sgd.md) |
| 2026-11-14 | Python syntax | [`for` and `with`, from scratch](notes/2026-11-14-for-and-with.md) |
| 2026-11-14 | 3.2.4 / 3.2.7 | [`net` is just an alias for `linreg`](notes/2026-11-14-net-is-linreg.md) |
| 2026-11-14 | 3.3.2 Reading the dataset | [TensorDataset, DataLoader, next(iter(...))](notes/2026-11-14-tensordataset-dataloader.md) |
| 2026-11-14 | 3.2.9 Exercises | [Seven questions; Q1 and Q7 worked](notes/2026-11-14-3.2-exercises.md) |
| 2026-11-14 | 3.3.7 Exercises | [Sum vs mean loss, accessing gradients](notes/2026-11-14-3.3-exercises.md) |
| 2026-11-14 | 3.4.7 Exercises | [Saved for later: three math-heavy questions](notes/2026-11-14-3.4-exercises.md) |
| 2026-11-14 | 3.5.1 Reading the dataset | [root, download, imshow, set_title, set_visible](notes/2026-11-14-3.5.1-dataset-and-show-images.md) |
| 2026-11-14 | Tooling (not in the book) | [The minimum you actually need](notes/2026-11-14-tooling-minimum.md) |
| 2026-11-14 | Tooling (not in the book) | [matplotlib: Figure, Axes, plt vs ax](notes/2026-11-14-matplotlib-mental-model.md) |
| 2026-11-14 | 3.6 Training loop | [What `Animator` is, and what to skip](notes/2026-11-14-animator.md) |
| 2026-11-14 | 4.5 Weight decay | [`lambda` is an anonymous function](notes/2026-11-14-lambda.md) |
| 2026-11-14 | 4.4 / 4.5 | [`MSELoss(reduction='none')`](notes/2026-11-14-reduction-none.md) |
| 2026-11-14 | 5.1 Layers and blocks | [`super().__init__()` in nn.Module](notes/2026-11-14-super-init.md) |
| 2026-11-14 | 5.1 Layers and blocks | [`grad_fn=<AddmmBackward>` explained](notes/2026-11-14-grad-fn-addmm.md) |
| 2026-11-14 | 5.5.2 Saving and loading | [`clone.eval()` and state_dict](notes/2026-11-14-eval-and-clone.md) |
| 2026-11-14 | 6.2.1 Cross-correlation | [Output shape: H - h + 1](notes/2026-11-14-corr2d-shape.md) |
| 2026-11-14 | 6.3 Padding and stride | [`Conv2d(in, out, ...)` and weight shape](notes/2026-11-14-conv2d-channels.md) |
| 2026-11-14 | 6.4 Multiple channels | [`zip` in `corr2d_multi_in`](notes/2026-11-14-zip.md) |
| 2026-12-06 | PyTorch ↔ NumPy | [`x.numpy()`: tensor to array, shared memory](notes/2026-12-06-tensor-numpy.md) |
| 2026-12-06 | Tooling (not in the book) | [`use_svg_display()`: switch inline figures to SVG](notes/2026-12-06-use-svg-display.md) |
| 2026-12-09 | 4.10 实战Kaggle比赛：预测房价 | [Kaggle 房价数据：`data/` 加 Path](notes/2026-12-09-kaggle-house-price-data.md) |
| 2026-12-12 | 3.6 训练函数 | [`d2l.train_ch3` 不在 pip 包里](notes/2026-12-12-d2l-train-ch3.md) |
| 2026-12-12 | 3.6 运行 | [Windows 上 DataLoader 的 main 保护](notes/2026-12-12-windows-dataloader-guard.md) |
| 2026-12-12 | 5.6（提前用） | [第三章就把模型放到 GPU](notes/2026-12-12-gpu-in-ch3.md) |
| 2026-12-12 | 3.6 超参数 | [lr 和 batch 的对比（3 轮）](notes/2026-12-12-hyperparameter-sweep.md) |

## Where I stopped

**2026-10-07 — finished 3.2, linear regression from scratch.**

I wrote the whole pipeline by hand: data generation, data iterator, model, loss, mini-batch SGD, training loop. The loop itself now runs:

```python
l = loss(net(X, w, b), y)
l.sum().backward()
sgd([w, b], lr, batch_size)
```

## Next

**Do the 3.2 exercises.**

- First choice: next weekend (10/10–10/11)
- Might only have one day, so it may not fit -> fallback: 10/17–10/18

## Todo

- [x] 3.2 exercises（第 1–5 题已过；第 6 题是 lr 对比实验，等电脑到了再跑）
- [ ] 3.3 exercise 2（Huber 损失替换 + 框架损失/初始化调研）
- [ ] 3.4 练习三题（指数族/编码/真实 softmax）——现在看不懂，等补完概率与信息论再回
- [ ] 3.3 Concise implementation (swap `net` / `loss` for framework objects; the training loop barely changes)
- [ ] Run the setup script on the new machine (after the November build)

## Conventions

- One file per question, `YYYY-MM-DD-topic.md`
- English summary at the top, Chinese detail below
- Keep the wrong turns; do not rewrite history
