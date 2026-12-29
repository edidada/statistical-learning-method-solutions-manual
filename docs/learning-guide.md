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

## 知识点 K02｜搭建可复现的本地学习环境

**目标**：独立完成环境安装，能运行 `codes/` 下大多数 NumPy/sklearn 脚本、打开 Notebook，并能本地预览文档站点。

**步骤**（Windows PowerShell 写法，其他系统等价）：

1. 准备基础环境：Python 3.12+、Node.js 18.20.4+（CI 实际使用 Node 24）、Git。
2. 安装 `uv` 并配置镜像（可选）：
   ```powershell
   pip install uv
   $env:UV_INDEX = "https://mirrors.aliyun.com/pypi/simple"
   ```
3. 在仓库根目录安装 Python 依赖：`uv sync --python 3.12 --all-extras`（依赖见 `pyproject.toml`：numpy、pandas、scikit-learn、matplotlib、notebook、graphviz、tqdm、simple-elmo-pytorch 等）。
4. 需要跑深度学习的章节时再装 PyTorch（版本与 CUDA 按本机情况选，README 给出 CPU/CUDA 示例）：
   ```powershell
   uv pip install torch==2.7.1 torchvision==0.22.1 torchaudio torchviz --index https://download.pytorch.org/whl/cu118
   ```
5. 决策树可视化依赖系统级 Graphviz（不是只装 Python 包就行），按操作系统安装并把 `dot` 加入 PATH。
6. 文档站点：`npm install` 后执行 `npm run docs:dev`，浏览器打开终端提示的本地地址；`npm run docs:preview` 可预览构建结果。
7. 启动 Notebook：`uv run jupyter notebook`，从仓库根目录进入 `notebook/` 打开对应 `.ipynb`。

**避坑提醒**：

- 部分 `codes/` 脚本写了 `matplotlib.use('TkAgg')`，在无界面环境或某些 Jupyter 内核中会报错；临时调试可改为 `Agg`，不要提交这类无关改动。
- 第 23 章脚本用 `fetch_openml` 下载 MNIST，第 27 章 ELMo 示例会用 `wget` 下载数据/权重，需要稳定网络。
- 不要直接往 `main` 上提交自己的环境改动；先按 K04 建学习分支。

**验收**：在干净终端里能分别执行 `python -c "import numpy, sklearn, matplotlib; print('ok')"`、`npm run docs:dev`、`jupyter notebook`，三者均正常启动。

## 知识点 K03｜跑通第一个程序：建立“代码 ↔ 公式”对照习惯

**目标**：完成第一次“运行—观察—修改—解释”，之后每章代码都按同样方法读。

**步骤**：

1. 选一个无机器学习依赖、最短的脚本热身：`codes/ch15/outer_product_expansion.py`（习题 15.2 外积展开式，只依赖 numpy）。在仓库根目录运行：
   ```powershell
   uv run python codes/ch15/outer_product_expansion.py
   ```
2. 对照 `docs/chapter15/ch15.md` 习题 15.2 的公式，确认输出中 `U`、`S`、`V` 与外积求和为什么能重构出原矩阵 `A`。
3. 修改脚本做小实验：把 `A` 换成其他矩阵（例如 2×3 矩阵），先手算/推理 `U, S, V` 的维度，再运行验证；思考 `np.linalg.svd` 默认返回的 `V` 是转置形式这一点。
4. 再挑一个带绘图或模型训练的脚本（如 `codes/ch07/svm_demo.py`），体验“读 `@desc` → 找对应习题 → 运行 → 对照图/输出”的完整流程。
5. 把实验命令、输出差异、你的解释写进学习笔记，准备在 K04 提交第一个学习 commit。

**要养成的习惯**：看任何 `codes/chXX/*.py` 先读文件头 `@desc`，它直接写明对应第几题；再打开文档中那道题，逐行把代码变量映射到公式符号。

**验收**：能不看代码解释“为什么 `S[0] * np.outer(U[:,0], V[:,0]) + S[1] * np.outer(U[:,1], V[:,1])` 能还原 `A`”，并成功让修改后的脚本给出合理输出。

## 知识点 K04｜把学习沉淀为 Git 历史：一个知识点一个 commit

**目标**：用 Git 记录学习轨迹，既能回看进度，也避免“学完就忘、无法复盘”。

**推荐做法**：

1. 在自己的 fork 或本地仓库基于 `main` 建学习分支，例如：
   ```powershell
   git checkout -b learn/your-name main
   ```
   学习笔记可以放在独立目录（如 `notes/`）或你自己的笔记仓库，不要直接向 `main` 提交；想给原仓库做贡献时再按 K33 单独提 PR。
2. **每个知识点只做一个 commit**：完成 K01 的目录笔记就提交一次；完成第 2 章的手推 + 代码实验再提交一次。不要把三章内容攒成一个巨大 commit，也不要把一个知识点拆成“改拼写”“调格式”等多个无意义 commit。
3. 提交信息使用统一的“范围 + 动作 + 内容”格式，便于 `git log` 直接当目录：
   ```text
   learn(K07): 手推感知机对偶形式并完成习题2.2代码实验
   ```
   其中 `K07` 与本指南编号对应，正文里可写 1–3 行：今天解决了什么、卡在哪里、如何验证。
4. 每个知识点结束前检查：`git status` 没有遗漏文件；`git diff --cached` 只包含本知识点内容；`git log -1 --stat` 能看出本次产出。
5. 每周用 `git log --oneline --reverse` 回顾一次，把仍讲不清的编号标出来，下一轮优先补。

**验收**：你的分支上至少有 2 个“一个知识点一个 commit”的提交，且只看 commit 标题就能知道对应哪一章、做了什么。

## 知识点 K05｜搞懂仓库的写作链路：Notebook → Markdown → VitePress

**目标**：需要勘误或贡献时，知道改哪个文件、怎么验证，不会改错源头。

**链路与对应文件**：

