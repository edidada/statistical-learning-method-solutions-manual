# 新手学习指南：一步步掌握《机器学习方法》习题解答仓库

> 适用对象：正在学习李航《机器学习方法》（或《统计学习方法》）、会基本 Python、希望把“看书”变成“会推导 + 会实现 + 会讲清楚”的初学者。
> 本指南按知识点拆分为 K01–K33，**一个知识点对应一个 git commit**。把本文件写进学习分支后，`git log --oneline` 就是你的学习路线图。

## 这份仓库能给你什么

本仓库是《机器学习方法》课后习题解答，一份资料同时以三种形态存在：

| 形态 | 位置 | 用途 |
| :--- | :--- | :--- |
| 在线/离线文档 | `docs/chapterXX/chXX.md` | 阅读完整解答、公式推导和配图，可配合 VitePress 本地预览 |
| 算法代码 | `codes/chXX/*.py` | 运行可执行的 Python / PyTorch 示例，对照公式看实现 |
| Jupyter Notebook | `notebook/partXX/**/*.ipynb` | 带输出结果的原始笔记，可边读边改、边跑边验 |

推荐在线地址：<https://datawhalechina.github.io/statistical-learning-method-solutions-manual>（以仓库实际构建为准）。

## 正确的使用方法（重要）

不要从第 1 章一路“读”到第 28 章——那只会产生“看懂了”的错觉。每个知识点都按同一个闭环走：

1. **先自己做**：读教材对应小节，合上书独立做习题，写下卡住的地方。
2. **再对答案**：打开 `docs/chapterXX/chXX.md` 对照解答，重点看“解答思路”和推导跳步，而非只抄结论。
3. **跑代码并改代码**：运行 `codes/chXX/` 或 `notebook/` 中对应实现，改一个参数/数据，观察输出变化，确认自己真的理解算法。
4. **脱稿验收**：合上仓库，用一张纸/白板复述核心公式、算法步骤、复杂度或适用条件；写不出来就回到第 2 步。
5. **留痕提交**：把本知识点的笔记、手推或小实验整理成一个 commit（规范见 K04）。

> 仓库目前是 README 标注的 Alpha 内测版，个别章节可能存在笔误或与代码不完全一致之处。发现疑问先记录、再核对教材或提交 Issue，这本身就是很好的学习过程。

## 知识点 K01｜先建立仓库全景：三套资料各管什么

**目标**：知道遇到一个问题时该去 `docs` 查推导、去 `codes` 看实现、还是去 `notebook` 复现实验，不再在仓库里迷路。

**仓库地图**（自上而下看一遍）：

- `docs/`：每章一个 Markdown，如 `docs/chapter07/ch07.md`，按 `## 习题7.1`、`## 习题7.2` 组织；公式用 LaTeX，配图放在 `docs/images/` 与各章目录。
- `codes/`：按章分目录的可执行脚本，命名以 `my_` 开头的通常是“自编程实现”，不带前缀的通常是 `sklearn`/`numpy`/`torch` 的调用对比。
- `notebook/`：分四部分。`part01/notes/ch01–ch11.ipynb`（监督学习）、`part02/ch14–ch21.ipynb`（无监督学习，注意这里没有 `notes` 子目录）、`part03/notes/ch23–ch28.ipynb`（深度学习）、`part04/notes/ch34–ch40.ipynb`（强化学习，仅笔记）。
- `docs/.vitepress/config.mts`：VitePress 导航与侧边栏配置；`docs/index.md`：站点首页与自学路径。
- `pyproject.toml` / `uv.lock`：Python 依赖（`uv` 管理）；`package.json` / `package-lock.json`：文档站点依赖（Node/npm）。
- `.github/workflows/deploy.yml`：推送到 `main` 时构建 VitePress 并部署到 GitHub Pages。

**先记住 3 个事实，少踩坑**：

1. 章节编号不连续：`docs/` 收录了 26 章，没有第 12、13、22 章的目录，不要以为是 clone 漏了。
2. 不是每章都有 `codes/chXX`：第 1、4、25 章没有独立代码目录，可先看对应 `notebook`；`codes/ch24` 只有 TextCNN 一份代码。
3. `README.md` 的“项目结构”是人工维护的，可能与磁盘实际文件名有出入（例如第 5 章的 `decision_tree_demo.py`）。**以 `codes/chXX/` 实际文件和文件头 `@desc` 注释为准**。

**验收**：合上仓库，画一张目录树，标出三套资料的位置和用途，并说出至少一处 README 与磁盘目录不一致的地方。