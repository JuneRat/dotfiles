# Docker Compose Templates

本目录存放可复用的 Docker Compose 服务模版。

## 目录约定

- `_template/`：新增服务时可复制的基础骨架（包含 `compose.yaml` 与 `.env.example`）
- `stacks/<service-name>/`：每个独立服务或服务栈一个目录，建议包含：
  - `compose.yaml`（脱敏后的服务定义，统一通过 `${VAR}` 引用敏感参数与路径）
  - `.env.example`（列出所需环境变量与安全占位值）
  - `config/`（可选，存放挂载进容器的脱敏配置模板）

## 快速新建一个服务栈

```bash
cp -r docker/_template docker/stacks/<service-name>
cd docker/stacks/<service-name>
cp .env.example .env
# 编辑 .env 填入真实配置后启动
docker compose up -d
```

## 安全与忽略规则

- `.env`、`compose.override.yaml`（本机临时覆写）已被 `.gitignore` 自动忽略。
- `data/`、`volumes/`、`storage/`、`certs/`、`backups/`、`db/`、`acme.json` 等持久化数据已自动忽略，避免误提交数据库文件或私钥。
