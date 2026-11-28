# Dotfiles

集中管理**代理软件配置（FlClash / Egern）**、**常用 App 配置**与 **Docker Compose 服务模版**。

## 目录结构

```text
.
├── .gitignore                     # 忽略敏感配置、代理缓存/Geo、应用凭证、Docker 数据卷及临时文件
├── .env.example                   # 仓库级环境变量示例（实际值写入 .env，已被忽略）
├── proxy/                         # 代理软件配置
│   ├── flclash/                   # FlClash (Mihomo 核心)
│   │   ├── profiles/              # 脱敏配置模板（如 default.yaml，不含真实订阅链接）
│   │   └── overrides/             # 覆写配置（.yaml）与覆写脚本（.js）
│   ├── egern/                     # Egern (iOS / macOS)
│   │   ├── profiles/              # 脱敏主配置模板（如 default.yaml，配合 Sub-Store 注入订阅）
│   │   ├── modules/               # Egern 模块（*.yaml，重写 / 去广告 / MITM / DNS 等）
│   │   └── scripts/               # Egern 脚本（*.js）
│   ├── rules/                     # 跨客户端复用的自定义分流规则集（.list / .yaml）
│   │   ├── direct.list            # 自定义直连规则
│   │   ├── proxy.list             # 自定义代理规则
│   │   └── reject.list            # 自定义拦截 / 去广告规则
│   └── scripts/                   # 公共代理脚本（Sub-Store 脚本、规则同步/渲染脚本等）
├── apps/                          # 常用软件与开发环境配置
│   ├── README.md                  # 目录组织与软链/脱敏说明
│   ├── shell/                     # Shell 与命令行工具配置（zsh、starship、tmux 等）
│   ├── git/                       # Git 配置（.gitconfig、.gitignore_global）
│   ├── terminal/                  # 终端配置（Ghostty、iTerm2、WezTerm、Alacritty 等）
│   ├── editor/                    # 编辑器配置（VS Code、Cursor、Neovim、Zed 等）
│   └── macos/                     # macOS 桌面应用配置与清单（Brewfile、Raycast、Karabiner 等）
├── docker/                        # Docker Compose 模版与服务编排
│   ├── README.md                  # Compose 模版规范与使用方式
│   ├── _template/                 # 新服务基础模版（compose.yaml + .env.example）
│   └── stacks/                    # 按服务或场景拆分的具体 Compose 栈
├── scripts/                       # 仓库级工具脚本（一键软链、模板渲染、备份恢复等）
└── local/                         # 本地私有目录（除 README.md 外全部被 Git 忽略）
```

## 安全与脱敏规范

1. **禁止提交敏感信息**：订阅链接（含 token）、节点密码/UUID、Egern MITM CA 证书私钥（`.p12`/`.pem`）、FlClash 完整备份包（`.zip`）、SSH 私钥、API Token 与数据库密码一律不入库。
2. **模板与本地配置分离**：
   - 可提交的脱敏模板使用占位符（如 `proxy/egern/profiles/default.yaml` 使用 `__SUB_STORE_URL__`）或 `*.example.*` 命名（如 `.env.example`）。
   - 本机实际使用的含密配置放入 `local/`，或命名为 `*.local.*`（如 `flclash.local.yaml`、`egern.local.yaml`、`compose.override.yaml`），均已自动忽略。
3. **运行产物与数据卷不入库**：Mihomo GeoIP/GeoSite 数据库、`.mrs` 二进制规则集、`cache.db`、`proxy-providers/`、应用历史/缓存以及 `docker/**/data/`、`docker/**/volumes/` 均已默认忽略。
