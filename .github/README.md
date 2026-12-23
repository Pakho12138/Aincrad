<div align="center">

# AINCRAD

**愿此行，终抵群星**

爱自己，是终生浪漫的开始。  
*To love oneself is the beginning of a life long romance.*

Pakho 的个人博客站点，基于 VuePress 构建与定制。

**[🌐 在线访问：aincrad.pages.dev](https://aincrad.pages.dev/)**

![VuePress](https://img.shields.io/badge/VuePress-1.9.7-3eaf7c?style=flat-square&logo=vue.js&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-reco%201.6.17-42b983?style=flat-square)
![Vue](https://img.shields.io/badge/Vue-2.x-35495e?style=flat-square&logo=vue.js&logoColor=4fc08d)

<img src="assets/home-hero.webp" width="720" alt="AINCRAD 首页封面">

</div>

## ✨ 特性

- **全屏封面首页** —— 背景图轮播与视频背景，配一句自己喜欢的话开场
- **卡片流排版** —— 图文交错布局，封面、摘要、分类与标签一目了然
- **完整的博客导航** —— 主页、分类、标签、日志（时间线）、文档、社交账号，另带站内搜索
- **深浅色模式** —— 顶栏一键切换，记住上次的选择
- **氛围感拉满** —— 樱花飘落、看板娘、背景音乐、鼠标特效、丝带动画
- **舒服的阅读体验** —— 右侧页面目录、阅读进度条、代码块一键复制、图片懒加载、回到顶部

## 🖼️ 界面预览

### 列表页

<div align="center">
  <img src="assets/list-page.webp" width="640" alt="列表页">
</div>

### 首页推荐区

<div align="center">
  <img src="assets/home-featured.webp" width="640" alt="首页推荐区">
</div>

### 阅读页

<div align="center">
  <img src="assets/reading-page.webp" width="640" alt="阅读页">
</div>

## 🛠️ 技术栈

| 部分 | 技术 |
| --- | --- |
| 静态站点生成 | VuePress 1.9.7 |
| 主题 | vuepress-theme-reco 1.6.17（在 `.vuepress/theme` 内有定制） |
| 插件 | 背景音乐、看板娘、樱花、鼠标特效、阅读进度、回到顶部、图片懒加载、复制版权等 |
| 媒体 | Swiper 轮播、xgplayer（HLS 视频背景） |
| 部署 | Cloudflare Pages（推送到 `master` 自动构建部署） |

## 🚀 本地运行

```bash
# 安装依赖
npm install

# 本地开发（自动打开浏览器）
npm run dev

# 构建静态文件到 dist/
npm run build
```

线上站点由 Cloudflare Pages 托管，推送到 `master` 分支后自动构建部署：[aincrad.pages.dev](https://aincrad.pages.dev/)

## 📂 项目结构

```text
Aincrad/
├── .github/
│   ├── README.md        # 本文件：仅供 GitHub 仓库页展示
│   ├── assets/          # README 展示图
│   └── workflows/       # GitHub Actions 工作流
├── .vuepress/
│   ├── config.js        # 站点配置（标题、导航、插件、封面图等）
│   ├── config/          # 导航、侧边栏、友链、插件配置
│   ├── theme/           # 主题定制
│   └── public/          # 静态资源（图片、模型等）
├── blogs/               # 内容目录（Markdown）
├── docs/                # 文档类内容（如 CssWorld）
├── plugins/             # 本地插件
├── README.md            # ⚠️ VuePress 首页配置（frontmatter），不是说明文档，勿覆盖
├── deploy.sh            # 部署脚本
└── package.json
```

> **维护提示**：根目录的 `README.md` 是 VuePress 的首页文件，里面的 frontmatter 决定了封面标题、背景图/视频等首页表现，**不要**把它当作普通 README 改写。本展示页放在 `.github/README.md`，GitHub 会优先展示它，且不参与博客构建，两边互不影响。

## 👤 作者

**Pakho**

- GitHub：[@Pakho12138](https://github.com/Pakho12138)

<div align="center">

*开发一款看着开心、用着顺手的博客站点。*

</div>
