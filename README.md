# SpacemiT Robotics

本群组按 SDK 工作区目录组织机器人组件、应用和构建工具。入口见 [manifest](https://gitlab.dc.com:8443/robotics/manifest/-/tree/private)，构建配置见 [target](https://gitlab.dc.com:8443/robotics/target/-/tree/main)。

## 环境准备

在 Linux/Bianbu 环境安装工具，并为 GitLab 账号配置 SSH 公钥：

```bash
sudo apt update
sudo apt install -y git git-lfs repo build-essential cmake pkg-config jq
git lfs install
```

## 下载 SDK

```bash
mkdir -p ~/workspace/spacemit-robot
cd ~/workspace/spacemit-robot
repo init -u ssh://git@gitlab.dc.com/robotics/manifest.git -b private --git-lfs
repo sync -j4
repo start main --all
```

`-b private` 选择 manifest 的内网清单；各代码仓仍使用 `main`，`repo start main --all` 创建本地跟踪分支。内部开发在目标仓库创建 `dev_xxx`。

## 在板端编译

在目标板的 Linux/Bianbu 环境中执行：

```bash
cd ~/workspace/spacemit-robot
source build/envsetup.sh
lunch
m
```

`lunch` 选择板卡和产品配置，`m` 编译所选产品。

单独编译模块时，在同一终端中进入包目录，例如：

```bash
cd "$SROBOTIS_ROOT/components/model_zoo/vad"
mm
```

`mm` 编译当前组件。详细用法见 [构建说明](https://gitlab.dc.com:8443/robotics/build/-/blob/main/README.md)。

## 分支流程

| 分支 | 用途 |
| --- | --- |
| `main` | 默认分支，受保护；代码仓跟随 GitHub `main` 定期同步，作为项目基线。 |
| `k1_customer_xxx` | 从 `main` 的固定提交分叉，维护客户定制。 |
| `private` | 私有库源码维护或 manifest 内网清单；库源码仅内部保存，对外发布构建产物。 |
| `dev_xxx` | 内部功能开发；稳定后选择可公开的提交，通过 GitHub PR 合入。 |

```mermaid
flowchart LR
    GH["GitHub main"] -->|定期同步| MAIN["GitLab main（默认、受保护）"]
    MAIN -->|固定提交分叉| CUSTOMER["k1_customer_xxx"]
    MAIN --> PRIVATE["private（库源码）"]
    MAIN --> DEV["dev_xxx"]
    PRIVATE -->|构建并对外发布| LIB["库产物"]
    DEV -->|挑选可公开的稳定提交| CLEAN["GitHub feat/fix 分支"]
    GH -->|从最新 main 新建干净分支| CLEAN
    CLEAN -->|PR 审查与合并| GH
```

在需要修改的模块中，从已选定的 `main` 基线创建开发分支，例如：

```bash
cd "$SROBOTIS_ROOT/components/model_zoo/vad"
git switch -c dev_xxx main
```

客户项目只在发生定制的仓库中创建 `k1_customer_xxx`；通过客户 manifest 固定所有仓库的提交 SHA，未修改的仓库继续使用基线 SHA。定制变更和可复用修复按需通过内部 MR 评审，纳入对应客户或 `private` 分支。

对外 PR 一律从最新 GitHub `main` 新建干净的 `feat/*` 或 `fix/*` 分支，选择性 cherry-pick 经确认可公开的提交，并检查提交历史和最终 diff。客户和 `private` 分支的历史不直接推送到 GitHub。

已确认属于公开代码的 bugfix，直接提交 GitHub PR；合入后再同步到内部 `main`，并按需回移到客户或 `private` 分支。
