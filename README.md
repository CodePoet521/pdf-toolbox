# PDF 万能工具箱

一个轻量、好看的纯前端 PDF 工具箱，灵感来自 [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)。所有处理都在浏览器本地完成，文件不会上传到任何服务器。

## 功能

| 功能 | 说明 | 状态 |
|------|------|------|
| **合并 PDF** | 将多个 PDF 文件合并为一个 | 可用 |
| **压缩 PDF** | 通过流优化减小文件体积 | 可用 |
| **添加水印** | 为每一页添加斜 45 度半透明水印 | 可用 |
| **转为图片** | PDF 页面转为图片导出 | 规划中 |

## 技术栈

- 纯 HTML / CSS / JavaScript，单文件，零依赖（除 CDN 引入的 pdf-lib）
- [pdf-lib](https://pdf-lib.js.org/) — 纯 JS 的 PDF 读写库，无需后端
- 暗黑风格 UI，支持中英文切换

## 使用方式

1. 直接在浏览器中打开 `index.html`
2. 拖拽或点击上传 PDF 文件
3. 点击对应功能按钮即可处理并自动下载结果

不需要安装任何东西，不需要 Node.js，不需要 Python，打开就能用。

## 局限性

- 「转图片」功能需要 WebAssembly 渲染引擎（如 pdf.js + canvas），纯单文件方案暂未集成。完整版请参考 [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)
- 压缩效果取决于原始 PDF 结构，对已优化的文件改善有限
- 不支持加密 / 受密码保护的 PDF

## 致谢

- [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) — 功能最全的自托管 PDF 工具
- [pdf-lib](https://pdf-lib.js.org/) — 纯 JavaScript PDF 库

## License

MIT
