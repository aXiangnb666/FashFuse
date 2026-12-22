# FashFuse · 时尚购物网站

<p align="center">
  <b>中英文双语的多页面电商网站</b> · 纯 HTML / CSS / 原生 JavaScript · 无框架、无构建工具
</p>

<p align="center">
  <a href="https://axiangnb666.github.io/FashFuse/">🌐 在线演示</a> ·
  <a href="https://github.com/aXiangnb666/FashFuse">📦 仓库地址</a>
</p>

---

## 项目简介

**2025 春季课程大作业**，三人小组合作完成。项目实现了一个时尚购物网站：中英文双语切换、商品分类导航、搜索、收藏夹、购物车入口与反馈页面。

全部使用原生前端技术栈，重点训练 **HTML 页面结构、CSS 布局与响应式设计、JavaScript 交互逻辑** 的综合运用。

## 技术栈

| 技术 | 用途 |
|---|---|
| HTML5 | 页面结构与表单 |
| CSS3 | 布局、响应式、动画 |
| 原生 JavaScript | 语言切换、登录弹窗、收藏与搜索逻辑 |
| Font Awesome (CDN) | 导航图标 |

## 页面结构

```
FashFuse/
├── http_files/
│   └── index.html              # 入口：语言选择欢迎页
├── pages/                      # 18 个中英文双语页面
│   ├── HomepageEN / HomepageCH        # 英文 / 中文主页
│   ├── MenEN / MenCH                  # 男装分类
│   ├── WomenEN / WomenCH              # 女装分类
│   ├── KidsEN / KidsCH                # 童装分类
│   ├── GoodEN / GoodCH                # 商品详情
│   ├── SearchEN / SearchCH            # 搜索
│   ├── FavouritesEN / FavouritesCH    # 收藏夹
│   ├── FeedbackEN / FeedbackCH        # 反馈
│   └── HelpEN / HelpCH                # 帮助
└── assets/
    ├── css/                    # 各页面样式（10 个）
    └── images/                 # 图片、图标与背景视频
```

> `pages/` 内页面带 `EN` / `CH` 后缀，分别对应英文与中文版本。

## 功能点

- **双语切换**：入口页选择语言后进入对应语言的主页与页面
- **首页**：视频背景 + 滚动渐显 + 商品卡片展示
- **分类导航**：男装 / 女装 / 童装多级分类
- **登录注册**：前端表单弹窗（邮箱 + 密码校验）
- **搜索与收藏**：关键词搜索、收藏夹列表
- **反馈与帮助**：表单与指导页
- **响应式布局**：适配不同屏幕尺寸

## 本地运行

方式一（最简）：直接用浏览器打开 `http_files/index.html`。

方式二（推荐，避免路径问题）：在根目录启动静态服务器，然后访问 `http://localhost:8000/http_files/`：

```bash
python -m http.server 8000
```

## 小组分工

| 角色 | 成员 |
|---|---|
| Driver（编码） | LiangYI Li / Taiping Chen |
| Navigator | TaiPing Chen / Liangyi Li / WenJie Wang |

> 分工来自三份周报（Weekly Progress Report），角色在小组内轮换。

## 说明

- 本项目为课程作业，仅用于学习与展示。
- 页面内链接已修正为相对路径，可直接通过 GitHub Pages 访问。
