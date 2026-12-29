# 组件与许可说明

[返回项目首页](../README.md)

嘉翻译 V1.1 包含第三方模型、运行环境和库。各组件适用各自的许可条款。下表用于定位随包说明及上游项目。

| 组件 | 用途 | 说明 |
| --- | --- | --- |
| Qwen3 1.7B | 本地翻译 | [模型主页](https://huggingface.co/Qwen/Qwen3-1.7B) · app/runtime/Qwen-LICENSE.txt |
| llama.cpp、LLVM OpenMP | 本地推理 | app/runtime/llama-LICENSE.txt、LICENSE-LLVM-OpenMP |
| Node.js、WebView2 | 本地服务与桌面界面 | app/runtime/Node-LICENSE.txt、WebView2-LICENSE.txt |
| Python | PDF 排版环境 | app/build/pdfenv/LICENSE.txt |
| PyMuPDF 1.26.7 | PDF 解析和生成 | [对应版本源码](https://github.com/pymupdf/PyMuPDF/tree/1.26.7) · 安装元数据列出 AGPL 3.0 或 Artifex 商业许可 |
| PDF.js、Lucide、字体 | 文档预览与界面 | app/build/site 下的 pdfjs-dist-LICENSE.txt、lucide-LICENSE.txt 和 standard_fonts 目录 |

CUDA 加速组件可在软件内按需下载。下载来自 llama.cpp 的相应版本发布页，使用前会进行校验。

界面背景、动画、图标和其他素材的权利归各自权利人所有。本页没有为这些素材或整个程序额外授予统一的开源许可。