1. **源头是 Notebook**：`notebook/partXX/**/chXX.ipynb` 保存推导、代码和运行输出；修改内容时优先改 ipynb 并重新执行，保证输出与代码一致。
2. **发布物是 Markdown**：把 Notebook 导出为 Markdown，覆盖到 `docs/chapterXX/chXX.md` 对应章节；图片放在章节目录或 `docs/images/`，用相对路径引用（见 `docs/chapter23/ch23.md` 引用 `../images/23-1.png` 的写法）。
3. **站点由 VitePress 生成**：`docs/.vitepress/config.mts` 定义三篇侧边栏；修改后本地运行 `npm run docs:dev` 检查公式（配置了 `markdown.math: true`）、图片和目录是否正常，再运行 `npm run docs:build` 确认构建通过。
4. **合稿脚本**：`codes/summary/merge_docs.py` 遍历 `docs/`，按第 01–11 章、第 14–21 章、第 23–28 章合并为三份 summary，用于整书导出，不是日常编辑入口。
5. **自动部署**：`.github/workflows/deploy.yml` 在 push 到 `main` 时用 Node 24 执行 `npm ci`、`npm run docs:build` 并部署 GitHub Pages。

**贡献时的格式约定**（与 README 协作规范一致）：公式推导尽量用初学者能懂的数学概念；涉及定理证明可附参考链接；每道题保持“题目 → 解答思路 → 解答步骤”的文档结构。

**验收**：能说出“修正第 7 章某道题的一个推导错误”需要改哪两类文件、用什么命令验证；本地 `npm run docs:build` 成功。

## 知识点 K06｜第1章 统计学习方法概论：三要素与模型评估

**本节掌握**：统计学习的基本假设与学习流程；“模型、策略、算法”三要素；经验风险与结构风险；过拟合及正则化；生成模型与判别模型；评估指标与交叉验证。

**仓库材料**：
- 文档：`docs/chapter01/ch01.md`（习题 1.1、1.2）
- Notebook：`notebook/part01/notes/ch01.ipynb`
- 代码：本章没有 `codes/ch01/`，属于纯概念与推导章。

**学习步骤**：
1. 读教材第 1 章，先写出三要素分别回答什么问题（假设空间？损失函数/风险？优化方法？），再打开习题 1.1、1.2 独立作答。
2. 对照文档检查：你对经验风险最小化与结构风险最小化的关系、极大似然估计与经验风险的关系是否说清楚。
3. 在 notebook 中运行/阅读统计与概率小例子，确认二项分布、贝叶斯公式等前置知识无盲区。
4. 用自己的话做一个“模型评估指标速查表”：准确率、精确率、召回率、F1、回归的平方损失等，各举一个适用场景。

**验收**：能举一个“训练误差低但泛化差”的例子，并指出用哪一种策略（正则化/交叉验证/更多数据）缓解；能解释为什么生成模型和判别模型学的是不同条件分布。

## 知识点 K07｜第2章 感知机：原始形式、对偶形式与收敛性

**本节掌握**：感知机模型与线性可分条件；误分类驱动的损失函数；原始形式与对偶形式的随机梯度下降；Novikoff 收敛定理的结论与条件。

**仓库材料**：
- 文档：`docs/chapter02/ch02.md`（习题 2.1、2.2、2.3）
- 代码：`codes/ch02/perceptron.py`（习题 2.2：从训练数据求解感知机模型）
- Notebook：`notebook/part01/notes/ch02.ipynb`（含书中例题迭代过程与配图）

**学习步骤**：
1. 先手推：为什么损失函数取所有误分类点到超平面的距离之和（去掉 1/||w||）？写下梯度。
2. 独立做习题 2.1，核对文档中每一步 w、b 的更新；必须能手算完整迭代直到无误分类点。
3. 阅读 `codes/ch02/perceptron.py`，找出学习率、迭代循环、误分类判断和更新公式分别对应代码哪几行，并运行。
4. 对照 `my_` 之外的脚本与文档，练习对偶形式：样本只以内积形式出现，提前计算 Gram 矩阵；尝试把代码改成对偶形式（或独立实现）。
5. 思考习题 2.3：感知机为什么不能表示 XOR？多分类如何用 One-vs-Rest 推广？

**验收**：能脱稿写出原始形式更新规则与对偶形式更新规则，并解释两者在什么情况下计算更省；能说明感知机收敛的前提与局限（依赖线性可分、解不唯一）。

## 知识点 K08｜第3章 k近邻法：距离度量、k 值选择与 kd 树

**本节掌握**：kNN 的多数表决规则；距离度量（Lp 距离）；k 值对偏差/方差的影响；kd 树的构造与最近邻/k 近邻搜索；搜索剪枝依据。

**仓库材料**：
- 文档：`docs/chapter03/ch03.md`（习题 3.1、3.2、3.3）
- 代码：`codes/ch03/k_neighbors_classifier.py`（习题 3.1：不同 k 值比较）、`codes/ch03/kd_tree_demo.py`（习题 3.2：sklearn KDTree 构建与最近邻）、`codes/ch03/my_kd_tree.py`（习题 3.3：自编程 kd 树 k 近邻搜索）
- Notebook：`notebook/part01/notes/ch03.ipynb`

**学习步骤**：
1. 读教材 kNN 与 kd 树两节，先手画习题 3.2 数据集的 kd 树（注意按坐标轴轮流切分、取中位数），再对照解答图 `docs/images/3-1-KD-Tree-Demo.png`。
2. 运行 `k_neighbors_classifier.py`，观察 k 从 1 变化时决策边界/准确率如何变化，用自己的话总结 k 过小和过大的后果。
3. 阅读 `my_kd_tree.py`：分清建树 `Node`/`KDTree` 与搜索函数，重点理解“为什么另一侧子树可以剪枝”（当前最近距离与到分割超平面的距离比较）。
4. 不调用 `sklearn.neighbors.KDTree`，自己跟着 `my_kd_tree.py` 手动模拟一次 k=3 的搜索路径，记录访问过的节点。

**验收**：给定一个二维点集，能在 5 分钟内手工建出 kd 树并完成一次最近邻查询；能解释 kNN 没有显式训练过程为什么预测代价高。

## 知识点 K09｜第4章 朴素贝叶斯法：条件独立假设与参数估计

**本节掌握**：贝叶斯定理导出的后验最大化；朴素贝叶斯“条件独立性假设”到底假设了什么；先验与条件概率的极大似然估计；贝叶斯估计（拉普拉斯平滑）及参数选取。

**仓库材料**：
- 文档：`docs/chapter04/ch04.md`（习题 4.1、4.2）
- Notebook：`notebook/part01/notes/ch04.ipynb`
- 代码：本章无 `codes/ch04/`，以手算和 notebook 为主。

