# xcpc_template

XCPC 赛前模板与笔记（C++），面向竞赛，随用随补。一个专题一个文件，每节按「简介 → 代码 → 用法 → 坑」组织，专题末尾有一分钟速记。

## 目录

| 文件 | 内容 |
|---|---|
| [basic.md](basic.md) | 二分查找、二分答案、实数二分、全排列枚举、快读、快速幂、欧拉筛、多元素最值（max / min） |
| [graph.md](graph.md) | 并查集：基础 / 带权 / 可撤销 |
| [string.md](string.md) | KMP、字典树 Trie（含 01-Trie）、Manacher、后缀自动机 SAM、AC 自动机 |
| [geometry.md](geometry.md) | 点与向量、直线与线段、多边形、极角排序、静态凸包（Andrew） |
| [algebra.md](algebra.md) | 矩阵快速幂、高斯消元（解方程 / 行列式 / 实数版）、线性基 |
| [stl.md](stl.md) | STL（C++23）常用容器与算法、pb_ds、赛前一分钟坑点清单 |
| [tricks.md](tricks.md) | 对拍、C++ 随机数、模拟退火、随机哈希（集合哈希） |

其他专题用到再补。

## 怎么用

- 代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`，按需复制代码块。
- 每节的「坑」记录容易写错的地方和实测结论，抄代码前先过一遍。
- 赛前只看各文件的「一分钟速记」和 `stl.md` 的「赛前一分钟坑点清单」。
- 随机算法（模拟退火、随机哈希）：对拍时用固定种子，交题时换成混合种子（见 `tricks.md` 随机哈希一节）。

## 验证情况

字符串、几何、线性代数、模拟退火、随机哈希的代码块都是从 md 里抽出来编译运行的（C++17 / 20 / 23，`-Wall -Wextra` 无警告），并和暴力解对拍通过。

## 来源与许可

基本自行整理，字符串及几何部分写法有参考 [jiangly 的模板](https://github.com/hh2048/XCPC)。

[MIT License](LICENSE)