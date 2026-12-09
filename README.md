# CozyWeb 服务导航

基于 Homepage 的导航面板，将 CozyWeb 站点、私人服务和运维入口集中在一个页面。

[访问站点](https://home.cozyweb.cloud/) · [配置样例](deploy/cozyweb/config/) · [部署说明](deploy/cozyweb/README.md)

## 快速开始

需要 Docker 和 Docker Compose。以下步骤把样例复制到新实例的配置目录。

```sh
cd deploy/cozyweb
mkdir -p state/config
cp -R config/. state/config/
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3000` 检查导航。站点分组、主题与资源组件通过 YAML 配置维护。[配置样例](deploy/cozyweb/config/)

## 部署与维护

通过 Caddy 接入域名时，将 Caddy 加入 `homepage_default` 网络。Caddy 示例配置了访问身份验证，并将 `/glances/` 转发给 Glances。认证参数和 Glances 后端地址由部署环境提供。[Docker Compose](deploy/cozyweb/compose.yaml) · [Caddy 示例](deploy/cozyweb/Caddyfile.example) · [部署说明](deploy/cozyweb/README.md)

## 上游与许可

部署模板使用 Homepage **2.7.0** 镜像。仓库保留该版本上游源码及 GPLv3 许可证，CozyWeb 部分提供导航配置和部署模板。[Homepage 上游](https://github.com/gethomepage/homepage) · [上游 README](README.upstream.md) · [许可证](LICENSE)
