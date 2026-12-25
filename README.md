# 本地小模型聊天 · Qwen2.5-0.5B（浏览器端）

一个纯静态网页，在浏览器里直接跑最小的中文 Qwen 指令模型，无需后端、无需 API Key。

## 模型

- **Qwen2.5-0.5B-Instruct**（4bit 量化，MLC 格式：`Qwen2.5-0.5B-Instruct-q4f16_1-MLC`）
- 权重约 278MB，首次打开从 Hugging Face CDN 下载，之后缓存到浏览器 IndexedDB。
- 运行时：[WebLLM](https://github.com/mlc-ai/web-llm)（MLC / WebGPU，无 WebGPU 时回退 WASM CPU）。

## 能不能没有 GPU？

**可以打开，但分两种情况：**

- 有 **WebGPU**（Chrome / Edge 较新版本、带独显或 Apple Silicon）：GPU 加速，回复流畅。
- **没有 WebGPU / 纯 CPU**：自动回退到 WASM 多线程 CPU 推理，模型仍能加载和生成，但速度大约只有每秒 1 个词元，长回答会明显卡顿；手机浏览器纯 CPU 基本不可用。

页面打开时会自动检测 `navigator.gpu` 并在顶部提示当前运行后端。

## 本地预览

```bash
# 任意静态服务器均可，例如：
npx serve qwen-web-chat
# 或
python3 -m http.server 8080 --directory qwen-web-chat
```

然后访问 `http://localhost:8080`。

## 部署到 GitHub Pages

本仓库 Pages 从 `gh-pages` 分支根目录（`/`）发布。`main` 为开发分支，更新后把内容同步到
`gh-pages` 分支推送即可触发重新构建；页面地址为 `https://<用户名>.github.io/<仓库名>/`。

## 说明与局限

- 0.5B 属于端侧玩具档模型：中文日常问答、简单故事可以应对，复杂推理、长文写作能力有限。
- 推理全程在本机完成，对话内容不会发送到本页面的服务器；模型权重下载来自 Hugging Face CDN。
- 模型许可以 Qwen2.5 原始许可为准（Apache-2.0）。
