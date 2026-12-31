# Sumery Pyxis 官网

Astro 7 静态站点，HTML+CSS 约 29 KB；含产品截图后 `site/dist` 约 4.4 MB。产品原名 MCM，2026-09-30 改名 Sumery Pyxis（罗盘座）；域名 `mcm.apikv.com` 不改。
页眉品牌标记、配色与页脚按 Sumery 品牌系统（`work/docs/brand/DESIGN.md` §4、§3、§6）；
`public/favicon-{light,dark}.png` / `favicon.png` 与根目录 `public/` 同步，来源为 `../design/pyxis-r12-b-*.svg`。发版后同步 `index.astro` 顶部的 `version`。

**线上地址**
- 主站 https://mcm.apikv.com （node1，`make site-deploy` 发布）
- 镜像 https://lens077.github.io/mcm/ （GitHub Pages，推 `site/` 自动发布）

## 本地开发

```bash
make site-dev       # 开发服务器
make site-build     # 构建到 site/dist
make site-preview   # 预览构建产物
```

`site/` 自成一个 pnpm 工作区（见 `pnpm-workspace.yaml`），与仓库根解耦。
**不要把它并入根工作区**：Astro 依赖会写进根 `pnpm-lock.yaml`，增加根安装面与
体积。release 只在推 `vX.Y.Z` 标签时触发，改站点本来就不会误发版本，但两个
依赖图仍应保持分开。

## 一份代码，两处部署

站点同时发布到主站与 Pages 镜像，两者路径前缀不同：

| 部署 | 路径 | base |
|---|---|---|
| node1 | 根路径 | `/` |
| Pages | `/mcm` 子路径 | `/mcm` |

`astro.config.mjs` 的 `site`/`base` 从环境变量取，各自的工作流注入。

**模板里的资源路径必须用 `import.meta.env.BASE_URL` 拼接**（见 `asset()` 助手）。
Astro 不会给 `<img src="/x.png">` 这类绝对路径自动加前缀，写死会让子路径部署下
图片全部 404 —— 这是配 Pages 时第一个要解决的问题。

## 部署（node1）

站点跑在 node1 上，经 Pangolin/Traefik 暴露。与同机的 `homepage` 同一模式：
挂 `pangolin_frontend` 网络、不占宿主端口。

```bash
make site-build
tar -C site/dist -czf - . | ssh node1 'tar -C /home/docker/mcm-site/site -xzf -'
ssh node1 'cd /home/docker/mcm-site && docker compose restart'
```

服务端布局：

| 位置 | 内容 |
|---|---|
| `/home/docker/mcm-site/compose.yml` | nginx 容器定义 |
| `/home/docker/mcm-site/site/` | 静态产物挂载目录 |

Pangolin 侧（已配置好，无需重复操作）：

- 资源 `mcm.apikv.com`，resourceId `45`
- target 指向容器名 `mcm-site:80`，由 Docker DNS 解析
- **`sso: false`** —— 新建资源默认开启 SSO，会把访客重定向到登录页。
  宣传页必须公开，所以显式关掉了。

## 待办

- [ ] **Cloudflare**：接入 CDN 与缓存（用户要求先记录，暂不实施）
- [x] **GitHub Pages** —— 已启用，见 `.github/workflows/pages.yml`
- [x] 补产品截图 —— 已完成，`make site-shots` 可重新生成
- [ ] 站点内容目前硬编码在 `index.astro`，若要多页面再抽布局组件

## 内容原则

页面上的每个数字都来自仓库内实测，并标注了对照预算——不写没有依据的宣传话术。
Visio 那段写了真实的踩坑经过而非只讲成功，这是刻意的：目标读者会看实现。

## SEO

- 标题、描述、关键词在 `src/pages/index.astro` 顶部的 `seo` 常量里，og 标签复用同一份。
  标题和关键词里的词正文都要出现（眉题、views 说明），改文案时两边一起看。
- canonical 固定指向 `https://mcm.apikv.com/`，GitHub Pages 镜像也指回主站，只收录一份。
- `public/robots.txt`、`public/sitemap.xml` 手写，加页面时往 sitemap 里加一条。
  镜像部署在 `/mcm` 子路径下，那里的 robots.txt 不在域名根目录，搜索引擎不会读，不影响。