**学习步骤**：
1. 先不看书推导：由 $P(Y|X) \propto P(Y)\prod_i P(X_i|Y)$ 出发，写出分类决策规则，并说明为什么分母 $P(X)$ 可省略。
2. 独立完成习题 4.1、4.2 的计数与概率计算，对照文档检查拉普拉斯平滑时分子分母分别加的是什么。
3. 用 notebook 中的代码核对计算结果，并思考：当某个属性值在训练集某类别中未出现时，不平滑会发生什么？
4. 用自己的话说明“朴素”二字的代价：特征相关时估计会偏到哪里去。

**验收**：能从头手算一个含 2 个特征的朴素贝叶斯分类例子（含贝叶斯估计），并说出朴素贝叶斯适合高维稀疏文本分类的原因。

## 知识点 K10｜第5章 决策树：信息增益、基尼指数与剪枝

**本节掌握**：特征选择准则（信息增益 ID3、信息增益比 C4.5、基尼指数 CART）；ID3/C4.5/CART 生成算法；决策树剪枝（预剪枝/后剪枝、CART 代价复杂度剪枝）。

**仓库材料**：
- 文档：`docs/chapter05/ch05.md`（习题 5.1–5.4，含剪枝示意图 `docs/images/5-1-prune.png`、`5-2-prune-T4.png`）
- 代码：`codes/ch05/my_decision_tree.py`（习题 5.1：自编程 C4.5）、`codes/ch05/decision_tree_demo.py`（sklearn 决策树对比）、`codes/ch05/my_least_squares_regression_tree.py`（习题 5.2：最小二乘回归树）
- Notebook：`notebook/part01/notes/ch05.ipynb`

**学习步骤**：
1. 先手算信息熵、条件熵、信息增益与信息增益比，再对照习题 5.1 文档中每一步选出的划分特征。
2. 运行 `decision_tree_demo.py` 与自编程 `my_decision_tree.py`，比较输出树结构；需先完成 K02 的 Graphviz 安装才能正常画树。
3. 精读 `my_least_squares_regression_tree.py`：找到平方误差最小化的切分点遍历逻辑，理解回归树与分类树选择准则的差别。
4. 对照习题 5.3、5.4 的剪枝解答，手算一次 CART 剪枝的损失函数下降，理解“为什么剪枝能提升泛化”。
5. 小实验：改 `max_depth`/`min_samples_leaf` 观察 sklearn 树复杂度变化，并把观察写入笔记。

**验收**：能脱稿写出信息增益、信息增益比、基尼指数公式；能解释 C4.5 为什么用增益比修正“取值多的特征占优”的问题。

## 知识点 K11｜第6章 逻辑斯谛回归与最大熵模型：从模型到最优化

**本节掌握**：逻辑斯谛回归模型及交叉熵/极大似然目标；最大熵原理与最大熵模型；拉格朗日乘子法导出对偶问题；梯度下降/拟牛顿（DFP）求解。

**仓库材料**：
- 文档：`docs/chapter06/ch06.md`（习题 6.1–6.3）
- 代码：`codes/ch06/my_logistic_regression.py`（习题 6.2：梯度下降/上升法实现逻辑回归学习）、`codes/ch06/maxent_dfp.py`（习题 6.3：最大熵模型的 DFP 算法）
- Notebook：`notebook/part01/notes/ch06.ipynb`

**学习步骤**：
1. 从二分类逻辑斯谛模型出发，推导负对数似然，并求梯度；对照文档习题 6.1 的推导检查每一步。
2. 阅读 `my_logistic_regression.py`：找到梯度计算与参数更新，运行并观察迭代次数/学习率对收敛的影响。
3. 学习最大熵模型：写出熵最大化 + 期望约束的原始问题，用拉格朗日函数推出对偶函数，理解为什么最终是凸优化问题（习题 6.2/6.3）。
4. 阅读 `maxent_dfp.py`：分清目标函数、梯度、DFP 的搜索方向与步长，运行并与文档结果核对。
5. 补充：sklearn 的 `LogisticRegression` 默认带 L2 正则，思考它与本仓库无正则/不同目标函数实现的差别。

**验收**：能解释“最大熵模型在满足约束的分布中选熵最大的”，并能写出 DFP 相比普通梯度下降多维护了什么矩阵（近似 Hessian 逆）。

## 知识点 K12｜第7章 支持向量机：对偶、KKT 与软间隔

**本节掌握**：线性可分 SVM 的原始问题与对偶问题；支持向量的几何意义；KKT 条件；软间隔与合页损失；核技巧；SMO/序列最小最优化思路；多分类推广。

**仓库材料**：
- 文档：`docs/chapter07/ch07.md`（习题 7.1–7.4）
- 代码：`codes/ch07/svm_demo.py`（习题 7.2：训练线性 SVM 并画出分离超平面、间隔边界与支持向量）
- Notebook：`notebook/part01/notes/ch07.ipynb`（含习题 7.2 配图 `docs/chapter07/output_22_0.png`）

**学习步骤**：
1. 这是全书推导重点：先独立从间隔最大化推出原始问题，再用拉格朗日对偶化并求导得到对偶问题，最后对照习题 7.1 解答。
2. 手算习题 7.2 的数据集，标出支持向量，再运行 `svm_demo.py` 核验 `w`、`b`、支持向量与图形。
3. 对照习题 7.3、7.4，理解软间隔中松弛变量与惩罚参数 C 的作用，以及核函数如何避免显式高维映射。
4. 在 notebook 中查找 SMO 相关推导或实验，尝试用自己的话讲清楚“每次选两个变量更新”的原因。
5. 可扩展实验：把 `svm_demo.py` 的 `kernel` 改成 `rbf` 或调 C，观察间隔边界变化并记录。

**验收**：能独立写出 SVM 对偶问题，并解释为什么最终预测只依赖支持向量与核函数内积；能说明 C 增大时模型更偏向硬间隔还是软间隔。

## 知识点 K13｜第8章 提升方法：AdaBoost 与前向分步加法模型

**本节掌握**：Boosting 的基本思想；AdaBoost 的权重更新与系数公式；AdaBoost 是前向分步加法模型与指数损失；训练误差上界与间隔理论结论；提升树/Bagging 区别。

