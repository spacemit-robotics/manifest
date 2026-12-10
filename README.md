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
| `k1_customer_xxx` | 从 `main` 的固定提交分叉；公共改动回流 GitHub，私有源码同步到 `private`。 |
| `private` | 维护私有库源码，构建库产物并发布到 GitHub `main`；manifest 仓用于内网清单。 |
| `dev_xxx` | 内部功能开发；稳定后选择可公开的提交，通过 GitHub PR 合入。 |

```mermaid
flowchart TB
    GH["GitHub main"] -->|定期同步| MAIN["GitLab main（默认、受保护）"]
    MAIN -->|固定提交分叉| CUSTOMER["k1_customer_xxx"]
    MAIN --> PRIVATE["private（库源码）"]
    MAIN --> DEV["dev_xxx"]
    CUSTOMER -->|可公开发布的公共改动| PR["GitHub PR 分支"]
    CUSTOMER -->|私有源码同步| PRIVATE
    PRIVATE -->|构建库文件与公开头文件| LIB["二进制库 / 公开头文件"]
    LIB -->|提交库产物发布 PR| PR
    DEV -->|可公开的稳定改动| PR
    GH -->|"明确缺陷修复 / 已验证功能<br/>可直接 PR"| PR
    PR -->|PR 审查与合并| GH
```

在需要修改的模块中，从已选定的 `main` 基线创建开发分支，例如：

```bash
cd "$SROBOTIS_ROOT/components/model_zoo/vad"
git switch -c dev_xxx main
```

客户项目只在发生定制的仓库中创建 `k1_customer_xxx`，通过 manifest 固定各仓库的提交 SHA。客户改动按发布方式回流：

- **公共代码**：选择可公开、可复用且验证稳定的提交，通过 GitHub PR 合入 `main`。
- **私有源码**：通过内部 MR 同步到 `private`，构建二进制库（如 `.so`、`.a`）和公开头文件，再通过产物发布 PR 合入 GitHub `main`。

库版本应对应内部源码 tag 或提交 SHA，便于定位发布来源。

对外 PR 从最新 GitHub `main` 新建干净分支：公共代码只挑选可公开的提交，库发布只提交二进制库、公开头文件和版本信息。合入后再同步回内部 `main`。

已确认且可公开的缺陷修复、验证完成的新功能，可以直接提交 GitHub PR；合入后再同步到内部 `main`，并按需回移到客户或 `private` 分支。
