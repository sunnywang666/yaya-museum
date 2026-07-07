# yaya-museum

「芽芽的记忆种子博物馆」:面向儿童的单页 HTML 互动展示(种子科普展柜 + 植物写真集 + 内嵌百度 AI 智能体对话)。个人小作品,已归档完结。

## 技术栈

纯前端单文件:HTML + 内联 CSS + 原生 JS,无框架无构建无依赖。唯一外部脚本是百度 AGI 的 EmbedLiteSDK(appId/code 硬编码在源码中)。

## 常用命令

没有。浏览器直接打开 `index.html` 即可预览。

## 目录导览

- `index.html` — 唯一源码文件,结构/样式/逻辑全在里面(远端 2026 年由 `Untitled-5 (7).html` 重命名而来)
- `芽芽的种子博物馆.png` — 全屏背景图
- 其余 PNG — 写真集图片;`forest_giant.png`、`bamboo_path.png` 存在但未被代码引用

## 架构要点

- 单文件三段式:style 全部样式 / body 背景层 + 底部两按钮 + 三个默认隐藏的全屏面板(展柜/写真集/大图预览) / script 驱动交互
- 数据驱动:`seedsData`(20 条种子科普)与 `galleryData`(8 条写真)两个 JS 数组,由 buildSeedList() / buildGallery() 动态生成 DOM;改内容只改数组
- 面板切换直接改 style.display,无路由无状态库
- AI 对话由 EmbedLiteSDK 注入,独立于页面主逻辑

## 约定与雷区

- **galleryData 标题与图片文件名是错位的**(如「夕阳牡丹」指向 colorful_tulips.png、「新芽破土」指向 sunset_peony.png)——不要当笔误"修正",改动前先向项目主确认原意
- 页面 overflow:hidden 锁全屏,按桌面全屏视口设计
- 百度 SDK 的 appId/code 明文硬编码在源码里