**仓库材料**：
- 文档：`docs/chapter08/ch08.md`（习题 8.1、8.2）
- 代码：`codes/ch08/my_adaboost.py`（习题 8.1：自编程 AdaBoost）、`codes/ch08/adaboost_demo.py`（sklearn AdaBoostClassifier 对比）
- Notebook：`notebook/part01/notes/ch08.ipynb`

**学习步骤**：
1. 读教材 AdaBoost 算法，手算习题 8.1 中每轮基分类器的误差率、分类器系数 $\alpha_m$ 和样本权重更新。
2. 运行 `adaboost_demo.py` 与 `my_adaboost.py`，对比两者结果是否一致；检查 `my_adaboost.py` 中的弱学习器类型与权重归一化。
3. 对照文档中习题 8.2 的推导，理解 AdaBoost 的指数损失与前向分步优化，以及为什么训练误差会指数级下降。
4. 用自己的话对比 Bagging（并行、降方差）与 Boosting（串行、降偏差）的差异。

**验收**：能写出 AdaBoost 分类器系数与样本权重更新公式，并解释被错误分类的样本为什么在下一轮权重变大。

## 知识点 K14｜第9章 EM 算法：为什么迭代能单调提升似然

**本节掌握**：EM 算法的 E 步/M 步推导（Jensen 不等式）；Q 函数；收敛性结论；三硬币模型；高斯混合模型（GMM）的 EM 参数更新；GEM 推广的思想。

**仓库材料**：
- 文档：`docs/chapter09/ch09.md`（习题 9.1–9.4，含图 `docs/chapter09/output_29_0.png`）
- 代码：`codes/ch09/three_coin_EM.py`（习题 9.1）、`codes/ch09/my_gmm.py`（习题 9.3：自编程二分量 GMM）、`codes/ch09/gmm_demo.py`（sklearn GaussianMixture 对比）
- Notebook：`notebook/part01/notes/ch09.ipynb`

**学习步骤**：
1. 先推导 EM 的核心不等式：为什么引入隐变量后下界（Q 函数）更容易优化，以及 E 步求的是哪个后验期望。
2. 对照习题 9.1 手算三硬币模型一次完整 E 步和 M 步，然后运行 `three_coin_EM.py` 比较迭代轨迹。
3. 学习 GMM：写出完全数据对数似然，推出响应度（后验概率）与均值、协方差、混合系数的更新公式；对照习题 9.3。
4. 运行 `gmm_demo.py` 和 `my_gmm.py`，注意两者参数个数差异（文档说明自编程求 5 个参数）以及初始化敏感性：多换几组随机初始值观察结果。
5. 思考题 9.4：EM 是否保证全局最优？一定会收敛到局部最优吗？

**验收**：能默写 GMM 的 E 步责任度公式和 M 步更新公式，并解释“为什么 EM 不能直接求导解出隐变量模型参数”。

## 知识点 K15｜第10章 隐马尔可夫模型：前向-后向与 Viterbi

**本节掌握**：HMM 的模型定义（初始分布、状态转移、观测概率）与两个基本假设；概率计算的前向/后向算法；学习问题的 Baum-Welch（EM）；预测问题的 Viterbi 算法。

**仓库材料**：
- 文档：`docs/chapter10/ch10.md`（习题 10.1–10.5）
- 代码：`codes/ch10/hidden_markov_backward.py`（习题 10.1 后向算法）、`codes/ch10/hidden_markov_forward_backward.py`（习题 10.2 前向后向算法）、`codes/ch10/hidden_markov_viterbi.py`（习题 10.3 Viterbi 算法）
- Notebook：`notebook/part01/notes/ch10.ipynb`

**学习步骤**：
1. 读教材 HMM 定义，先写清 $A$、$B$、$\pi$ 三个参数矩阵的维度与含义，再手算习题 10.1 的前向概率。
2. 对照文档手算后向变量 $\beta_t(i)$，并理解前向-后向如何联合给出状态后验及观测序列概率。
3. 运行三个脚本，输入相同参数与观测序列，核对前向-后向与 Viterbi 输出；重点看 Viterbi 的“回溯指针”实现。
4. 对照习题 10.4/10.5 理解 Baum-Welch 中期望计数如何更新参数，并区分“概率最大路径（Viterbi）”与“每个时刻最可能状态”不是同一件事。

**验收**：能解释前向算法如何用动态规划避免枚举所有状态序列；能说明 Viterbi 的递推式与回溯过程。

## 知识点 K16｜第11章 条件随机场：线性链 CRF 的矩阵计算

**本节掌握**：概率无向图模型与团/最大团；线性链 CRF 的定义与势函数；前向-后向递推的矩阵形式；状态序列概率计算与最优路径（Viterbi）；CRF 与 HMM 的判别式差异。

**仓库材料**：
- 文档：`docs/chapter11/ch11.md`（习题 11.1–11.4，含图 `docs/images/11-1-Maximal-Clique.png`）
- 代码：`codes/ch11/crf_matrix.py`（习题 11.4：矩阵形式计算所有路径概率及最大概率路径）
- Notebook：`notebook/part01/notes/ch11.ipynb`

**学习步骤**：
1. 读教材前先复习 HMM，再理解 CRF 为什么是判别模型、为什么需要对所有路径归一化（配分函数 $Z$）。
2. 独立做习题 11.1–11.3，检查你对极大团、线性链 CRF 特征函数与势函数的理解。
3. 阅读并运行 `crf_matrix.py`：手算习题 11.4 的转移矩阵、状态特征矩阵对应的转移/起点/终点得分，再核对脚本输出路径概率与最优状态序列。
4. 用矩阵乘法手工模拟一步递推，理解“矩阵形式”如何把求和与取最大统一表达。

**验收**：能写出线性链 CRF 参数化形式与递推矩阵定义，并说出 CRF 相比 HMM 不假设观测独立、能利用丰富全局特征的优势。

## 知识点 K17｜第14章 聚类方法：相似度、层次聚类与分裂聚类

**本节掌握**：样本间相似度/距离度量；层次聚类（自底向上聚合与自顶向下分裂）及类间距离定义；K-means 及优缺点；聚类评价的直观标准。

**仓库材料**：
- 文档：`docs/chapter14/ch14.md`（习题 14.1–14.4）
- 代码：`codes/ch14/divisive_clustering.py`（习题 14.1：分裂聚类算法）
- Notebook：`notebook/part02/ch14.ipynb`（注意 part02 无 `notes` 子目录）

