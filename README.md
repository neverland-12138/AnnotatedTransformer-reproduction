## 项目简介

本仓库基于哈佛 NLP 的 **Annotated Transformer** 实现与讲解材料，结合个人学习笔记，对 Transformer 的关键模块（注意力、多头注意力、编码器/解码器堆叠、训练与推理、以及机器翻译示例等）进行了复现与标注。

- **原始讲解（英文）**：`http://nlp.seas.harvard.edu/annotated-transformer/`
- **上游仓库 Colab**：`https://colab.research.google.com/github/harvardnlp/annotated-transformer/blob/master/AnnotatedTransformer.ipynb`

![image](https://user-images.githubusercontent.com/35882/166251887-9da909a9-660b-45a9-ae72-0aae89fb38d4.png)

## 复现目标（拿到仓库后你应该能跑通什么）

- **复现 Transformer 主流程与机器翻译示例**：运行 `transformer.ipynb`
- **复现 Transformer + 注意力相关标注/扩展版本**：运行 `transformer_attnres.ipynb`

两份 notebook 的关键依赖与流程高度一致：会用到 `torch/torchtext/torchdata`、`spacy` 分词、以及 `torchtext.datasets.Multi30k`（德英翻译数据集）。

## 目录与关键文件说明

- **`transformer.ipynb`**：Transformer 复现主 notebook（含 Multi30k 德英翻译示例）
- **`transformer_attnres.ipynb`**：在主 notebook 基础上加入注意力相关补充/标注的版本
- **`the_annotated_transformer.py`**：上游风格的 jupytext 同步脚本（便于版本管理/导出）
- **`requirements.txt`**：依赖清单
- **`vocab.pt`**：词表缓存文件（若不存在，notebook 构建词表时会自动生成）

## 环境要求

- **Python**：建议 \(3.9/3.10\)（本仓库在 Python 3.10 上更常见）
- **GPU**：可选。notebook 会自动检测 `cuda`，有 GPU 时会更快；没有 GPU 也能运行但训练耗时更长。

## 安装与运行（Windows / PowerShell）

下面每一步都按“目的 → 设计用意 → 实现作用”说明，并给出对应命令，便于严格复现。

### 1）创建并激活虚拟环境（不需要传 `.venv`）

**目的**：隔离依赖，避免污染系统 Python，保证复现一致性。  
**设计用意**：虚拟环境与操作系统/路径强绑定，不适合打包发送；只需发送源码 + `requirements.txt` 即可重建环境。  
**实现作用**：在项目根目录创建独立环境并进入该环境。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2）安装依赖（优先国内镜像）

**目的**：安装 notebook 运行所需的第三方库（PyTorch、torchtext、spacy 等）。  
**设计用意**：在中国境内网络环境下，优先使用国内 PyPI 镜像提升成功率与速度。  
**实现作用**：根据 `requirements.txt` 一键安装依赖。

```powershell
python -m pip install -U pip
python -m pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

> 重要说明：`requirements.txt` 顶部包含 `--find-links https://download.pytorch.org/whl/torch_stable.html`，并固定了 `torch==1.11.0+cu113`。
>
> - **有 CUDA 11.3 环境**：按默认安装一般可直接使用 GPU。
> - **没有 CUDA / 安装失败**：建议改为安装 CPU 版或与你机器 CUDA 匹配的 PyTorch（不改 notebook 也能运行，只是速度不同）。

### 3）安装 Jupyter 并启动 notebook

**目的**：提供交互式运行环境，逐 cell 复现实验与可视化。  
**实现作用**：启动本地 JupyterLab 并打开两份 notebook。

```powershell
python -m pip install jupyterlab -i https://pypi.tuna.tsinghua.edu.cn/simple
jupyter lab
```

启动后在浏览器中依次打开并运行：
- `transformer.ipynb`（建议先跑这个）
- `transformer_attnres.ipynb`

## 首次运行需要下载的资源（重要）

### 1）spaCy 语言模型（德语/英语）

**目的**：notebook 在 Multi30k 机器翻译示例里使用 `spacy` 做 tokenization，需要 `de_core_news_sm` / `en_core_web_sm`。  
**设计用意**：notebook 内做了“若未安装就自动下载”的兜底，但网络不稳定时可能失败。  
**实现作用**：提前安装可以避免运行到一半卡住。

```powershell
python -m spacy download de_core_news_sm
python -m spacy download en_core_web_sm
```

### 2）Multi30k 数据集下载（torchtext 自动处理）

**目的**：复现机器翻译章节的数据加载、词表构建与训练/评估。  
**设计用意**：notebook 内对 `torchtext` 的 Multi30k 下载地址做了补丁，规避部分源站 SSL 问题。  
**实现作用**：首次执行到 `datasets.Multi30k(...)` 会自动下载并缓存。

> 备注：你会在 notebook 中看到 “Patch torchtext Multi30k URLs …” 的代码块，这是为了解决 `quest.dcs.shef.ac.uk` 的 SSL 问题，属于正常逻辑。

## 如何最小化复现（推荐路线）

### 路线 A：在 Jupyter 中直接复现（推荐）

**目的**：最贴近讲解顺序与可视化输出。  
**实现作用**：打开 notebook 后从上到下执行即可。

- 打开 `transformer.ipynb` → “Run All”
- 打开 `transformer_attnres.ipynb` → “Run All”

> 性能提示：两份 notebook 都有 `RUN_EXAMPLES = True` 开关。若你只想快速验证“能 import、能前向”，可在 notebook 内把它改为 `False` 来跳过部分耗时示例。

##（可选）jupytext / Makefile 工作流

本仓库来自上游的 jupytext 工作流：`the_annotated_transformer.py` 可生成 `.ipynb`，并可导出 html。

**目的**：从脚本生成 notebook 或导出 html。  
**实现作用**：自动构建/执行并产出可分享的文档。

```bash
make notebook
make html
```

> Windows 上若没有 `make`，可以直接执行 `Makefile` 中对应的 `jupytext` / `jupyter nbconvert` 命令。

## 常见问题排查

### 1）`spacy.load(...)` 报错找不到模型

**目的**：补齐 spacy 语言模型依赖。  
**实现作用**：安装德语/英语小模型。

```powershell
python -m spacy download de_core_news_sm
python -m spacy download en_core_web_sm
```

### 2）Multi30k 下载慢/失败

- **现象**：在 `datasets.Multi30k(...)` 附近卡住或报网络/证书错误  
- **解决思路**：
  - 确认 notebook 中 Multi30k URL patch 代码块已执行
  - 必要时切换网络环境/使用代理，或提前手动下载数据放入 torchtext 缓存目录

### 3）PyTorch `+cu113` 安装失败

- **现象**：`pip install -r requirements.txt` 找不到对应 wheel 或与系统不匹配  
- **解决**：改为安装 CPU 版或与你 CUDA 匹配的 PyTorch 版本后，再安装其余依赖（notebook 代码无需修改）。

## 致谢

本项目基于 Harvard NLP 的 Annotated Transformer 讲解与实现，感谢原作者与贡献者的工作。
