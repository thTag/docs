# 加速站

th-dd 的两个 Cloudflare Workers 加速服务：GitHub 资源加速与 Docker 镜像加速。

## GitHub 资源加速

> GH-on-CF：基于 Cloudflare Worker 的 GitHub 资源代理。

- 在线地址：<https://ghp.th-dd.top>
- 源码仓库：<https://github.com/th-dd/GH-on-CF>

### 快速使用

把 GitHub 链接接在加速域名后面，保留原来的 `https://`：

```text
https://ghp.th-dd.top/https://github.com/OWNER/REPO/releases/download/v1.0.0/app.zip
```

也支持省略 `https://` 和常见短路径：

```text
https://ghp.th-dd.top/OWNER/REPO/archive/refs/heads/main.zip
```

首页输入框可以直接粘贴链接，一键生成并复制加速地址。

### 常用示例

#### 文件下载（raw / release / archive / LFS media）

```text
https://ghp.th-dd.top/https://raw.githubusercontent.com/OWNER/REPO/BRANCH/PATH
https://ghp.th-dd.top/https://github.com/OWNER/REPO/releases/download/TAG/FILE
https://ghp.th-dd.top/https://github.com/OWNER/REPO/archive/refs/heads/main.zip
```

#### Git clone

```bash
git clone https://ghp.th-dd.top/https://github.com/OWNER/REPO.git
```

私有仓库 clone 需由客户端自带 GitHub Token。

#### GitHub API

```text
https://ghp.th-dd.top/https://api.github.com/repos/OWNER/REPO
```

#### GitHub Pages

公开的 `*.github.io` 站点可直接代理；自定义域名需要加入 `PAGES_CUSTOM_HOSTS` 白名单：

```text
https://ghp.th-dd.top/https://OWNER.github.io/
https://ghp.th-dd.top/OWNER.github.io/
https://ghp.th-dd.top/https://docs.example.com/
```

#### GHCR 镜像

```bash
docker pull ghp.th-dd.top/OWNER/IMAGE:TAG
```

也支持完整 URL 形式：`https://ghp.th-dd.top/https://ghcr.io/...`。

#### Actions artifact

```text
https://ghp.th-dd.top/https://github.com/OWNER/REPO/actions/runs/RUN_ID/artifacts/ARTIFACT_ID
```

网页里的 GitHub 工件链接会自动改写为代理地址。

#### Actions 日志

提交检查的日志页链接（Actions 的 check id 就是 job id）会自动转成 API job logs 纯文本：

```text
https://ghp.th-dd.top/https://github.com/OWNER/REPO/commit/SHA/checks/CHECK_ID/logs
```

也可直接用 API 端点：整次 run 日志 `https://ghp.th-dd.top/https://api.github.com/repos/OWNER/REPO/actions/runs/RUN_ID/logs`（zip），单 job 日志 `https://ghp.th-dd.top/https://api.github.com/repos/OWNER/REPO/actions/jobs/JOB_ID/logs`（纯文本）。

### 支持范围

- 文件与下载：raw / gist / LFS media、release 资产、源码 archive、codeload
- GitHub API、Actions artifacts、Actions 日志（`/commit/SHA/checks/ID/logs` 自动转 API）
- GitHub 网页代理（仓库首页、issues 等），页面里的 `github.com` 链接会改写为代理地址
- GitHub Pages 公开站点（`*.github.io`）及 `PAGES_CUSTOM_HOSTS` 白名单里的自定义域名
- GHCR 镜像
- Range 请求、单连接客户端并发分段回源、Cloudflare Cache API 缓存

### 行为说明

- 未知的 GitHub 网页路径（例如不存在的仓库）会 302 到 `https://s.th-dd.top/404`；raw / API / 资产的 404 保持原状。
- 请求失败时可带 `Config.parallel` 自动回退单连接；Range 请求返回 206。
- 首页 `home.html` 由 Wrangler 作为文本模块打包进 Worker，响应时替换 `{host}`。

### 配置