**学习步骤**：
1. 读教材第 14 章，整理距离/相似度表与四种类间距离（最短、最长、中心、平均）的定义。
2. 独立做习题 14.1，按文档一致的距离定义手动完成第一次分裂，再运行 `divisive_clustering.py` 验证。
3. 阅读脚本：找到“如何选待分裂簇、如何二分裂”的实现逻辑，思考分裂聚类与凝聚聚类的计算复杂度差异。
4. 对照习题 14.2–14.4，比较 K-means（需指定 k、对初值敏感、只适合凸簇）与层次聚类；如有余力可用 sklearn 在同一数据上对比结果。

**验收**：能给一个 2 维点集手算一轮分裂聚类和一轮 K-means，并说明聚类结果为什么没有唯一“标准答案”。

## 知识点 K18｜第15章 奇异值分解：紧奇异值分解与外积展开

**本节掌握**：SVD 的定义（$A=U\Sigma V^T$）与几何意义；紧奇异值分解/截断 SVD；外积展开式与低秩近似（Eckart–Young 意义）；与特征值分解的关系。

**仓库材料**：
- 文档：`docs/chapter15/ch15.md`（习题 15.1–15.5）
- 代码：`codes/ch15/my_svd.py`（习题 15.1：自编程实现 SVD）、`codes/ch15/outer_product_expansion.py`（习题 15.2：外积展开式，K03 已跑通）
- Notebook：`notebook/part02/ch15.ipynb`

**学习步骤**：
1. 读教材第 15 章，先复习实对称矩阵特征分解，再理解 $A^TA$ 的特征向量为何构成 $V$、奇异值为何是特征值平方根。
2. 独立手算一个小矩阵的 SVD，对照习题 15.1 文档和 `my_svd.py` 的实现（注意正交化/符号约定与 numpy 输出可能差负号）。
3. 结合 `outer_product_expansion.py` 的结果，理解外积展开式如何写成若干秩 1 矩阵之和。
4. 做截断实验：只保留最大奇异值重构矩阵，比较与原矩阵差异，联系习题 15.3–15.5。

**验收**：能解释奇异值的几何意义、截断 SVD 为什么给出最佳低秩近似，并能手算 2×2 矩阵的 SVD。

## 知识点 K19｜第16章 主成分分析：最大方差视角与 SVD 求解

**本节掌握**：PCA 的总体/样本定义；主成分是协方差矩阵的特征向量；方差最大化与重构误差最小化等价；样本矩阵 SVD 与 PCA 的关系；降维与白化。

**仓库材料**：
- 文档：`docs/chapter16/ch16.md`（习题 16.1–16.3）
- 代码：`codes/ch16/pca_svd.py`（习题 16.1：基于样本矩阵 SVD 的主成分分析）
- Notebook：`notebook/part02/ch16.ipynb`

**学习步骤**：
1. 先手推：对投影方向 $u$（$||u||=1$）最大化投影方差，得到 $Xu$ 的协方差矩阵特征问题。
2. 对照习题 16.1 文档，理解对样本矩阵 $X$ 做 SVD 后 $V$ 的列即主成分方向、奇异值平方与方差的关系（注意是否中心化）。
3. 阅读并运行 `pca_svd.py`，手工核对前几个主成分与解释方差比例；再与 sklearn `PCA` 结果对比（符号可不同）。
4. 对照习题 16.2/16.3，理解核 PCA 或降维后重构的思想。

**验收**：能从“最大化投影方差”推到“协方差矩阵特征分解”，并说明 PCA 前为什么通常要中心化/标准化。

## 知识点 K20｜第17章 潜在语义分析：词-文档矩阵分解与 NMF

**本节掌握**：词-文档矩阵与文本潜在语义；LSA 的截断 SVD 解法；非负矩阵分解（NMF）及其与聚类/概率模型的联系；KL 散度损失下的 NMF 乘法更新规则。

**仓库材料**：
- 文档：`docs/chapter17/ch17.md`（习题 17.1–17.4，含图 `docs/images/17-1-word-text-matrix.png`）
- 代码：`codes/ch17/lsa_svd.py`（习题 17.1：SVD 进行 LSA）、`codes/ch17/divergence_nmf_lsa.py`（习题 17.2：散度损失 NMF）
- Notebook：`notebook/part02/ch17.ipynb`

**学习步骤**：
1. 先理解词-文档矩阵形状与稀疏性，读图 `17-1-word-text-matrix.png`，明确 LSA 想找的“潜在主题”对应低秩近似中的什么。
2. 手算/核对习题 17.1 的小矩阵 SVD 截断结果，再运行 `lsa_svd.py`；注意文档里词项/文档相似度的计算方式。
3. 学习 NMF：为什么加非负约束能得到“部分-整体”的可解释表示；分别写出欧氏距离损失和 KL 散度损失下的目标函数。
4. 对照习题 17.2 推导散度损失下的乘法更新规则，再读 `divergence_nmf_lsa.py` 核对实现。
5. 思考 LSA 与 PLSA（下一章）的区别：一个是代数分解，一个是概率生成模型。

**验收**：能解释 LSA 如何用截断 SVD 做同义词/文档相似度计算，并写出 KL 散度 NMF 的迭代更新公式。

## 知识点 K21｜第18章 概率潜在语义分析：PLSA 的生成模型与 EM

**本节掌握**：PLSA 的生成过程（文档-主题-词）；模型参数与对数似然；用 EM 算法求解 PLSA（E 步求主题后验、M 步更新参数）；PLSA 与 LSA 的对应关系及过拟合问题。

**仓库材料**：
- 文档：`docs/chapter18/ch18.md`（习题 18.1–18.3，含图 `docs/images/18-3-Text-Dataset.png`）
- 代码：`codes/ch18/em_plsa.py`（习题 18.3：基于生成模型的 EM 算法 PLSA）
- Notebook：`notebook/part02/ch18.ipynb`

**学习步骤**：
1. 读教材 PLSA 一节，先写出联合概率 $P(d,w)=\sum_z P(z)P(d|z)P(w|z)$，明确图中文档-主题-词的关系。
2. 独立做习题 18.1/18.2，手推完全数据似然与 E 步责任度公式，再对照文档。
3. 阅读 `em_plsa.py`：找到 E 步后验计算、M 步参数归一化及收敛判断，运行并观察迭代对数似然变化。
4. 对比 LSA：PLSA 的参数可以解释为主题上的词分布，但参数数量随文档数增长、容易过拟合——这正是 LDA 引入先验的动机。

