# 本地开发与访问说明（mkcert + Traefik + n8n）

目标：在本机通过 https://n8n.local 安全访问 n8n。

## 1. 安装 mkcert 并生成证书

- macOS 安装 mkcert：
  ```bash
  brew install mkcert nss   # nss 仅在需支持 Firefox 时安装
  mkcert -install            # 生成并安装本机根 CA
  ```
- 为域名生成证书（在仓库根目录 `ai/` 执行）：
  ```bash
  cd ai
  mkcert n8n.local "*.n8n.local" localhost 127.0.0.1 ::1
  # 将生成的 n8n.local+*.pem 与 n8n.local+*-key.pem 放入 ./certs 目录
  ```

## 2. 在浏览器导入 mkcert 根 CA（Chrome）

- 打开 Chrome → 设置 → 隐私和安全性 → 安全 → 管理证书
- 在“受信任的根证书颁发机构”选项卡中，点击“导入”
- 选择 mkcert 根 CA 文件（通常为 `rootCA.pem`），完成导入
  - 根 CA 路径：
    ```bash
    mkcert -CAROOT
    # 例：/Users/<你>/Library/Application Support/mkcert/rootCA.pem
    ```
- Firefox 需在其独立的证书管理器中导入同一根 CA。

## 3. 配置本机 hosts

```bash
sudo sh -c 'echo "127.0.0.1 n8n.local" >> /etc/hosts'
```

## 4. 启动服务

关键文件与目录：
- `docker-compose.yml`：启动 `traefik` 与 `n8n`
- `traefik.yml`：Traefik 静态配置（启用 file provider）
- `traefik_dynamic.yml`：Traefik 动态 TLS 与路由配置
- `certs/`：存放 mkcert 生成的证书文件

启动命令：
```bash
cd ai
docker compose up -d
```

## 5. 访问地址

- 打开 `https://n8n.local`
- 若首次访问不受信任，请确认：
  - 已导入 mkcert 根 CA 到系统/浏览器
  - 证书位于 `./certs`，且与 `traefik_dynamic.yml` 中路径一致
  - 浏览器清除 HSTS/缓存后重试

## 6. 常见问题

- 仍显示 “TRAEFIK DEFAULT CERT”
  - 检查 `traefik_dynamic.yml` 中：
    - `certFile: /certs/n8n.local+*.pem`
    - `keyFile: /certs/n8n.local+*-key.pem`
  - 确认 Compose 已挂载：
    - `./certs:/certs:ro`
    - `./traefik_dynamic.yml:/etc/traefik/dynamic/traefik_dynamic.yml:ro`
- 502 Bad Gateway
  - 确保 `n8n` 正常启动并监听 5678
  - 查看日志：
    ```bash
    docker compose logs traefik | tail -n 200
    docker compose logs n8n | tail -n 200
    ```
- 界面语言为中文
  - 已在 `docker-compose.yml` 设置 `N8N_DEFAULT_LOCALE=zh-CN`
  - 现有用户未生效时，可将数据库中 `user.settings.locale` 设为 `zh-CN`

## 7. 常用运维

- 重载 Traefik：
  ```bash
  docker compose up -d --force-recreate --no-deps traefik
  ```
- 重启 n8n：
  ```bash
  docker compose restart n8n
  ```

如需自动化证书生成与导入脚本，或支持更多浏览器，请提出需求。