# d2l.use_svg_display() 是干嘛的

> **In short:** It switches Jupyter's inline figure format to SVG; outside Jupyter it does nothing.

- **日期:** 2026-12-06
- **章节:** Tooling (not in the book)
- **来源:** 看书

## 我的问题

`d2l.use_svg_display()` 有什么用？

## 想通了

它只改 Jupyter 显示图片的格式：从 PNG 换成 SVG。

SVG 是矢量图。放大不糊。PNG 是位图，放大会糊。

图本身不变。数据、坐标、线条都一样。

普通 `.py` 脚本里没用，因为不在 notebook 里显示。

它内部就一行：`display.set_matplotlib_formats('svg')`。

新版环境里这行可能报错。替代写法：

```python
from matplotlib_inline import backend_inline
backend_inline.set_matplotlib_formats('svg')
```
