# Prompt Generator v1

AI 绘图提示词生成器 — 输入简单描述，一键生成高质量 Midjourney / Stable Diffusion / DALL·E 提示词。

## 功能

- 输入想法描述 → 自动生成三段提示词（中文 / English / Negative）
- 5 种风格可选：高级感 · 科幻 · 极简 · 国风 · 赛博朋克
- 支持 DeepSeek 和 OpenAI 两种 API
- 每段提示词一键复制
- API Key 仅保存在本地浏览器
- Ctrl + Enter 快捷键生成

## 部署到 Vercel

### 方式一：Web 上传

1. 打开 [vercel.com/new](https://vercel.com/new)
2. 导入此项目文件夹
3. 无需任何配置，直接 Deploy

### 方式二：CLI

```bash
npm i -g vercel
cd prompt-generator-v1
vercel
```

### 方式三：Drag & Drop

直接将 `index.html` 拖入 [vercel.com/new](https://vercel.com/new) 即可。

## 本地使用

直接用浏览器打开 `index.html`，无需任何构建工具。

## 技术栈

- 纯 HTML/CSS/JS，零依赖
- 调用 DeepSeek / OpenAI Chat Completions API
- 静态部署，无后端

## MVP 版本

v1 · 2026-06
