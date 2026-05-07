# README1：仅用 `transformer_attnres.ipynb` 与 `requirements.txt` 复现实验

本文档说明：当你**只**拥有这两个文件时，如何在本地或云服务器上安装环境、启动 Jupyter，并**自上而下完整运行** `transformer_attnres.ipynb`。

- `transformer_attnres.ipynb`：自包含实现（含 Multi30k 数据管线、`train_worker` 等），**不依赖**同仓库中的 `the_annotated_transformer.py`。
- `requirements.txt`：声明 Python 依赖与国内/官方镜像配置，用于一键安装。

---

## 1. 建议目录布局

**目的**：让 Jupyter 的工作目录与依赖文件路径清晰，避免相对路径混乱。  
**用意**：notebook 内数据默认缓存在当前工作目录下的 `.data` 等位置。  
**实现作用**：将两个文件放在**同一空目录**中，例如：

```text
my_run/
  transformer_attnres.ipynb
  requirements.txt
```

后续所有终端命令均在该目录的父级或该目录内执行（见下文）。

---

## 2. 环境：Python 与虚拟环境

**目的**：隔离依赖，避免与系统 Python 冲突。  
**用意**：云服务器与本地共用同一套 `requirements.txt` 即可复现。  
**实现作用**：使用 Python **3.9 或 3.10**（与本仓库及旧版 PyTorch/torchtext 组合更匹配）。

### Linux / macOS

```bash
cd my_run
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

### Windows（PowerShell）

```powershell
cd my_run
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
python -m pip install -r requirements.txt
```

`requirements.txt` 已配置清华 PyPI 与 PyTorch 轮子镜像（及官方回退）；若你在**境外网络**，可将文件内 `--index-url` 改为 `https://pypi.org/simple` 或安装时用 `pip install -r requirements.txt -i https://pypi.org/simple` 覆盖。

---

## 3. PyTorch 与 CUDA（必读）

**目的**：避免安装了无法在目标机器上运行的 `torch` 轮子。  
**用意**：当前 `requirements.txt` 固定为 **`torch==1.11.0+cu113`**（CUDA 11.3 构建）。  
**实现作用**：

- **云 GPU 且 CUDA 与 11.3 兼容**：按文件直接安装通常可用 GPU。
- **仅 CPU 或 CUDA 版本不匹配**：需自行改 `requirements.txt` 中 `torch` 一行（及必要时 `torchtext`/`torchdata` 版本），改为你机器对应的 [PyTorch 官方安装说明](https://pytorch.org/get-started/locally/) 中的组合，再执行 `pip install -r requirements.txt`。Notebook 内已按 `torch.cuda.is_available()` 分支处理设备，一般**无需改 notebook**即可在 CPU 上跑通，但训练会更慢。

---

## 4. Jupyter：启动并打开 notebook

**目的**：在浏览器中交互执行全部单元格。  
**用意**：`requirements.txt` 已包含 `jupyterlab`、`ipykernel`、`ipython`，安装后即可启动。  
**实现作用**：

```bash
cd my_run   # 与两个文件所在目录一致
source .venv/bin/activate   # Windows 则使用 .\.venv\Scripts\Activate.ps1
jupyter lab
```

在 JupyterLab 中打开 `transformer_attnres.ipynb`，按顺序执行；或使用 **Run All** 做完整复现。

---

## 5. 首次完整跑通时会发生什么

**目的**：预知下载与耗时，避免误以为卡死。  
**用意**：实验依赖外部数据与模型，首次运行必然联网。  
**实现作用**：

1. **spaCy 德语/英语模型**  
   notebook 在加载分词器时会检测 `de_core_news_sm` / `en_core_web_sm`，缺失时会尝试自动下载。若服务器无外网或失败，请在激活虚拟环境后**手动执行**：

   ```bash
   python -m spacy download de_core_news_sm
   python -m spacy download en_core_web_sm
   ```

2. **Multi30k 数据集**  
   执行到 `datasets.Multi30k` 相关单元格时，会从 notebook 内已 patch 的 URL 下载压缩包，并缓存在工作目录下的 **`.data`**（体积与网络有关，请预留磁盘空间）。

3. **词表与检查点**  
   若生成 `vocab.pt` 等文件，会出现在当前工作目录；再次运行可加快跳过部分构建（若逻辑允许）。

4. **配图 `images/ModalNet-21.png`**  
   仅影响 Markdown 中插图是否显示；**不影响**代码执行。若需要插图，可自行建立 `images` 目录并放入对应文件；没有则可忽略裂图。

---

## 6. 完整跑 notebook 的推荐操作顺序

**目的**：保证依赖与数据按代码假设就绪。  
**用意**：减少「跑到一半再补装」的打断。  
**实现作用**：

1. 完成第 2～4 节：虚拟环境 + `pip install -r requirements.txt` + 启动 JupyterLab。  
2. （可选）预先安装 spaCy 两个模型（第 5.1 节）。  
3. 打开 `transformer_attnres.ipynb`，**从上到下**运行；或 **Run All**。  
4. 若仅想快速验证框架、跳过后段耗时可视化/训练，可在 notebook 前部将 **`RUN_EXAMPLES = True`** 改为 **`False`** 再运行（调试用途；**完整复现实验**应保持 `True`）。

---

## 7. 常见问题

**`torch==1.11.0+cu113` 安装失败**  
检查 Python 版本与平台是否有对应 wheel；必要时改为 CPU 版 `torch` 并重新安装依赖。

**无显示器 / 远程服务器**  
使用 Jupyter 的浏览器访问即可；涉及 `matplotlib` 的单元格通常仍可保存图像并在 notebook 内显示。

**分布式 / 多 GPU**  
notebook 内含分布式相关逻辑；单机单卡或 CPU 时按代码分支仍可运行。若某段强制要求 CUDA，需按报错提示在 GPU 环境执行或调整对应单元格。

---

## 8. 文件清单小结

| 你传输的文件           | 作用 |
|------------------------|------|
| `requirements.txt`     | 安装全部声明的 Python 包（含 Jupyter、PyTorch 栈、spacy 等） |
| `transformer_attnres.ipynb` | 唯一源码与实验入口，完整运行即复现 notebook 内实验流程 |

除上述两文件外，**不必**上传虚拟环境、`.data` 缓存或 `vocab.pt`；后两者可在首次成功运行后自动生成（或自行备份以节省重复下载时间）。