**验收**：能写出 PLSA 的 EM 更新公式，并解释为什么 PLSA 不是对新文档完全生成式的（文档主题分布需重新估计）。

## 知识点 K22｜第19章 马尔可夫链蒙特卡罗法：MC 积分、MH 与 Gibbs

**本节掌握**：蒙特卡罗积分与期望估计；马尔可夫链、平稳分布、细致平衡条件；Metropolis–Hastings 采样与接受率；吉布斯采样（条件分布轮流采样）；burn-in 与样本相关性。

**仓库材料**：
- 文档：`docs/chapter19/ch19.md`（习题 19.1–19.8，含图 `output_93_2.png`、`output_109_1.png`）
- 代码：`codes/ch19/monte_carlo_method.py`（习题 19.1 蒙特卡罗积分）、`codes/ch19/metropolis_hastings.py`（习题 19.7）、`codes/ch19/gibbs_sampling.py`（习题 19.8）
- Notebook：`notebook/part02/ch19.ipynb`

**学习步骤**：
1. 先做习题 19.1：把积分写成期望形式，用样本均值估计，并理解方差随样本数 $N$ 以 $1/\sqrt{N}$ 收敛。
2. 学习 MCMC 基础：证明细致平衡条件推出平稳分布；对照文档理解接受率 $\alpha$ 的构造。
3. 阅读并运行 `metropolis_hastings.py`，改变提议分布方差/proposal 宽度，观察接受率与样本混合速度；对照习题 19.7 的后验均值方差。
4. 阅读 `gibbs_sampling.py`：理解它其实是接受率恒为 1 的 MH 特例，条件分布如何轮流抽样；观察 burn-in 去除前后估计是否稳定。
5. 注意脚本设定了较多样本数（`m`/`n` 参数），运行前先看参数规模避免久等。

**验收**：能解释“为什么样本不独立也能估计期望”、MH 接受率公式的直观含义，以及 Gibbs 采样何时适用。

## 知识点 K23｜第20章 潜在狄利克雷分配：LDA 与吉布斯采样

**本节掌握**：LDA 的概率图模型与生成过程；Dirichlet 先验、共轭后验；文档-主题与主题-词分布；坍缩吉布斯采样更新公式；LDA 与 PLSA/聚类的区别。

**仓库材料**：
- 文档：`docs/chapter20/ch20.md`（习题 20.1–20.5，含图 `docs/images/20-5-EM-E step.png`、`20-5-EM-M step.png`）
- 代码：`codes/ch20/gibbs_sampling_lda.py`（习题 20.2：LDA 吉布斯抽样算法）
- Notebook：`notebook/part02/ch20.ipynb`

**学习步骤**：
1. 读教材 LDA 生成过程，画板表示（plate notation）：每个文档的主题分布、每个词的主题与词分布；理解 Dirichlet 先验的作用。
2. 对照文档习题 20.1/20.2，理解基于共轭性积分掉 $\theta,\varphi$ 后得到的 Gibbs 条件概率公式（四项计数相乘）。
3. 阅读 `gibbs_sampling_lda.py`：找到文档-主题计数矩阵、主题-词计数矩阵、采样新主题的循环和参数 $\alpha,\beta$；运行后观察困惑度/主题词变化。
4. 对比习题 20.3–20.5 中 EM 视角与 Gibbs 视角；用自己的话说明 LDA 相比 PLSA 多了什么、解决了什么问题。

**验收**：能写出 LDA 的生成步骤与坍缩 Gibbs 更新比例式，并能解释 α、β 对主题稀疏性的影响。

## 知识点 K24｜第21章 PageRank：随机游走、幂迭代与阻尼系数

**本节掌握**：有向图转移矩阵；基本 PageRank 的迭代公式与极限分布；幂法求解；悬挂节点/非周期问题；阻尼系数（random walk with teleportation）的修正模型；PersonalRank 扩展。

**仓库材料**：
- 文档：`docs/chapter21/ch21.md`（习题 21.1–21.4）
- 代码：`codes/ch21/page_rank.py`（习题 21.2：基本定义 PageRank 迭代）
- Notebook：`notebook/part02/ch21.ipynb`

**学习步骤**：
1. 读教材第 21 章，写出转移矩阵 $M$ 每一列/行的概率含义（注意本仓库代码使用 `Rt = M · Rt`，需确认矩阵按列随机还是行随机）。
2. 运行 `page_rank.py`，它用 5 个不同初始分布 `R0` 迭代同一转移矩阵；观察输出是否收敛到同一向量，从实验上说明“极限分布与初始分布无关”。
3. 手算习题 21.1/21.2 的迭代；对照习题 21.3/21.4 理解阻尼模型 $R_{t+1}=d M R_t +(1-d)/N \cdot 1$ 如何保证收敛和避免悬挂节点问题。
4. 尝试改 `page_rank.py` 为带阻尼系数的版本，比较结果差异。

**验收**：能解释 PageRank 与马尔可夫链平稳分布的关系，并说明阻尼系数 d 的作用和取值直觉。

## 知识点 K25｜第23章 前馈神经网络：反向传播手推与 MNIST 实现

**本节掌握**：神经元/激活函数（Sigmoid、ReLU 等）；前馈神经网络结构与万能逼近直觉；反向传播链式法则；损失函数与梯度下降；MNIST 手写数字分类实战。

**仓库材料**：
- 文档：`docs/chapter23/ch23.md`（习题 23.1–23.7，含图 `docs/images/23-*.png`）
- 代码：`codes/ch23/feedforward_nn_backpropagation.py`（习题 23.3：自编程反向传播 + MNIST）
- Notebook：`notebook/part03/notes/ch23.ipynb`

