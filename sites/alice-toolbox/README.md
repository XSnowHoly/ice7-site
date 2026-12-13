# 爱丽丝 AI 工具箱 · 使用教程

站点标识：`alice-toolbox`  
仓库地址：`https://github.com/XSnowHoly/ice7-site`

这是一个纯静态网页，没有任何后端、数据库和构建步骤。双击 `index.html` 就能打开，也可以直接丢到任意静态托管上跑起来。

## 目录结构

```
ice7-site/sites/alice-toolbox/
├── index.html          # 唯一页面，样式与脚本都内联在里面
├── assets/
│   └── overview.png    # 首页界面总览截图
└── README.md           # 本说明
```

## 本地预览

- 直接双击 `sites/alice-toolbox/index.html`；或
- 在仓库根目录起一个本地服务：`python -m http.server 8000`，浏览器打开 `http://localhost:8000/sites/alice-toolbox/`

## 上线部署（任选其一）

### 方式一：Vercel（最快，免费）

1. 打开 https://vercel.com 并登录
2. 新建项目，把 `sites/alice-toolbox` 文件夹拖进去（或上传 zip）
3. 框架预设选 `Other`，构建命令留空，输出目录留空
4. 点击 Deploy，几十秒后拿到 `https://xxx.vercel.app` 的正式域名
5. 需要绑定自己的域名，在 Project → Settings → Domains 里添加

### 方式二：Netlify（拖拽即上线）

1. 打开 https://app.netlify.com/drop
2. 把 `sites/alice-toolbox` 整个文件夹拖到页面上
3. 立即得到一个 `https://xxx.netlify.app` 地址，后续可在面板里改域名和 HTTPS

### 方式三：自己的服务器 / 宝塔 / Nginx

1. 把 `sites/alice-toolbox` 目录内容上传到站点根目录，例如 `/www/wwwroot/alice-guide/`
2. Nginx 配置示例：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /www/wwwroot/alice-guide;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源缓存
    location /assets/ {
        expires 30d;
        add_header Cache-Control "public";
    }
}
```

3. 用 certbot 或宝塔面板一键申请 HTTPS 证书即可

### 方式四：GitHub Pages

1. 本仓库启用 Pages 后，站点在 `main` 分支的 `sites/alice-toolbox/` 路径下
2. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`
3. 稍等一分钟，访问 `https://xsnowholy.github.io/ice7-site/sites/alice-toolbox/`

> 页面资源用的是 `assets/overview.png` 这样的相对路径，部署到任意子路径都能正常显示，无需改动。

## 后续修改

- **改文字 / 配色**：直接编辑 `index.html`。样式在顶部 `<style>` 里，`:root` 中的变量控制主色（`--amber`、`--cream` 等），改一处全站生效
- **换截图**：用同名文件替换 `assets/overview.png` 即可
- **加章节**：复制现有 `<article class="mod">…</article>` 或 `<a class="toc-row">…</a>` 结构，改标题和链接

## 说明

- 页面里的字体从 `miaoda.feishu.cn` 加载 Noto Sans SC；加载失败会自动回退到系统字体（苹方 / 微软雅黑），不影响排版和功能
- 页面内的「无限画布」「工具箱」等按钮跳转的是飞书知识库文档，是否能打开取决于那些文档的分享权限；如果对外开放，需要把这些文档也设为「获得链接可阅读」
- 无任何统计脚本、Cookie 或第三方追踪
