# cyun-scientific-agent-skills

面向科学计算与跨学科科研场景的 Agent Skills 归档仓库，共收录 11 个技能目录，覆盖时间序列学习、生物信息与单细胞数据、天文与脑影像数据格式、非线性降维、物理量纲与不确定度传播、科学阵列存储、学术模板与假设推演等能力，兼容 Antigravity、Claude Code、Codex、Cursor 及 `npx skills`。

---

## 包含的 Skill 列表（共 11 个）

| Skill 名称 | 路径 | 核心功能简介 |
| :--- | :--- | :--- |
| `aeon` | `skills/aeon` | 时间序列机器学习（分类、回归、聚类、预测、异常检测等） |
| `anndata` | `skills/anndata` | 单细胞分析注释矩阵（`.h5ad` / Zarr）与 scverse 生态处理 |
| `astropy` | `skills/astropy` | 天文与天体物理核心 Python 工作流（单位量纲、坐标变换、FITS 读写等） |
| `bids` | `skills/bids` | 脑影像数据结构（BIDS）数据集的组织、查询、校验与转换 |
| `biopython` | `skills/biopython` | 生物序列处理、FASTA/GenBank/PDB 解析、系统发育与 NCBI/PubMed 接口调用 |
| `transformers` | `skills/transformers` | Hugging Face Transformers 模型加载、Pipeline 推理、文本生成与 Trainer 微调 |
| `umap-learn` | `skills/umap-learn` | UMAP 非线性降维、2D/3D 嵌入可视化与聚类预处理 |
| `uncertainty-and-units` | `skills/uncertainty-and-units` | 基于 `pint` 与 `uncertainties` 的物理量纲跟踪与测量不确定度传播计算 |
| `venue-templates` | `skills/venue-templates` | 面向不同期刊、会议论文、学术海报与基金申报书的格式模板与排版规范 |
| `what-if-oracle` | `skills/what-if-oracle` | 面向科研规划、实验应急预案与项目决策的结构化 What-If 假设推演分析 |
| `zarr-python` | `skills/zarr-python` | 基于 Zarr-Python 3 的分块多维科学数组存储、分片编解码及 Dask/Xarray 集成 |

---

## 快速安装与使用

### 1. 使用 `npx skills` 安装
```bash
npx skills add chan-yuu/cyun-scientific-agent-skills
```

### 2. 作为项目 Workspace 技能使用
```bash
mkdir -p /path/to/your/project/.agents/skills
cp -r skills/<skill-name> /path/to/your/project/.agents/skills/
```

### 3. 全局挂载至 Antigravity
```bash
mkdir -p ~/.gemini/config/skills
for s in skills/*; do
  ln -s "$(pwd)/$s" ~/.gemini/config/skills/$(basename "$s")
done
```