**学习步骤**：
1. 读教材第 23 章，先做习题 23.1：用两层前馈网络和 Sigmoid 激活表示 XNOR，并说明为什么单层感知机做不到。
2. **手推一遍两层网络的反向传播**：对权重和偏置分别求偏导，写清误差项 $\delta$ 的定义，再对照习题 23.3 的推导。
3. 阅读 `feedforward_nn_backpropagation.py`：找出权重初始化、前向传播、`sigmoid_derivative`、反向传播、参数更新；运行脚本（首次会下载 MNIST，需网络）。
4. 小实验：改学习率 `alpha`、隐藏层大小或迭代轮数，记录损失/准确率变化；尝试把激活函数改为 ReLU（需同步改导数）。
5. 余下习题 23.4–23.7 涉及深度学习框架使用与训练技巧，按文档在 notebook 中运行体会。

**验收**：能在一张纸上完整手推 2-2-2 网络的 BP 一次，并对照代码说出每个变量对应哪个梯度；能解释梯度消失与激活函数选择的关系。

## 知识点 K26｜第24章 卷积神经网络：卷积、池化与 TextCNN

**本节掌握**：数学卷积与机器学习卷积（互相关）的区别；卷积层/池化层/感受野与参数共享；CNN 反向传播思路；文本卷积 TextCNN 的架构与实现。

**仓库材料**：
- 文档：`docs/chapter24/ch24.md`（习题 24.1–24.10，含图 `docs/images/24-4.png`、`24-7.png`）
- 代码：`codes/ch24/cnn-text-classification.py`（习题 24.7：基于 CNN 的句子分类）
- Notebook：`notebook/part03/notes/ch24.ipynb`

**学习步骤**：
1. 先做习题 24.1：按定义证明数学卷积等于翻转后的机器学习卷积；理解 `rot180` 关系。习题 24.2–24.6 练习计算输出尺寸、参数量与反向传播。
2. 读教材 CNN 一节，整理卷积输出尺寸公式与池化作用（平移不变性、降维）。
3. 阅读 `cnn-text-classification.py`：找出词嵌入、不同卷积核宽度、`max_pool`/全局最大池化与分类头，画出模型数据流图。
4. 运行脚本（如涉及数据集下载，先看脚本开头的数据准备部分）；观察训练/评估输出。
5. 对比 notebook 中其他 CNN 实验与文档图片，思考 TextCNN 为什么能捕捉局部 n-gram 特征。

**验收**：能给出输入 $H\times W$、卷积核 $k\times k$、步长 s、填充 p 下的输出尺寸和参数数量公式；能说清楚 CNN 相比全连接网络参数少在哪里。

## 知识点 K27｜第25章 循环神经网络：BPTT、LSTM 与 GRU

**本节掌握**：简单循环神经网络（Elman/Jordan）结构与公式；随时间反向传播（BPTT）及梯度消失/爆炸；LSTM 的门控结构与细胞状态；GRU；序列建模应用。

**仓库材料**：
- 文档：`docs/chapter25/ch25.md`（习题 25.1–25.6，含图 `docs/images/25-1.png`、`25-4.png`、`25-6.png`）
- Notebook：`notebook/part03/notes/ch25.ipynb`
- 代码：本章**没有** `codes/ch25/`，请直接以 notebook 中的实现和输出为准；如需框架实现可参考第 26 章 `codes/ch26/` 里的 PyTorch LSTM 用法。

**学习步骤**：
1. 读教材第 25 章，对照图 25.1 写出简单 RNN 的隐状态更新式与输出式，并比较 Jordan RNN 与 Elman RNN（习题 25.1）。
2. 习题 25.2–25.4 重点推导 BPTT 与 LSTM 各门梯度；手写 LSTM 前向公式（遗忘门、输入门、候选状态、输出门、细胞状态更新）。
3. 打开 `notebook/part03/notes/ch25.ipynb` 逐格运行，结合图 `25-4.png`、`25-6.png` 理解 LSTM 如何缓解梯度消失。
4. 用一句话回答：为什么普通 RNN 难以捕捉长距离依赖，而 LSTM 的细胞状态“加法更新”有帮助。

**验收**：能默写 LSTM 四个核心公式并说明每个门控制什么信息；能解释梯度爆炸为什么可用梯度裁剪缓解。

## 知识点 K28｜第26章 序列到序列模型：Encoder-Decoder 与注意力

**本节掌握**：Seq2Seq 的编码器-解码器框架；教师强制（teacher forcing）；注意力机制（Attention）如何解决定长向量瓶颈；基于 CNN 的 Seq2Seq；Transformer 的基本组成（自注意力、多头、位置编码）。

**仓库材料**：
- 文档：`docs/chapter26/ch26.md`（习题 26.1–26.5；README 标注该章 🚧 仍在完善，遇到不完整处属正常）
- 代码：`codes/ch26/lstm_seq2seq.py`（习题 26.1：4 层 LSTM 的 Seq2Seq 编码器/解码器）、`codes/ch26/cnn_seq2seq.py`（习题 26.4：基于 CNN 的 Seq2Seq）
- Notebook：`notebook/part03/notes/ch26.ipynb`，图见 `docs/images/26-1-S2S-LSTM.png`、`26-4-CNN.png`、`26-5-Attention.png`、`26-5-Transformer.png`

**学习步骤**：
1. 对照图 `26-1-S2S-LSTM.png` 读教材，理解编码器最后隐状态如何作为解码器初始状态，以及解码器逐步生成的过程。
2. 阅读 `lstm_seq2seq.py` 的 `S2SEncoder`/解码器类：注意 `nn.Embedding`、`nn.LSTM` 的输入维度约定（`batch_first` 与否）和输出 `state` 的结构，尝试运行模型前向传播（可构造随机张量做 shape 检查）。
3. 学习 Attention：对照图 `26-5-Attention.png` 写出注意力权重计算过程，理解它如何让解码器直接访问编码器各时刻输出。
4. 阅读 `cnn_seq2seq.py` 并对照图 `26-4-CNN.png`；有余力继续阅读 Transformer 图与文档习题 26.5。
5. 因本章文档还在完善，建议每读完一题就在自己的笔记中补全推导或纠错，可按 K33 反馈。

**验收**：能画出 Seq2Seq 数据流图并说清 Attention 的 Query/Key/Value 在机器翻译中对应什么；能解释 Transformer 相比 RNN 并行化的优势。

## 知识点 K29｜第27章 预训练语言模型：ELMo、BERT 与自编码器

**本节掌握**：预训练 + 微调范式的意义；词向量（Word2Vec 等思想）；ELMo 的双向 LSTM 动态词表示；Transformer 双向编码器与 BERT 掩码语言模型；GPT 自回归思路；自编码器/去噪自编码器。