- `PREFIX`：默认 `/`。若自定义路由为 `example.com/gh/*`，改为 `/gh/`。
- `PAGES_CUSTOM_HOSTS`：需要代理的公开 Pages 自定义域名白名单，写小写主机名；`*.github.io` 无需列出。
- `Config.cache`：Cache API 缓存开关与各类型缓存秒数。
- `Config.parallel`：单连接客户端的并发分段回源，失败会自动回退单连接。
- `Config.jsdelivr`：是否把 `github.com/OWNER/REPO/blob/...` 跳到 jsDelivr。
- `Config.rewriteAssetRedirect`：是否改写 GitHub 资源重定向。
- `whiteList`：只放行路径里包含指定字符串的请求，留空表示全部放行。
- `GITHUB_TOKEN`：可选 Secret。客户端未带 Authorization 时注入，覆盖 API、raw、gist、media、codeload 与下载；私有 release 直链 404 时还会回查 API。

### 部署

仓库包含 `index.js`（Worker 后端）和 `home.html`（首页）。

- 方式一：Fork 仓库，使用 Cloudflare Git 集成自动部署（推荐）。
- 方式二：本地 `wrangler deploy`。

可选在 Worker 设置里添加 `GITHUB_TOKEN` Secret，或绑定自定义域名。更完整的部署步骤见仓库 README。

### 已知限制

- 仅支持公开 GitHub Pages；私有 Pages 需要登录态，不支持。
- 私有仓库的 GitHub 网页（github.com HTML）不注入 Token，匿名或仅客户端 Token 可能 404。
- npm registry 不在路由范围内。
- raw / 资产缓存键不包含 Authorization；私有内容可能被缓存给后续访问者。
- `GITHUB_TOKEN` 为全局共享，链接外泄等于资源外泄。

## Docker 镜像加速

> DHP：基于 Cloudflare Worker 的 Docker Hub 镜像代理。

- 在线地址：<https://dhp.th-dd.top>
- 源码仓库：<https://github.com/th-dd/docker-hub-npm>

### 拉取镜像

把 `docker.io/`（或官方镜像的默认前缀）替换为加速域名：

```bash
docker pull dhp.th-dd.top/library/alpine:latest
docker pull dhp.th-dd.top/OWNER/IMAGE:TAG
```

### 配置镜像加速

编辑 Docker 的 `daemon.json`（Linux 通常在 `/etc/docker/daemon.json`）：

```json
{
  "registry-mirrors": ["https://dhp.th-dd.top"]
}
```

保存后重启 Docker：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

配置后仍可用原镜像名拉取，Docker 会优先走镜像加速地址。

### 搜索镜像

首页可以搜索 Docker Hub 镜像，复制拉取命令，或展开详情查看描述、平台、标签与完整说明。搜索与详情接口由 Worker 代理：`/v2/search/repositories/`、`/v2/repositories/`。

Docker Hub 接口限流时页面会提示 429，稍后再试即可。

### 登录提升限额

Docker Hub 匿名拉取有限流，遇到 429 可以登录（密码用 Docker Hub 密码或 Access Token）：

```bash
docker login dhp.th-dd.top
```

### 其他仓库

Worker 会按主机名首段选择上游仓库：

| 主机名前缀 | 上游 |
| --- | --- |
| `quay` | `quay.io` |
| `gcr` | `gcr.io` |
| `k8s-gcr` | `k8s.gcr.io` |
| `k8s` | `registry.k8s.io` |
| `ghcr` | `ghcr.io` |
| `cloudsmith` | `docker.cloudsmith.io` |
| `nvcr` | `nvcr.io` |

也可以在请求中通过 `?ns=` 指定上游，例如 `?ns=ghcr.io`。实际用 `docker pull` 拉取时，需要把对应的主机名前缀或路由指向这个 Worker。

### 部署

- Cloudflare Worker 项目，入口为 `src/index.js`，首页为 `src/web/home.html`。
- 首页里的 `{workers_host}` 占位符会在响应时替换为当前请求域名，首页脚本里的拉取命令使用当前域名。
- 使用 Wrangler 部署；具体步骤见仓库 README。

### 限制

- 依赖 Docker Hub 及其搜索接口，匿名访问可能遇到 429 限流。
- 只负责镜像代理转发，请遵守 Docker Hub 的使用条款。
