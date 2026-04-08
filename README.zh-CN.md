# PDF 繁体转简体保版式工具包

[English README](README.md)

这个仓库打包了一套经过实战验证的 PDF 处理流程，用来把繁体中文 PDF 转成简体中文，同时尽量保住页面尺寸、图片、可选中文字层和整体版式。

## 仓库内容

- `pdfs/CZ_original_traditional.pdf`：原始繁体 PDF
- `pdfs/CZ_simplified_preserved_layout.pdf`：转换后的简体 PDF，保留了原始版式，并替换了封面
- `cover/replacement_cover.png`：最终封面替换时使用的封面图
- `skill/`：可直接复用的 Codex skill，包含脚本、参考说明和调用元数据

## skill 里有什么

`skill/` 目录中包含：

- `SKILL.md`：触发方式和工作流说明
- `scripts/install_deps.sh`：创建本地虚拟环境并安装依赖
- `scripts/convert_pdf_t2s_preserve_layout.py`：把带文字层的 PDF 从繁体转成简体，同时尽量保住版式
- `scripts/replace_pdf_cover.py`：在不打乱其余页面的前提下替换图片型封面
- `scripts/extract_ttc_font.py`：从 `Songti.ttc` 这类字体集合中提取可用字重
- `references/workflow.md`：故障排查和验证步骤

## 快速开始

```bash
cd skill
./scripts/install_deps.sh
source .venv/bin/activate

python scripts/convert_pdf_t2s_preserve_layout.py \
  ../pdfs/CZ_original_traditional.pdf \
  ../pdfs/CZ_simplified_preserved_layout_regenerated.pdf \
  --font-style light
```

如果封面页本身是整页图片，可以单独替换：

```bash
python scripts/replace_pdf_cover.py \
  ../pdfs/CZ_simplified_preserved_layout_regenerated.pdf \
  ../pdfs/CZ_simplified_preserved_layout_with_new_cover.pdf \
  ../cover/replacement_cover.png
```

## 作为 Codex skill 安装

把 `skill/` 目录复制到你的 Codex skills 目录里，并保持目录名为 `pdf-trad-to-simp-preserve-layout`。

示例：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skill "${CODEX_HOME:-$HOME/.codex}/skills/pdf-trad-to-simp-preserve-layout"
```

## 许可说明

本仓库中的代码和文档采用 MIT License。

仓库内附带的 PDF 文件和封面图片，基于上传者声明的授权进行分发；除非你自己也拥有相应权利，否则它们并不会自动按照 MIT 重新授权。