**仓库材料**：
- 文档：`docs/chapter27/ch27.md`（习题 27.1–27.6，含图 `docs/images/27-*.png` 及 notebook 配图）
- 代码：`codes/ch27/bi-lstm-text-classification.py`（习题 27.1：双向 LSTM 的 ELMo 预训练模型做文本分类）、`codes/ch27/auto_encoder.py`（习题 27.3：2 层卷积编码器 + 2 层卷积解码器的自编码器）
- Notebook：`notebook/part03/notes/ch27.ipynb`（内容较多，约 248 KB，包含较多预训练模型实验）

**学习步骤**：
1. 读教材第 27 章，先区分三类模型目标：自编码（ELMo/Word2Vec 思想）、自回归（GPT）、掩码语言模型（BERT）。
2. 做习题 27.1：对照文档理解 ELMo 如何融合多层双向 LSTM 表示，再阅读 `bi-lstm-text-classification.py`（依赖 `simple_elmo_pytorch`，会通过 `wget`/请求下载数据与权重，注意网络和磁盘）。
3. 做习题 27.3：阅读 `auto_encoder.py`，画出编码器-瓶颈-解码器结构，理解重构损失与表示学习。
4. 在 `ch27.ipynb` 中按顺序运行感兴趣的小节，重点关注预训练模型加载、微调流程与评估指标。
5. 有余力用自己的话完成一张“ELMo / GPT / BERT 对比表”（架构、预训练任务、下游使用方式、优缺点）。

**验收**：能解释“预训练为什么能迁移”、ELMo 的动态词向量相比静态词向量强在哪里、BERT 的 MLM 任务如何构造训练样本。

## 知识点 K30｜第28章 生成对抗网络：极小极大博弈与零和博弈验证

**本节掌握**：GAN 的生成器/判别器目标函数；极小极大博弈与纳什均衡；最优判别器下目标等价于 JS 散度的推导；训练不稳定的原因（模式崩塌、梯度消失）；WGAN/条件 GAN 等改进方向。

**仓库材料**：
- 文档：`docs/chapter28/ch28.md`（习题 28.1–28.6，含图 `docs/images/28-6.png`）
- 代码：`codes/ch28/zero_sum_game.py`（习题 28.2：零和博弈的代码验证）
- Notebook：`notebook/part03/notes/ch28.ipynb`

**学习步骤**：
1. 读教材第 28 章，先写出 GAN 的 min-max 目标，并理解生成器与判别器交替优化的流程。
2. 独立推导：固定生成器时最优判别器 $D^*(x)$ 的形式，以及代入后目标为何与 JS 散度相关（对照习题 28.1/28.3 等文档）。
3. 运行 `zero_sum_game.py`，理解矩阵博弈/混合策略均衡的数值验证与 GAN 博弈的类比。
4. 在 `ch28.ipynb` 中运行 GAN 示例，观察生成样本随训练的变化；记录至少一种训练不稳定现象。
5. 阅读习题中关于 WGAN、条件 GAN、评估指标等扩展内容，整理一页改进方法笔记。

**验收**：能写出 GAN 目标函数并解释最优判别器推导；能说出至少两条 GAN 训练不稳定的原因及对应改进。

## 知识点 K31｜选读：`notebook/part04` 强化学习笔记（第34–40章）

**说明**：仓库 `docs/` 与 `codes/` 尚未收录强化学习部分，但 `notebook/part04/notes/` 已有 7 份笔记，适合作为深度学习之后的拓展选读，也是参与贡献的机会。

**内容清单**：
- `ch34.ipynb` 第34章 强化学习简介（奖励、回报、状态价值等定义）
- `ch35.ipynb` 第35章 马尔可夫决策过程
- `ch36.ipynb` 第36章 多臂老虎机
- `ch37.ipynb` 第37章 基于价值的方法
- `ch38.ipynb` 第38章 深度Q网络（DQN）
- `ch39.ipynb` 第39章 基于策略的方法
- `ch40.ipynb` 第40章 近端策略优化 PPO

**学习步骤**：
1. 先读 ch34，区分奖励、回报、状态价值、动作价值，完成文档中的定义辨析。
2. 按 ch35 → ch37 → ch38 → ch39 → ch40 顺序理解 MDP、Bellman 方程、时序差分、Q-learning 到策略梯度与 PPO 的演进；ch36 老虎机作为探索-利用的独立专题。
3. 每章至少运行一个 notebook 单元格中的算法，把关键更新公式单独抄到笔记并解释每个符号。
4. 这些笔记尚未同步到 `docs/`，若你整理成 Markdown 并按文档规范补全，可作为 PR 贡献（先看 K33）。

**验收**：能用自己的话解释值迭代与策略迭代的区别、DQN 的经验回放和目标网络作用、PPO 为什么用裁剪目标限制策略更新幅度。

## 知识点 K32｜总复盘：把 26 章串成一张知识地图，并完成结业项目

**目标**：从“按章学完”升级为“能横向比较、能独立实现、能向别人讲清楚”。

**复盘步骤**：
1. 画一张三篇结构图，把每个方法标注到以下维度：监督/无监督/深度学习；生成式/判别式；参数化/非参数化；优化方法（闭式、梯度、EM、采样等）。
2. 针对每篇选 1 组易混方法做对比笔记：如 感知机 vs 逻辑回归 vs SVM；EM/GMM vs MCMC；LDA vs PLSA vs LSA；RNN vs CNN vs Transformer。
3. 检查代码覆盖率：对照 K01 的地图，列出哪些章你亲手跑过并改过代码；至少补齐第 1、4、25 章里你跳过的 notebook 实验。
4. **结业项目（三选一）**：
   - 自编程实现一个仓库里没有独立代码的算法（如朴素贝叶斯分类器或带阻尼 PageRank），并与文档推导逐项对应；
   - 给某一章写一份“新手易错点 + 手算例题”补充笔记；
   - 修正或扩写一章文档（优先第 26 章等待完善内容），走完 K05 的构建验证。
5. 把结业项目整理成一个独立 commit，并在 commit 说明里写清：目标、方法、如何验证正确性、仍未解决的问题。

**验收**：能在 10 分钟内不看资料向别人讲清楚任意 3 个算法的“模型—策略—算法”；结业项目代码或文档可通过本地运行/构建。