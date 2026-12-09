# CozyWeb 服务导航

`home.cozyweb.cloud` 使用 Homepage 汇总 CozyWeb 站点、私人服务和运维入口。仓库包含 Homepage 上游源码，以及 CozyWeb 的服务分组、导航样式配置和 Caddy 接入样例。

[![部署镜像 Homepage 2.7.0](https://img.shields.io/badge/Homepage-2.7.0-4353ff)](deploy/cozyweb/compose.yaml)
[![上游许可证 GPLv3](https://img.shields.io/badge/License-GPLv3-blue)](LICENSE)

[上游 README](README.upstream.md) · [部署说明](deploy/cozyweb/README.md)

## 启动导航面板

需要 Docker 和 Docker Compose。把样例配置复制到独立的应用数据目录，再启动 Homepage。

```sh
cd deploy/cozyweb
mkdir -p state/config
cp -R config/. state/config/
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3000` 检查导航。服务分组和主题可在 [配置样例](deploy/cozyweb/config/)中查看。

## 线上接入

域名访问通过 Caddy 的身份验证。`/glances/` 由 Caddy 转发给 Glances，后端地址和身份验证参数由部署环境提供。[Caddy 样例](deploy/cozyweb/Caddyfile.example) · [部署说明](deploy/cozyweb/README.md)

## 上游与许可

Homepage 的安装、开发和应用集成文档由上游发布。仓库附带上游 GPLv3 许可证。[Homepage 上游](https://github.com/gethomepage/homepage) · [许可证](LICENSE)
