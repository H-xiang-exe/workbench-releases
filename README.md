# WorkBench · 个人工作台

把每天要做的事、要催的人、随手想到的点子放在一处；AI 每天早上帮你理一遍、晚上帮你起草日报；读取你的飞书消息、日程和会议纪要，挑出需要你处理的事。

每个人部署一套自己的，数据只在你自己的服务器上。这个仓库只提供安装包和更新，不含源码。

## 安装

### 装在服务器上（推荐）

需要一台 Ubuntu 24.04 及以上的服务器（2 核 4 GB 够用），用 root 执行：

```bash
curl -fsSL https://github.com/H-xiang-exe/workbench-releases/releases/latest/download/install.sh | sudo bash
```

然后在浏览器打开安装结束时显示的设置链接，设置访问口令后直接进入工作台。飞书等功能进入后在「设置」里配置。

服务器下载 GitHub 文件失败时，可以把 `install.sh` 和 `workbench.tar.gz` 拷到服务器上，执行 `sudo bash install.sh --file workbench.tar.gz`。

### 装在自己的 Mac 上

不需要 sudo、不需要 Homebrew：

```bash
curl -fsSL https://github.com/H-xiang-exe/workbench-releases/releases/latest/download/install-mac.sh | bash
```

装好后会自动打开 http://localhost:3100 ，设置访问口令后直接进入。Mac 合盖睡眠时定时任务（早间摘要、推送、飞书同步）不运行，唤醒后补上；也只有这台 Mac 能访问。详见 [使用说明.md](使用说明.md)。

### 装在没有 sudo 的 Linux 上（多人共用的服务器）

全部装在自己的 home 目录，不需要 sudo、不建系统账户：

```bash
curl -fsSL https://github.com/H-xiang-exe/workbench-releases/releases/latest/download/install-user.sh | bash
```

程序只监听服务器本机，用 SSH 隧道访问；安装结束时会显示隧道命令和设置链接。

## 更新

Mac 和没有 sudo 的 Linux 上运行 `workbench-update`（不需要 sudo）。用 root 安装的服务器上：


```bash
sudo workbench-update          # 更新到最新版本
sudo workbench-update --check  # 只看有没有新版本
sudo workbench-update v1.0.0   # 安装指定版本（回退）
```

更新前会自动备份数据库；新版本启动失败时自动回滚到原来的版本和数据。工作台「设置」页底部会显示当前版本，有新版本时会提示。

## 使用说明

功能用法，以及配置飞书登录、飞书推送、读取飞书消息、Claude API 的步骤，见 [使用说明.md](使用说明.md)。

## 配置文件

`/opt/workbench/.env`，修改后执行 `sudo systemctl restart workbench` 生效。**不要修改 `APP_SECRET`**。
