# CozyWeb 服务导航

基于 Homepage 的导航面板，将 CozyWeb 站点、私人服务和运维入口集中在一个页面。

[访问站点](https://home.cozyweb.cloud/) · [配置样例](deploy/cozyweb/config/) · [部署说明](deploy/cozyweb/README.md)

## 功能

- 按「个人网站 / 公共工具 / 私人服务 / 运维监控」分组展示站点入口
- 内置搜索与系统资源组件（CPU、内存、磁盘）
- 暗色 slate 主题，分组、主题和资源组件均通过 YAML 维护
- 通过 Caddy Basic Auth 保护，并将 `/glances/` 转发给 Glances 主机监控

## 快速开始

需要 Docker 和 Docker Compose。以下步骤把样例复制到新实例的配置目录。

```sh
cd deploy/cozyweb
mkdir -p state/config
cp -R config/. state/config/
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3000` 检查导航。

## 部署与维护

通过 Caddy 接入域名时，将 Caddy 加入 `homepage_default` 网络。Caddy 示例配置了访问身份验证，并将 `/glances/` 转发给 Glances。

| 配置项 | 位置 / 默认值 | 说明 |
| --- | --- | --- |
| `COZYWEB_STATE_DIR` | `./state` | 配置目录的宿主机根路径 |
| `COZYWEB_HOME_AUTH_USER` | 无 | Caddy Basic Auth 用户名 |
| `COZYWEB_HOME_AUTH_HASH` | 无 | Caddy Argon2id 格式密码哈希 |
| `COZYWEB_GLANCES_UPSTREAM` | 无 | 从 Caddy 容器可达的 Glances 地址 |
| `config/services.yaml` | — | 站点分组、链接、图标与描述 |
| `config/settings.yaml` | — | 页面标题、语言、主题与颜色 |
| `config/widgets.yaml` | — | 资源组件与搜索组件 |

[Docker Compose](deploy/cozyweb/compose.yaml) · [Caddy 示例](deploy/cozyweb/Caddyfile.example) · [部署说明](deploy/cozyweb/README.md)

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `deploy/cozyweb/config/` | 导航与页面配置样例 |
| `deploy/cozyweb/` | Compose、Caddy 示例与部署说明 |
| 其余目录 | Homepage 2.7.0 上游源码、文档与资源 |

## 上游与许可

部署模板使用 Homepage **2.7.0** 镜像。仓库保留该版本上游源码及 GPLv3 许可证，CozyWeb 部分提供导航配置和部署模板。[Homepage 上游](https://github.com/gethomepage/homepage) · [上游 README](README.upstream.md) · 本项目沿用 GPL-3.0 许可证，见 [LICENSE](LICENSE)。
