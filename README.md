# dreamlabs-blog

Frank 的个人站点：工程实践、推荐系统教学与读书笔记。基于 Hugo + OINK 主题，纯静态、中英双语，线上地址 <https://blog.dreamlabs.site/>。

## 技术栈

- Hugo：本地验证版本 `v0.171.1`；CI 安装 `latest`
- Go：`1.27.4`
- 主题：[OINK](https://oink.pgsty.com) `v1.9.0`，通过 Hugo Module 固定在 `go.mod`，不跟踪 `main`
- 无 Node、npm、Sass 或 CDN 依赖；样式、字体、搜索与脚本均由主题随站点发布

## 目录结构

```text
hugo.yml                     站点配置：baseURL、双语、markup、外观、搜索、输出格式
go.mod / go.sum              固定 OINK 版本与校验和，两者必须一起提交
content/                     全部页面；无后缀 = 中文，.en.md = 英文
  blog/                      博客：卡片网格索引、标签/分类、RSS
  notes/                     笔记：Docs 阅读外壳，长期维护的技术备忘
  about.md / about.en.md     关于页
  projects.md / projects.en.md  项目页
  skills.md / skills.en.md   技能页（agent skills 清单）
data/
  home/zh.yaml, en.yaml      数据驱动首页（Hero / 卡片 / CTA）
  footer/zh.yaml, en.yaml    页脚链接
static/favicon.svg           浏览器图标
static/me/, static/wechat/   静态名片页与微信联系卡（手写 HTML，直接发布）
.github/workflows/           部署工作流（Cloudflare Pages / GitHub Pages）
.gitignore                   排除 public/、resources/、.hugo_build.lock、.hugo_cache/
```

## 本地开发

```bash
hugo serve --bind 127.0.0.1
```

打开 <http://localhost:1313>。修改内容会自动刷新。

按生产环境构建并读取全部告警：

```bash
export GOWORK=off HUGO_MODULE_WORKSPACE=off
unset HUGO_MODULE_REPLACEMENTS
hugo mod graph | grep github.com/pgsty/oink
hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings
```

构建以 `Total in …` 结束且没有意外告警才算通过。OINK 对填错的配置只告警、回退到默认值，不会让构建失败，所以要读日志；不要用 `--panicOnWarning` 把告警升级为错误。

## 写内容

- **语言**：中文文件不带后缀（`about.md`），英文文件加 `.en.md`（`about.en.md`）。成对文件的 `date`、`weight`、`aliases` 保持一致；章节标题写显式锚点 `## 标题 {#id}`，两种语言用同一个 ID。
- **博客**：文章放在 `content/blog/` 下任意子目录，`type: blog` 由栏目 `cascade` 继承。`date` 决定排序，RSS 地址为 `/blog/index.xml` 与 `/en/blog/index.xml`。标签与分类写在 front matter 里。
- **笔记**：`content/notes/` 使用 `type: docs`，有左侧栏和右侧大纲，适合长期更新的清单与备忘。
- **关于页**：`content/about.md` 与 `content/about.en.md`，联系方式用 OINK 卡片组件呈现。
- **项目 / 技能页**：`content/projects.*`、`content/skills.*`；顶部导航在 `hugo.yml` 的 `menus.main` 中配置，技能页收录 `dreamlabs-agent-skills` 仓库的 agent skills。
- **静态名片**：`static/me/`（10 款名片）与 `static/wechat/`（微信联系卡）为手写 HTML，不经过 Hugo 模板；改完直接构建即可。
- **首页与页脚**：首页不是手写模板。改 `data/home/zh.yaml` / `en.yaml` 的 `sections` 与对应数据块；页脚链接改 `data/footer/*.yaml`。站内链接写成不带前导斜杠的路径（如 `blog/`），主题会自动补上语言前缀。
- **外观与功能**：默认 Paper 预设，外观菜单提供 Paper、Slate、GitHub、Ink、News、Terminal 六套风格，深色模式已开启；本地全文搜索、每页 Markdown 输出、`llms.txt` 与 RSS 均已开启。配置集中在 `hugo.yml` 的 `params` 与 `params.ui`。

## 部署

线上 `baseURL` 已写死为 `https://blog.dreamlabs.site/`。不要用 `canonifyURLs` 修路径问题；换域名或部署子路径时改 `baseURL` 并重新构建。

仓库里有两个工作流，**同一时间只启用一个**：

| 工作流 | 方式 | 关键设置 |
| --- | --- | --- |
| `cloudflare-pages.yaml` | Direct Upload：Actions 构建，Wrangler 上传 `public/` | Secrets：`CLOUDFLARE_ACCOUNT_ID`、`CLOUDFLARE_API_TOKEN`；Vars：`CLOUDFLARE_PROJECT_NAME`（默认仓库名）、`CLOUDFLARE_SITE_URL`（默认 `https://<项目名>.pages.dev/`）、`CLOUDFLARE_PAGES_ENABLED=true` 开启推送自动部署 |
| `github-pages.yaml` | GitHub Actions 构建并发布 Pages artifact | 在仓库 Settings → Pages 中把 Source 设为 GitHub Actions |

Cloudflare 自定义域名成为生产地址后，把 `CLOUDFLARE_SITE_URL` 设为 `https://blog.dreamlabs.site/`，确保构建时的 `--baseURL` 与读者实际访问的地址一致。`workflow_dispatch` 可以随时手动触发一次部署。

每次部署后按这份清单验收：canonical 指向生产域名；`sitemap.xml` 与 `robots.txt` 正常；搜索索引请求返回 200；页面 URL 加 `index.md` 能取到 Markdown；根路径有 `llms.txt`；中英页面与语言切换正常；深浅色和手机宽度都看过。回滚时在托管平台选上一个可用部署重新发布，不要手工改服务器上的文件。部署过程的记录见博客文章《上周末，我把博客搬到了 Cloudflare Pages》。

## 仍需确认的占位内容

- `content/about.md` 与 `content/about.en.md` 中的项目描述仍是示例文字
- GitHub 链接当前沿用仓库 owner `F46886799`，确认是否为你的真实账号
- 其余博客文章与笔记是占位示例，换成自己的内容、日期与标签
- `static/favicon.svg` 是通用字母图标，可换成正式 Logo

X（`@FrankFintech`）、微信（`F46886799`）与邮箱（`f.46886799@gmail.com`）已填入首页、页脚、关于页与静态名片页。名片二维码图片放在 `static/img/wechat-qr*.jpg`。
