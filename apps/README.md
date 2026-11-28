# App Configurations

本目录用于存放日常软件与开发工具的配置文件。

## 目录约定

已预置常见分类目录，也可直接按具体应用名在 `apps/` 下建子目录（例如 `apps/zsh/`、`apps/ghostty/`、`apps/karabiner/`），方便配合 GNU Stow 或 `scripts/` 中的软链脚本管理：

- `shell/`：`.zshrc`、aliases、`starship.toml`、`tmux.conf` 等
- `git/`：`.gitconfig`、`.gitignore_global`（邮箱/签名密钥等私有项可用 `includeIf` 引入 `.gitconfig.local`）
- `terminal/`：Ghostty、iTerm2、WezTerm、Alacritty 等终端配置
- `editor/`：VS Code / Cursor（`settings.json`、`keybindings.json`）、Neovim、Zed 等
- `macos/`：`Brewfile`、Karabiner-Elements、Raycast、AeroSpace、Rime 等桌面软件配置

## 安全提醒

- 切勿提交包含账号 Token、API Key、SSH 私钥或浏览/命令历史的配置文件。
- 需要区分机器或包含个人敏感项的配置，拆分为 `*.local.*`（已由 `.gitignore` 忽略）。
