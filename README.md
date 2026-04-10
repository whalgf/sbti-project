# SBTI 人格测试项目

> MBTI已经过时，SBTI来了。

## 项目说明

本项目是 [sbti.unun.dev](https://sbti.unun.dev) 的增强复刻版，基于 B站UP主 [@蛆肉儿串儿](https://space.bilibili.com/417038183) 原创内容。

### 增强内容

- ✅ 完整保留原版25种人格 + 2个隐藏人格 + 1个兜底机制
- ✅ 加入 Loading 骨架屏，提升首屏体验
- ✅ SEO 优化（meta 标签、og:title、og:image）
- ✅ 微信分享卡片支持
- ✅ 分享按钮（微信朋友圈/微博/Twitter/复制链接）
- ✅ 统计打点接口预留（百度统计/GA/腾讯移动分析）
- ✅ 广告位占位（可接入腾讯广告/穿山甲等）
- ✅ 27张结果图已全部下载至 `image/` 目录
- ✅ 纯前端，无需后端服务器

## 文件结构

```
sbti-project/
├── index.html    # 主页面（含全部JS/CSS/数据）
├── image/        # 27张人格结果图
└── README.md
```

## 一键部署

### 方案A：Cloudflare Pages（推荐，免费）

```bash
# 1. 在 Cloudflare Dashboard 创建 Pages 项目
# 2. 绑定 GitHub 仓库 或 直接上传本目录
# 3. 构建命令留空，构建输出目录设为 ./
# 4. 自定义域名即可
```

### 方案B：Vercel（免费）

```bash
npx vercel --prod
```

### 方案C：GitHub Pages（免费）

```bash
git init
git add .
git commit -m "SBTI project"
git remote add origin https://github.com/YOUR_USERNAME/sbti-project.git
git push -u origin main
# 在仓库 Settings > Pages 启用
```

### 方案D：本地预览

```bash
# macOS
open index.html
# 或用 Python 启动本地服务器
python3 -m http.server 8080
```

## 变现指南

### 1. 微信小程序（推荐）
- 将 HTML 转换为小程序（使用 uni-app / Taro）
- 接入微信广告流量主
- 挂载在公众号底部菜单

### 2. 广告变现
- 接入腾讯广告（穿山甲）SDK
- 在结果页嵌入信息流广告
- Banner 广告位已预留

### 3. 知识付费
- 结果页引导加公众号
- 推送付费人格深度报告
- 卖配套课程/社群

### 4. 出海换皮
- 翻译为英文版
- 部署至 Vercel/Netlify
- 接入 Google AdSense

## 数据分析接入

编辑 `index.html`，在 `<script>` 开头填入：

```javascript
// 百度统计
var _hmt = _hmt || [];
// 百度统计ID
_hmt.push(['_setAccount', 'YOUR_BAIDU_ID']);

// Google Analytics 4
window.gtag = function(){dataLayer.push(arguments);}
window.dataLayer = window.dataLayer || [];
gtag('js', new Date());
gtag('config', 'G-XXXXXXXXXX');
```

## 技术栈

- HTML5 + CSS3 + Vanilla JS（零依赖）
- 无框架，无构建工具，单文件部署
- 响应式设计，支持移动端

## 核心算法

```
15维度评分 → 3档（L/M/H）→ 15位向量
↓                    ↓
与25种标准人格向量  →  曼哈顿距离排序
                  →  取最近匹配
特殊触发：
  - 饮酒选项 + 白酒选项 → DRUNK（隐藏人格）
  - 最高匹配率 < 60%   → HHHH（兜底人格）
```

## License

本项目基于原作者内容进行学习复刻，请勿用于商业盈利。如有侵权请联系删除。
