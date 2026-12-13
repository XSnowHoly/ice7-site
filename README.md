# ice7-site · 冰七工坊

冰七工坊的个人 IP 站点仓库。根目录 `index.html` 是主入口，以「冰七工坊」品牌呈现，并重点展示当前主推产品。每个具体站点独立放在 `sites/<站点标识>/` 下，自带页面、资源和说明。

品牌：冰七工坊（ICE7 STUDIO）  
主推产品：爱丽丝 AI 工具箱  
仓库地址：`https://github.com/XSnowHoly/ice7-site`

## 站点一览

| 站点 | 标识 | 本地路径 | 线上地址 |
| --- | --- | --- | --- |
| 爱丽丝 AI 工具箱 · 使用教程 | `alice-toolbox` | `sites/alice-toolbox/` | https://xsnowholy.github.io/ice7-site/sites/alice-toolbox/ |

## 目录结构

```
ice7-site/
├── index.html              # 冰七工坊主页（GitHub Pages 主入口）
├── README.md               # 本说明
└── sites/
    └── alice-toolbox/      # 一个站点 = 一个独立目录
        ├── index.html
        ├── assets/
        │   └── overview.png
        └── README.md       # 该站点的说明与部署方式
```

## 本地预览

在仓库根目录启动静态服务：

```bash
python -m http.server 8000
```

- 入口页：http://localhost:8000/
- 各站点：`http://localhost:8000/sites/<站点标识>/`

## 新增一个站点

1. 新建 `sites/<站点标识>/`，推荐使用小写英文和连字符，例如 `sites/my-new-page/`
2. 把页面放进该目录；图片等静态资源放到该目录自己的 `assets/` 下，使用相对路径引用，避免站点之间互相依赖
3. 在该目录写一个 `README.md`，说明站点用途和部署方式
4. 更新本文件的「站点一览」和根目录 `index.html` 的站点卡片

## 部署

- **GitHub Pages**：Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`。入口页在仓库根，各站点按 `/sites/<站点标识>/` 访问
- **Vercel / Netlify / 自有服务器**：把对应的 `sites/<站点标识>/` 目录作为站点根目录部署即可，不需要构建步骤

站点内部的修改与注意事项见各自的 `README.md`。
