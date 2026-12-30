# SpacemiT Robot SDK Manifest

本仓库为 SpacemiT Robot SDK 的 [repo](https://gerrit.googlesource.com/git-repo) manifest 配置，用于统一管理多仓库代码的拉取与同步。

## 前置要求

- Ubuntu/Debian 系统
- repo

```bash

sudo apt update
sudo apt install repo
```

## 初始化工作空间

以下机器人交互示例使用 GitHub。MPP 指向 GitHub 的 `spacemit-com/mpp`，其他项目按各自的 remote 解析。

```bash
mkdir spacemit_robot
cd spacemit_robot


# 方式一：使用GitHub
repo init -u https://github.com/spacemit-robotics/manifest.git -b main -m default.xml
repo sync -j4
repo start robot-dev --all

# 方式二：使用Gitee：

repo init -u https://gitee.com/spacemit-robotics/manifest.git -b main -m default.xml
repo sync -j4
repo start robot-dev --all
```


## Microchick 轮腿机器人

默认工作区包含 Microchick。仅构建小鸡时，可在空目录同步 `core,microchick`。K1 MUSE Pi Pro 使用独立目标。

```bash
repo init -u https://github.com/spacemit-robotics/manifest.git -b main -g core,microchick
repo sync -j4
source build/envsetup.sh
lunch k1-muse-pipro-microchick
m
```

应用位于 `application/native/microchick`。首次构建需要联网获取模型和 Python 驱动。构建后在 K1 上运行 `output/rootfs/bin/microchick-check status`，按应用目录的 `docs/bringup.md` 完成本机标定。构建不会启动服务或使能电机。

## 按需同步语音组件

在新的工作目录中选择 `core,voicekit` 可拉取构建工具、目标配置、VoiceKit、音频以及 ASR、TTS、VAD、KWS 和声纹。模型权重单独准备。完整的默认工作区也包含这些组件。

```bash
repo init -u https://github.com/spacemit-robotics/manifest.git -b main -g core,voicekit
repo sync -j4
source build/envsetup.sh
cd components/voice_kit
mm --with-deps
```

组件按包构建，无需执行 `lunch`。首次构建用 `--with-deps` 编译音频和语音模型组件，之后只改 VoiceKit 时用 `mm` 即可。在 K3 上构建后，可以在 SDK 根目录运行 `output/staging/bin/voicekit-cli asr models` 检查可用预设。

## Omni Agent 智能组件

默认工作区、`core,omni_agent` 和 `go2-agent` 组都将 `omni-agent` 的 `main` 分支检出到 `components/omni_agent`。需要语音服务时可追加 `voicekit` 组。机器人应用负责提供机型配置并接入 `body/1`，组件本身不依赖特定机型。

在空目录中单独同步并构建 Omni Agent。组件使用 `mm` 单包构建，无需执行 `lunch`。

```bash
repo init -u https://github.com/spacemit-robotics/manifest.git -b main -g core,omni_agent
repo sync -j4
source build/envsetup.sh
cd components/omni_agent
mm
```

生成的 wheel 位于 SDK 根目录下的 `output/staging/share/omni-agent/wheels/`。构建不会启动语音服务或机器人。

安装 wheel 时，pip 还需从包源或本地缓存获取依赖。离线安装前请备齐依赖包。例如，Bianbu 4.0.8 的系统包 `httpcore 1.0.9` 要求 `h11 >= 0.16`。如果系统只有 `h11 0.14`，请在虚拟环境中安装新版 h11。

### Go2 整机

`go2-agent` 组包含 Go2 运控、外设、VoiceKit、Omni Agent、Intent 和双目导航。导航入口在 `middleware/ros2/slam/spacemit-vslam`，包含相机、VSLAM、PCT 全局规划和 SCAN 局部规划。只使用运控时也用这个组和同一个构建目标。

```bash
repo init -u https://github.com/spacemit-robotics/manifest.git -b main -g go2-agent
repo sync -j4
source build/envsetup.sh
lunch k3-com260-unitree-go2
m -j2
```

首次构建校验运控策略和 Go2 专用的 `laya-go2-pilot-q-v1`。安装后用 `go2-agent check --prepare-audio` 准备语音资源。按需准备导航模型、设备标定和场地地图。编译和安装不会启动机器人或导航。详见 [Go2 Agent 使用指南](https://github.com/spacemit-robotics/unitree-go2/blob/main/docs/omni-agent.md)。

默认工作区、`model_zoo` 和 `go2-agent` 组都将 Intent 检出到 `components/model_zoo/intent`。只需要 Intent 源码时可选 `model_zoo_intent` 组。

## 项目结构

```bash
spacemit_robot
.
├── application
│   ├── native
│   │   └── microchick
│   └── ros2
│       └── unitree-go2
├── build
├── components
│   ├── agent_tools
│   │   └── mcp
│   ├── model_zoo
│   │   ├── asr
│   │   ├── intent
│   │   ├── kws
│   │   ├── llm
│   │   ├── tts
│   │   ├── vad
│   │   ├── vision
│   │   └── voiceprint
│   ├── omni_agent
│   ├── voice_kit
│   ├── multimedia
│   │   ├── audio
│   │   └── mpp
│   ├── slam
│   │   ├── spacemit_mapping
│   │   └── spacemit_vslam
│   └── peripherals
│       ├── imu
│       ├── key
│       ├── lidar
│       ├── light_sensor
│       ├── misc_io
│       ├── motor
│       └── nfc
├── scripts
└── target
```
