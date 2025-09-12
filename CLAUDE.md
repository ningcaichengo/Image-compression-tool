# CLAUDE.md

此文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 项目概述

这是一个**纯前端 JPEG 图片压缩工具**，核心目标是保护用户隐私，提升日常工作流效率。所有图片处理均在浏览器本地完成，不向服务器上传任何数据。

## MVP 功能范围

基于 docs/mvp-prd.md，第一版只实现这些核心功能：

1. **拖拽上传**：支持多张 JPEG 图片拖拽上传
2. **质量控制**：提供质量滑块 (0-100)，实时预览压缩后体积
3. **文件下载**：点击下载按钮，保存压缩后图片（文件名添加 -min 后缀）

## 技术架构

**选择 Vanilla JavaScript + Canvas API**，理由：
- ✅ 纯前端实现，满足隐私要求
- ✅ 零依赖，快速开发和部署
- ✅ Canvas API 原生支持 JPEG 压缩
- ✅ 现代浏览器兼容性好

### 核心技术栈
- **HTML5 File API** - 拖拽文件上传
- **Canvas API** - 图片压缩处理
- **Blob API** - 文件生成和下载
- **原生 JavaScript** - 界面交互逻辑
- **CSS3** - 界面样式和动效

## 项目结构

```
/
├── index.html          # 主页面
├── style.css           # 样式文件
├── script.js           # 核心逻辑
└── docs/
    └── mvp-prd.md      # 产品需求文档
```

## 开发命令

由于是纯前端项目，无需复杂构建工具：

```bash
# 本地开发（推荐）
python -m http.server 8000
# 或
npx serve .

# 直接打开（简单测试）
open index.html
```

## 核心实现要点

### 1. 拖拽上传
- 使用 `dragover` 和 `drop` 事件
- 过滤只接受 JPEG 格式文件
- 拖拽区域要有明确的视觉提示

### 2. 实时压缩预览
- 使用 `canvas.toBlob(callback, 'image/jpeg', quality)` 
- 质量参数范围：0.0-1.0 对应滑块 0-100
- 滑块拖动时立刻更新体积显示

### 3. 文件下载
- 使用 `URL.createObjectURL()` 生成下载链接
- 文件名格式：`原文件名-min.jpg`
- 支持批量下载多个文件

## 验收标准

- [x] 拖拽区域有明确视觉反馈
- [x] 滑块拖动时预览体积数字立刻变化  
- [x] 下载文件名自动添加 -min 后缀
- [x] 整个过程无任何数据上传到服务器

## 开发约束

- **隐私优先**：所有图片数据仅在浏览器本地处理
- **格式限制**：MVP 版本仅支持 JPEG 格式
- **简化优先**：避免过度工程化，专注核心功能
- **即时可用**：单文件部署，无复杂依赖

## 性能考虑

- 使用 Web Workers 处理大图片避免 UI 阻塞
- 实现图片尺寸限制防止内存溢出  
- 批量处理时显示进度反馈

## 数据分析与监控

项目集成了完整的用户行为分析系统：

### Google Analytics (GA4)
- **测量ID**: `G-QSRQHLT7CB`
- **功能**: 网站访问统计、用户流量分析、页面性能监控
- **隐私**: 符合GDPR要求，仅收集匿名统计数据

### Microsoft Clarity
- **项目ID**: `t9n641d31c`  
- **功能**: 用户行为热图、会话录制、点击路径分析
- **优势**: 免费提供深度用户体验洞察

### 部署信息
- **仓库**: https://github.com/ningcaichengo/Image-compression-tool
- **在线访问**: https://ningcaichengo.github.io/Image-compression-tool/
- **部署方式**: GitHub Pages 自动部署