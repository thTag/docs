# Docker 镜像加速

> DHP：基于 Cloudflare Worker 的 Docker Hub 镜像代理。

- 在线地址：<https://dhp.th-dd.top>
- 源码仓库：<https://github.com/th-dd/docker-hub-npm>

## 拉取镜像

把 `docker.io/`（或官方镜像的默认前缀）替换为加速域名：

```bash
docker pull dhp.th-dd.top/library/alpine:latest
docker pull dhp.th-dd.top/OWNER/IMAGE:TAG
```

## 配置镜像加速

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

## 搜索镜像

首页可以搜索 Docker Hub 镜像，复制拉取命令，或展开详情查看描述、平台、标签与完整说明。搜索与详情接口由 Worker 代理：`/v2/search/repositories/`、`/v2/repositories/`。

Docker Hub 接口限流时页面会提示 429，稍后再试即可。

## 登录提升限额

Docker Hub 匿名拉取有限流，遇到 429 可以登录（密码用 Docker Hub 密码或 Access Token）：

```bash
docker login dhp.th-dd.top
```

## 其他仓库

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

## 部署

- Cloudflare Worker 项目，入口为 `src/index.js`，首页为 `src/web/home.html`。
- 首页里的 `{workers_host}` 占位符会在响应时替换为当前请求域名，首页脚本里的拉取命令使用当前域名。
- 使用 Wrangler 部署；具体步骤见仓库 README。

## 限制

- 依赖 Docker Hub 及其搜索接口，匿名访问可能遇到 429 限流。
- 只负责镜像代理转发，请遵守 Docker Hub 的使用条款。
