# CozyWeb 服务导航部署

模板使用 Homepage 2.7.0。[配置样例](config/)包含站点导航、主题和资源组件，可放到 `/app/config` 对应的宿主机挂载目录。

需要 Docker 和 Docker Compose。

```sh
cd deploy/cozyweb
mkdir -p state/config
cp -R config/. state/config/
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3000` 检查首页。对外接入时，将 Caddy 接入 `homepage_default` 并导入 [站点示例](Caddyfile.example)。在 Caddy 运行环境设置 `COZYWEB_HOME_AUTH_USER`、`COZYWEB_HOME_AUTH_HASH` 和 `COZYWEB_GLANCES_UPSTREAM`。密码哈希使用 Caddy 的 Argon2id 格式，Glances 地址需要从 Caddy 容器可达。
