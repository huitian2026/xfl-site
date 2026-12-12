# 青岛薪富莱官网 · 免费海外托管部署包

本目录已经是**构建完成的静态网站**，不需要安装 Node、不需要编译，直接上传即可上线。

```
xfl-site/
├── index.html            ← 网站入口（首页）
├── images/               ← 首页与产品配图
├── attachments/          ← 公司参考图
├── .nojekyll             ← 让 GitHub Pages 完整发布目录
├── netlify.toml          ← Netlify 配置（可选）
└── vercel.json           ← Vercel 配置（可选）
```

访问地址形式：`https://用户名.github.io/xfl-site/`（GitHub Pages）或 Netlify / Vercel 自动生成的 HTTPS 链接。

---

## 方式一：GitHub Pages（推荐，免费、自带 HTTPS）

1. 注册并登录 https://github.com 。
2. 右上角「+」→ New repository，仓库名填 `xfl-site`，选 **Public**，不要勾选 README / .gitignore / license，点 Create repository。
3. 仓库页点 **uploading an existing file**，把本目录里的 `index.html`、`images`、`attachments`、`.nojekyll` 一起拖进去（保持目录结构），底部 Commit changes。
   - 单文件上限 100MB，本包约 1.2MB，无压力。
4. 仓库 **Settings** → 左侧 **Pages** → Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，Save。
5. 等 1–3 分钟，Pages 页面顶部出现 `https://你的用户名.github.io/xfl-site/`，即上线成功。
6. 可选：Custom domain 填自己的域名（如 `www.xfl.com`），再到域名 DNS 服务商加一条 CNAME 记录指向 `你的用户名.github.io`。

更新网站：重新上传覆盖同名文件，Commit 后 1 分钟内自动生效。

## 方式二：Netlify 拖拽（最快，约 1 分钟）

1. 打开 https://app.netlify.com/drop 。
2. 把 `xfl-site` 文件夹整体拖到页面上。
3. 自动部署完成，得到 `https://随机名.netlify.app`，可在 Site settings 里改成好记的名字，或绑定自有域名。

## 方式三：Vercel

1. 打开 https://vercel.com/new ，用 GitHub 账号登录。
2. 导入 `xfl-site` 仓库，Framework Preset 选 **Other**，Build Command 留空，Output Directory 填 `.`，Deploy。
3. 得到 `https://项目名.vercel.app`，自带 HTTPS。

## 方式四：自有服务器（Nginx）

把本目录内容上传到站点根目录（如 `/usr/share/nginx/html`），Nginx 关键配置：

```nginx
server {
    listen 80;
    server_name 你的域名;
    root /usr/share/nginx/html;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}
```

再用 `certbot --nginx` 申请免费 HTTPS 证书。

---

## 上线后自检清单

- [ ] 首页能打开，绿色主视觉与标题正常显示
- [ ] 产品配图（images 目录 5 张）全部显示，无裂图
- [ ] 联系板块电话 `15506635001` 可点击拨号，「复制号码」按钮有提示
- [ ] 「材料参数」「发展历程」两个板块内容完整，参数表在手机端可横向滑动
- [ ] 手机浏览器打开无横向溢出，导航菜单可展开收起

## 常见问题

- **图片不显示**：确认 `images` 目录与 `index.html` 在同一层级，且没有只上传 HTML 文件。
- **打开是 404**：GitHub Pages 需等 1–3 分钟生效；确认 Pages 的目录选的是 `/ (root)` 而不是 `/docs`。
- **大陆访问慢**：GitHub Pages / Netlify / Vercel 节点在境外，若客户主要在青岛，建议后续迁到百度智能云 BOS 或阿里云 OSS 并完成 ICP 备案。
- **想改内容**：直接编辑 `index.html` 里的文字与图片路径，保存后重新上传覆盖即可。