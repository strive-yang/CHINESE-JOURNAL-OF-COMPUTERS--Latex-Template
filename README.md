# 计算机学报 LaTeX 模板

本仓库为《计算机学报》（Chinese Journal of Computers）的 LaTeX 投稿模板，适用于 Overleaf 和 LoongTeX 等在线 LaTeX 平台，也可在本地 TeX 环境中使用。基于项目[CHINESE-JOURNAL-OF-COMPUTERS--Overleaf-Latex-Templat](https://github.com/DaozeTang/CHINESE-JOURNAL-OF-COMPUTERS--Overleaf-Latex-Template)进行的调整

## 项目简介

《计算机学报》是中国计算机学会会刊，本模板严格遵循其官方排版规范，包含：

- **文档结构**：中英文标题、摘要、关键词、正文、参考文献、附录、作者简介等
- **排版格式**：符合学报要求的字体、字号、页眉页脚、图表样式
- **参考文献**：采用 GB/T 7714-2015 标准（`gbt7714-numerical.bst`）
- **中文支持**：基于 CTeX 宏包，支持 UTF-8 编码

## 项目结构

```
.
├── main.tex              # 主文档入口
├── CjC.cls               # 计算机学报文档类
├── gbt7714-numerical.bst  # 参考文献样式
├── sections/              # 章节内容
│   ├── 01-introduce.tex
│   ├── 02-background.tex
│   └── 03-methodology.tex
├── style/                 # 样式与宏包
│   ├── ctex.sty           # 中文支持
│   ├── gbt7714.sty        # 参考文献格式
│   ├── captionhack.sty
│   └── picins.sty
├── bib/                   # 参考文献
│   └── ref.bib
└── figures/               # 图片资源
    └── CJC1.pdf
```

## 编译要求

- **编译器**：建议使用 **XeLaTeX** 或 **LuaLaTeX**（中文排版需要）
- **主文档**：`main.tex`
- **编码**：UTF-8

## 如何导入 Overleaf

### 方法一：上传 ZIP 压缩包

1. 将整个项目文件夹打包为 `.zip` 文件（确保 `main.tex` 在压缩包根目录或顶层）
2. 登录 [Overleaf](https://www.overleaf.com/)
3. 点击 **New Project** → **Upload Project**
4. 选择或拖拽 `.zip` 文件上传
5. 上传完成后，在项目设置中：
   - **Menu** → **Compiler** → 选择 **XeLaTeX** 或 **LuaLaTeX**
   - **Menu** → **Main document** → 确认主文档为 `main.tex`
6. 点击 **Recompile** 编译

### 注意事项

- 压缩包内可编辑内容不超过 7 MB
- 单次上传最多 180 个文件
- 若压缩包内所有文件都在一个顶层文件夹中，建议将文件移出，使 `main.tex` 位于项目根目录
- 默认编译器为 pdfLaTeX，**必须改为 XeLaTeX 或 LuaLaTeX** 才能正确编译中文

## 如何导入 LoongTeX

[LoongTeX](https://www.loongtex.com/)（龙文）是国产 LaTeX 在线协作平台，支持中文论文写作与协作。

### 上传步骤

1. 将整个项目文件夹打包为 `.zip` 文件
2. 登录 [LoongTeX](https://www.loongtex.com/)
3. 在项目管理页面点击 **新建项目**
4. 在弹窗中选择 **上传项目** → **导入文件**
5. 拖拽或选择 `.zip` 文件上传
6. 上传完成后，平台会自动解压并创建项目
7. **重要**：若模板需要 XeLaTeX 或 LuaLaTeX，请在项目设置中切换 LaTeX 编译器

### 上传限制

- **免费用户**：最大 7 MB
- **订阅用户**：最大 70 MB

### LoongTeX 特点

- 免配置云端写作，无需本地安装 TeX 环境
- 支持异步协作与版本管理
- 内置 AI 助手，可辅助修改与润色
- 国内访问稳定，价格较 Overleaf 更友好

## 本地编译

若在本地使用 TeX Live 或 MiKTeX：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

或使用 `latexmk`：

```bash
latexmk -xelatex main.tex
```

## 使用说明

1. 编辑 `main.tex` 中的标题、作者、单位、摘要、关键词等信息
2. 在 `sections/` 目录下编写各章节内容
3. 在 `bib/ref.bib` 中管理参考文献
4. 将图片放入 `figures/` 目录，并在正文中引用

## 参考文献

模板使用 GB/T 7714-2015 顺序编码制，引用方式示例：

```latex
引用单篇文献~\cite{key}
引用多篇文献~\cite{key1,key2,key3}
```

本模板仅供学术投稿使用，请遵守《计算机学报》的投稿规范与版权要求。

## 相关链接

- [计算机学报官网](http://cjc.ict.ac.cn/)
- [Overleaf 文档](https://www.overleaf.com/learn)
- [LoongTeX 帮助中心](https://www.loongtex.com/help)
