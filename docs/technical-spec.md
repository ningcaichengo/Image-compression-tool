# 图像压缩工具技术方案文档

## 项目概述

基于 MVP PRD 需求，开发一个**纯前端 JPEG 图片压缩工具**，保护用户隐私，提升日常工作流效率。

## 技术架构设计

### 核心技术选型

**主技术栈：Vanilla JavaScript + Canvas API**

**选型理由：**
- ✅ **零依赖** - 无需框架，快速开发部署
- ✅ **纯前端** - 满足隐私要求，无服务器复杂度
- ✅ **原生支持** - Canvas API 直接支持 JPEG 压缩
- ✅ **兼容性好** - 现代浏览器全面支持

### 系统架构图

```
用户操作层
    ↓
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   拖拽上传模块    │ -> │   图片压缩引擎    │ -> │   下载管理模块    │
│  File API       │    │  Canvas API     │    │  Blob API       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
    ↓                       ↓                       ↓
文件验证              实时压缩预览            批量下载处理
```

## 核心技术实现

### 1. 拖拽上传系统

**技术方案：**
- 使用 HTML5 File API 的 `dragover` 和 `drop` 事件
- 文件类型过滤：`file.type === 'image/jpeg'`
- 视觉反馈：CSS 状态切换

**核心代码逻辑：**
```javascript
dropZone.addEventListener('dragover', (e) => {
    e.preventDefault()
    dropZone.classList.add('drag-active')
})

dropZone.addEventListener('drop', (e) => {
    e.preventDefault()
    const files = [...e.dataTransfer.files].filter(f => f.type === 'image/jpeg')
    processFiles(files)
})
```

### 2. 图片压缩引擎

**技术方案：**
- 使用 `FileReader` 读取图片文件
- 通过 `Image` 对象加载图片
- 在 `Canvas` 上绘制图片
- 使用 `canvas.toBlob()` 进行 JPEG 压缩

**压缩流程：**
```javascript
function compressImage(file, quality) {
    return new Promise((resolve) => {
        const img = new Image()
        img.onload = () => {
            const canvas = document.createElement('canvas')
            const ctx = canvas.getContext('2d')
            
            canvas.width = img.width
            canvas.height = img.height
            ctx.drawImage(img, 0, 0)
            
            canvas.toBlob(resolve, 'image/jpeg', quality / 100)
        }
        img.src = URL.createObjectURL(file)
    })
}
```

### 3. 实时预览控制

**技术方案：**
- HTML Range Input 作为质量滑块
- `oninput` 事件监听滑块变化
- 防抖处理避免频繁计算
- 实时显示压缩后文件大小

**实时更新逻辑：**
```javascript
qualitySlider.oninput = debounce(async (e) => {
    const quality = e.target.value
    const compressedBlob = await compressImage(currentFile, quality)
    updatePreview(compressedBlob.size)
}, 100)
```

### 4. 文件下载系统

**技术方案：**
- 使用 `URL.createObjectURL()` 创建下载链接
- 动态创建 `<a>` 元素触发下载
- 文件名处理：添加 `-min` 后缀
- 支持批量下载

**下载实现：**
```javascript
function downloadFile(blob, originalName) {
    const link = document.createElement('a')
    link.href = URL.createObjectURL(blob)
    link.download = originalName.replace(/\.jpg$/i, '-min.jpg')
    link.click()
    URL.revokeObjectURL(link.href)
}
```

## MVP 功能分解

### Phase 1: 基础架构 (Day 1)
- [ ] 创建 HTML 结构和 CSS 样式
- [ ] 实现拖拽区域布局
- [ ] 基础文件选择功能
- [ ] 文件类型验证

### Phase 2: 压缩核心 (Day 2)
- [ ] 集成 Canvas 图片渲染
- [ ] 实现 JPEG 压缩功能
- [ ] 质量参数控制
- [ ] 基础预览显示

### Phase 3: 交互优化 (Day 3)
- [ ] 质量滑块组件
- [ ] 实时预览更新
- [ ] 文件大小显示
- [ ] 用户体验优化

### Phase 4: 完善发布 (Day 4)
- [ ] 批量处理功能
- [ ] 错误处理机制
- [ ] 性能优化
- [ ] 最终测试验证

## 验收标准对照表

| PRD 需求 | 技术实现 | 验收标准 |
|----------|----------|----------|
| 拖拽区域要明确 | CSS 边界设计 + 状态提示 | 区域清晰，拖拽时有视觉反馈 |
| 滑块拖动时预览体积立刻变化 | oninput 事件 + 防抖处理 | 拖动时数字实时更新（<200ms） |
| 下载文件名添加-min后缀 | 文件名字符串处理 | `photo.jpg` → `photo-min.jpg` |
| 纯前端实现 | 无任何网络请求代码 | 开发者工具网络面板无请求 |

## 性能考虑

### 内存管理
- 处理大图片时限制 Canvas 尺寸
- 及时释放 `URL.createObjectURL` 资源
- 使用 `requestIdleCallback` 处理批量任务

### 用户体验
- 添加压缩进度指示器
- 大文件处理时显示加载状态
- 使用 Web Workers 避免 UI 阻塞（可选）

### 错误处理
- 文件格式错误提示
- 文件过大警告
- 浏览器兼容性检查

## 部署方案

### 文件结构
```
/
├── index.html          # 主应用文件（包含 CSS、JS）
├── docs/
│   ├── mvp-prd.md      # 产品需求
│   └── technical-spec.md # 本技术文档
└── CLAUDE.md           # 开发指导
```

### 开发环境
```bash
# 本地开发服务器
python -m http.server 8000
# 或
npx serve .
```

### 生产部署
- **静态托管**：GitHub Pages、Netlify、Vercel
- **CDN 加速**：Cloudflare、阿里云
- **域名配置**：支持 HTTPS 确保安全

## 技术风险评估

| 风险项 | 概率 | 影响 | 缓解措施 |
|--------|------|------|----------|
| Canvas API 兼容性 | 低 | 高 | 添加 polyfill 或降级方案 |
| 大文件内存溢出 | 中 | 高 | 文件大小限制 + 压缩处理 |
| 批量处理性能 | 中 | 中 | 异步队列 + 进度提示 |

## 后续扩展规划

### V2.0 功能
- 支持 PNG、WebP 格式
- 批量压缩队列管理
- 压缩预设模板

### V3.0 功能
- 图片尺寸调整
- 水印添加功能
- 压缩历史记录

---

**文档版本：** V1.0  
**创建日期：** 2025-09-10  
**维护人员：** 开发团队