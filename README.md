# Awesome Dive [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

按用途查找 [OpenAI Skydive](https://openai.com/index/meet-skydive/) 生态项目，从桌面语音控制到机器人仿真。

**457** 个项目 · **12** 个分类 · **30** 个精选 · 快照 2026-12-16 UTC

[分类导航](#分类导航) · [许可与最近推送](INDEX.md) · [官方使用指南](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)

![457 个项目分布在 12 个分类，其中 30 个精选，更新于 2026-12-16](overview.svg)

## 分类导航

- [机器人与仿真 · 25](#机器人与仿真)　/　[非官方客户端 · 7](#非官方客户端)　/　[调用与集成 · 21](#调用与集成)　/　[语音与无障碍 · 22](#语音与无障碍)
- [远程控制 · 16](#远程控制)　/　[辅助工具 · 17](#辅助工具)　/　[桌面替代实现 · 242](#桌面替代实现)　/　[移动端替代实现 · 14](#移动端替代实现)
- [同类能力插件 · 36](#同类能力插件)　/　[应用与工作流 · 14](#应用与工作流)　/　[评测与技术分析 · 17](#评测与技术分析)　/　[专题与案例库 · 26](#专题与案例库)

每格一个项目，颜色表示主语言，◆ 表示精选。按图中从左到右、从上到下的顺序浏览下表，组内精选优先，再按星数排序。

下载[项目分布图](overview.svg)并用浏览器打开，悬停可看简介，点击可访问仓库。

用 `Ctrl+F` 或 `⌘F` 搜索仓库名和用途。「未复核」表示初步收录，「待复查」表示沿用上次取得的数据。

## 机器人与仿真

机器人任务、控制界面与演示环境 · **25** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [ShengqianChen/Skydive-Humanoid](https://github.com/ShengqianChen/Skydive-Humanoid) | 通过浏览器操控 MuJoCo 中的 Unitree G1，把饮料罐放入抽屉或移到指定位置。 | 🟦 Python | 12 |
| ◆ [Liang-ZX/SkyDive-RUA-DexJoCo](https://github.com/Liang-ZX/SkyDive-RUA-DexJoCo) | 用屏幕观察和键盘动作探索 DexJoCo 灵巧手任务。 | 🟦 Python | 4 |
| ◆ [Hooraydaydayup/skydive2robot](https://github.com/Hooraydaydayup/skydive2robot) | 在 RoboDojo 仿真中用三路相机和屏幕按钮操作 ARX X5 双臂。 | 🟦 Python | 2 |
| ◆ [FBddcz/Embodied-RUA-Skydive](https://github.com/FBddcz/Embodied-RUA-Skydive) | 为 MuJoCo、LIBERO 和 DexJoCo 提供可换任务的机器人操作界面。 | 🟦 Python | 1 |
| [DAGroup-PKU/PyRUA-Lean](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Skydive) | 在 Skydive 分支提供多相机机器人控制界面。 | 🟦 Python | 507 |
| [swirl-uk/BiGym2](https://github.com/swirl-uk/BiGym2) | 在 BiGym 2 中用网页按钮操作仿真人形机器人。 | 🟦 Python | 96 |
| [HexaFuture/SkyRUA](https://github.com/HexaFuture/SkyRUA) | 探索如何把电脑操作任务迁移到机器人操作。 | 🟦 Python | 14 |
| [phy17/RoboSky](https://github.com/phy17/RoboSky) | 将流式多模态交互用于已有视觉语言动作策略。 | 🟦 Python | 14 |
| [vegetabledogzy/robo-panda](https://github.com/vegetabledogzy/robo-panda) | 由 Awesome Skydive Robotics 收录的 Panda 并行网页操作基准。 | 🟩 JavaScript | 14 |
| [619lyz/skydive-in-robotics](https://github.com/619lyz/skydive-in-robotics) | 通过双视角视频和屏幕控件测试机械臂操作。 | 🟩 JavaScript | 11 |
| [Intelligent-Interaction/RoboTenon](https://github.com/Intelligent-Interaction/RoboTenon/tree/main/extensions/robots/skydive_anything/galbot_g1) | 在 skydive\_anything 扩展中提供 Galbot G1 控制台。 | 🟦 Python | 6 |
| [Roboparty/skydive-RUA](https://github.com/Roboparty/skydive-RUA) | 用可替换的视觉模块探索仿真机器人的异步控制。 | 🟦 Python | 4 |
| [lllllllama/SkyGen](https://github.com/lllllllama/SkyGen) | 支持并行双臂示教采集，项目列出 Skydive 为灵感来源。 | 🟦 Python | 2 |
| [by-luckk/skydive-robot-harness](https://github.com/by-luckk/skydive-robot-harness) | 为 RoboDojo 提供 Skydive 操作环境。 | 🟦 Python | 1 |
| [gulucaptain/skydive-GUI](https://github.com/gulucaptain/skydive-GUI) | 用主相机、腕部相机和指尖触觉热图观察仿真抓放。 | 🟩 JavaScript | 1 |
| [monicaffy108-alt/skylive-so-arm101](https://github.com/monicaffy108-alt/skylive-so-arm101) | 面向 SO-ARM101 机械臂的网页控制界面。 | 🟦 Python | 1 |
| [MuQY1818/Skydive-Robot-Use](https://github.com/MuQY1818/Skydive-Robot-Use) | 在 MuJoCo 中用 Panda 臂分拣方块或开微波炉门。 | 🟦 Python | 1 |
| [Andrea010725/Skydive-CoDriver](https://github.com/Andrea010725/Skydive-CoDriver) | 在 CARLA 中探索全双工驾驶辅助。 | 🟦 Python | 0 |
| [HaochengWang23/SkydiveLab](https://github.com/HaochengWang23/SkydiveLab) | 通过相机视图和仪器界面操作科学实验任务，提供 Skydive 演示和运行记录。 | 🟦 Python | 0 |
| [Hu-xiao-max/robot\_skydive](https://github.com/Hu-xiao-max/robot_skydive) | 通过网页操作 MuJoCo 中的机械臂。 | 🟦 Python | 0 |
| [jimmy-h16/skydive-robot-use-agent-interface](https://github.com/jimmy-h16/skydive-robot-use-agent-interface) | 带相机反馈和软件模拟器的机器人控制面板。 | 🟦 Python | 0 |
| [jinjjm/graspdock](https://github.com/jinjjm/graspdock) | 在 MuJoCo 中尝试 G1 灵巧手或夹爪抓取。 | 🟦 Python | 0 |
| [ryanrahman27/taku-live](https://github.com/ryanrahman27/taku-live) | 通过同一个面板给仿真 Taku 机器人分派技能。 | 🟦 Python | 0 |
| [synsis/StreamRUA](https://github.com/synsis/StreamRUA) | 面向三维操作任务的流式机器人指令实验。 | 🟦 Python | 0 |
| [tzhazuma/agentic-sim2real-repro](https://github.com/tzhazuma/agentic-sim2real-repro) | 提供离线机器人操作评测示例。 | 🟦 Python | 0 |

[↑ 返回分类导航](#分类导航)

## 非官方客户端

直接连接 Skydive 服务的第三方客户端 · **7** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) | 面向 Linux、Windows 和 Android 的非官方 Skydive 客户端，与同名的独立实现分属不同项目。 | 🟨 Rust | 59 |
| ◆ [OttoOps/opendyv](https://github.com/OttoOps/opendyv) | 用 Rust 构建跨平台客户端，支持 Linux、Windows 和 macOS。 | 🟨 Rust | 17 |
| [ItayCohen-Prog/skydive-omarchy](https://github.com/ItayCohen-Prog/skydive-omarchy) | 面向 Omarchy 和 Hyprland 的非官方客户端。 | 🟨 Rust | 1 |
| [ovehbe/freefall-android](https://github.com/ovehbe/freefall-android) | 面向 Android 的独立非官方客户端。 | 🟪 Kotlin | 0 |
| [rasyidrafi/rawroute](https://github.com/rasyidrafi/rawroute) | 提供实验性 Skydive 连接方式。 | 🟩 TypeScript | 0 |
| [rasyidrafi/rawroute-deployment](https://github.com/rasyidrafi/rawroute-deployment) | 为 RawRoute 的实验性客户端提供部署配置。 | 🟦 Python | 0 |
| [RestartFU/freefall](https://github.com/RestartFU/freefall) | 面向 Android 的非官方实时客户端。 | 🟨 Rust | 0 |

[↑ 返回分类导航](#分类导航)

## 调用与集成

从 MCP、命令行或编程助手把任务交给 Skydive · **21** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [Envious-Labs-LLC/skydive-skill](https://github.com/Envious-Labs-LLC/skydive-skill) | 把 Claude Code 中的桌面任务交给 Skydive，结果返回同一段对话。 | 🟦 Python | 24 |
| ◆ [1510207073/skydive-bridge](https://github.com/1510207073/skydive-bridge) | 通过 MCP 从 Codex 向 Mac 上的 Skydive 分派任务并核对结果。 | 🟦 Python | 2 |
| ◆ [Wangnov/skydive-cli](https://github.com/Wangnov/skydive-cli) | 用命令行或技能从本地程序调用 Mac 上的 Skydive。 | 🟪 HTML | 2 |
| [YuhuaJiang2002/HarnessMM](https://github.com/YuhuaJiang2002/HarnessMM) | 提供 Mac 上的 Skydive 集成和工作流。 | 🟦 Python | 331 |
| [charlieyou/cyai](https://github.com/charlieyou/cyai) | 包含 driving-skydive 技能及其参考资料。 | 🟩 TypeScript | 2 |
| [fivetaku/bungee](https://github.com/fivetaku/bungee) | 面向 Claude Code 的会话管理插件，项目标为开发中。 | ⬜ — | 2 |
| [SelinLee/tokcat](https://github.com/SelinLee/tokcat) | 从命令行打开 Skydive 输入框并分配任务。 | 🟧 Swift | 2 |
| [Kirakila7/uu-computer-use](https://github.com/Kirakila7/uu-computer-use) | 通过远程桌面将 Mac 上的 Skydive 接到另一台电脑。 | 🟦 Python | 1 |
| [zaiqltd/skydive-mcp](https://github.com/zaiqltd/skydive-mcp) | 让 MCP 客户端将任务发送给 ChatGPT 中的 Skydive。 | 🟦 Python | 1 |
| [21ar/skydive](https://github.com/21ar/skydive) | 将本地智能体的桌面任务转交给 Skydive。 | 🟧 Swift | 0 |
| [bryanlin850/Jumpmaster](https://github.com/bryanlin850/Jumpmaster) | 提供 macOS 上的 MCP 任务委托接口。 | 🟧 Swift | 0 |
| [Cuizi7/skydive-skill](https://github.com/Cuizi7/skydive-skill) | 让编程助手操作 Mac 应用并回收简短报告。 | 🟧 Swift | 0 |
| [DavidHooper/skydive-skill-macos](https://github.com/DavidHooper/skydive-skill-macos) | 为 Codex 提供 macOS 端 Skydive 技能。 | 🟦 Python | 0 |
| [Eileenes/skydive-control](https://github.com/Eileenes/skydive-control) | 将 Mac 上的 Skydive 封装为智能体可调用的工具。 | 🟦 Python | 0 |
| [gulbaki/skydive-mcp](https://github.com/gulbaki/skydive-mcp) | 默认需用户确认的实验性 MCP 服务。 | 🟧 Swift | 0 |
| [La5zY/multi-harness-hub](https://github.com/La5zY/multi-harness-hub) | 提供手动交接对话给 Skydive 的协作流程。 | 🟩 JavaScript | 0 |
| [nullarch/skydive-mcp](https://github.com/nullarch/skydive-mcp) | 把终端中的任务发给 Skydive，再取回状态。 | 🟧 Swift | 0 |
| [octer-ai/skydive\_worker](https://github.com/octer-ai/skydive_worker) | 在 Mac 上从飞书接收任务并交给 Skydive。 | 🟦 Python | 0 |
| [PallavAg/skydive-mac-cli](https://github.com/PallavAg/skydive-mac-cli) | 从终端调用 Mac 端 Skydive 的命令行工具。 | 🟧 Swift | 0 |
| [wangyuxinwhy/skydive-cli](https://github.com/wangyuxinwhy/skydive-cli) | 在命令行调用 Skydive 执行桌面操作。 | 🟧 Swift | 0 |
| [wuwe1/toolkits](https://github.com/wuwe1/toolkits) | 将本地文本或命令输出送入正在运行的会话。 | 🟧 Swift | 0 |

[↑ 返回分类导航](#分类导航)

## 语音与无障碍

唤醒、听写、回复朗读与手语输入 · **22** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [bdjben/Skydive-Speech](https://github.com/bdjben/Skydive-Speech) | 在 Mac 上朗读 Skydive 的屏幕回复。 | ⬜ — | 8 |
| ◆ [wjayesh/skywake](https://github.com/wjayesh/skywake) | 通过本地唤醒词启动 Skydive 语音会话。 | 🟪 Objective-C++ | 2 |
| ◆ [sidhanshumonga/opensignbridge](https://github.com/sidhanshumonga/opensignbridge) | 将手语转成文字，发送到 Skydive 等 Mac 应用。 | 🟧 Swift | 1 |
| [DaxYang-03/AlwaysDive](https://github.com/DaxYang-03/AlwaysDive) | 在本地筛选唤醒指令，把后续语音转交给 Skydive。 | 🟧 Swift | 8 |
| [jnsahaj/skydive-wake](https://github.com/jnsahaj/skydive-wake) | 菜单栏开关与唤醒词。 | 🟧 Swift | 2 |
| [aipojing/SkydiveRelay](https://github.com/aipojing/SkydiveRelay) | 按需唤醒并在沉默时停止收听。 | 🟧 Swift | 1 |
| [BMC-INC/buddy-voice](https://github.com/BMC-INC/buddy-voice) | 菜单栏中的本地回复朗读工具。 | 🟧 Swift | 1 |
| [casperamy/hey-skydive](https://github.com/casperamy/hey-skydive) | 用语音指令重新开启 Mac 上的语音会话。 | 🟪 Objective-C++ | 1 |
| [ethangoble/wispr-flow-for-skydive-old](https://github.com/ethangoble/wispr-flow-for-skydive-old) | 配合 Wispr Flow 实现按键听写。 | 🟧 Swift | 1 |
| [szhjia/skydive-voice](https://github.com/szhjia/skydive-voice) | macOS 语音通知工具。 | 🟩 JavaScript | 1 |
| [wjayesh/skyvoice](https://github.com/wjayesh/skyvoice) | 用本地语音合成朗读屏幕上的回复。 | 🟪 Objective-C++ | 1 |
| [autonom-ia/voz-skydive](https://github.com/autonom-ia/voz-skydive) | 为 Skydive 增加语音输出。 | 🟪 Objective-C | 0 |
| [bhbmaster/skydive-reader](https://github.com/bhbmaster/skydive-reader) | 为 Skydive 和 Codex 的书面回复提供本地朗读。 | 🟧 Swift | 0 |
| [chrisjay629/skydive-reader](https://github.com/chrisjay629/skydive-reader) | 在 Mac 上读取并朗读屏幕回复。 | 🟧 Swift | 0 |
| [herrkaefer/Whoosh](https://github.com/herrkaefer/Whoosh) | 在 macOS 菜单栏朗读文本。 | 🟧 Swift | 0 |
| [KleinDokja23/Skydive-voice](https://github.com/KleinDokja23/Skydive-voice) | 使用系统声音朗读会话回复。 | 🟧 Swift | 0 |
| [Lovomi100/SkyVoice](https://github.com/Lovomi100/SkyVoice) | 用功能键启动和停止语音交互。 | 🟧 Swift | 0 |
| [Mpayro/skydive-talk-to-me](https://github.com/Mpayro/skydive-talk-to-me) | 让 Skydive 在工作时读出回复。 | 🟧 Swift | 0 |
| [occcat/hi-skydive](https://github.com/occcat/hi-skydive) | 用自定义唤醒词开启会话。 | 🟧 Swift | 0 |
| [priyank003/echo-for-skydive](https://github.com/priyank003/echo-for-skydive) | 在 Mac 上朗读简短回答。 | ⬜ — | 0 |
| [SunguochaoYeepay/orca-voice](https://github.com/SunguochaoYeepay/orca-voice) | 为 Orca 提供类似 Skydive 的语音输入方式。 | 🟩 TypeScript | 0 |
| [xiayulxy/dive-longer](https://github.com/xiayulxy/dive-longer) | 按住按键听写，松开后再检查文字。 | 🟧 Swift | 0 |

[↑ 返回分类导航](#分类导航)

## 远程控制

从另一台设备连接或操作桌面 · **16** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [kisara115522/Skydive-Mobile](https://github.com/kisara115522/Skydive-Mobile) | 在 Android 手机上查看 Mac 画面，点按或说话操控。 | 🟧 Swift | 3 |
| ◆ [tuzengji/Phone2Skydive](https://github.com/tuzengji/Phone2Skydive) | 用 iPhone 上的 Safari 给 Mac 发任务、跟踪进度并叫停。 | 🟩 TypeScript | 1 |
| [joeblau/shortreel](https://github.com/joeblau/shortreel) | 在 Mac 上集中查看手机屏幕，包含 Skydive 示例。 | 🟧 Swift | 18 |
| [zaiqltd/palm](https://github.com/zaiqltd/palm) | 在手机上录音，把任务交给 Mac。 | 🟩 JavaScript | 9 |
| [ayush-goyal/otoni](https://github.com/ayush-goyal/otoni) | 用 iPhone 将口述指令转交给 Mac 上的 Skydive。 | 🟧 Swift | 3 |
| [honzasanford-vangst/skydive-remote](https://github.com/honzasanford-vangst/skydive-remote) | 从 iPhone 向 Mac 上的 Skydive 发语音指令。 | 🟧 Swift | 1 |
| [MadSuleiman/wingsuit](https://github.com/MadSuleiman/wingsuit) | 为远程 Mac 转送麦克风输入并控制语音会话。 | 🟩 JavaScript | 1 |
| [Slldyd2077/LumaDesk](https://github.com/Slldyd2077/LumaDesk) | 面向人与桌面智能体的远程桌面。 | 🟩 JavaScript | 1 |
| [DaniyalMughal1/moonlid](https://github.com/DaniyalMughal1/moonlid) | 通过移动设备传递语音并接管桌面。 | 🟧 Swift | 0 |
| [ddrager/dive-bar](https://github.com/ddrager/dive-bar) | 用 BUSY Bar 控制语音会话并查看使用量。 | 🟧 Swift | 0 |
| [kamihicouki/skydive-remote](https://github.com/kamihicouki/skydive-remote) | 从 Android 或 Android Auto 连接 macOS 主机。 | 🟪 Kotlin | 0 |
| [pettiboy/SkyDrive](https://github.com/pettiboy/SkyDrive) | 连接后可在远端开启 Skydive。 | 🟪 C++ | 0 |
| [tpos8/MacRemote](https://github.com/tpos8/MacRemote) | Android 与 Mac 间的远程操作原型，上游说明会话状态为模拟。 | 🟪 Kotlin | 0 |
| [xinna2001/pocket-mac-hud](https://github.com/xinna2001/pocket-mac-hud) | 面向远程 Mac 的随身操作与语音配置说明。 | 🟦 Python | 0 |
| [yzx96728-alt/Jarvis-X](https://github.com/yzx96728-alt/Jarvis-X) | 通过远程语音协作接入 Skydive。 | 🟦 Python | 0 |
| [zorkary/walkeytalkey](https://github.com/zorkary/walkeytalkey) | 为两台 Mac 提供远程听写和按键对讲。 | ⬜ — | 0 |

[↑ 返回分类导航](#分类导航)

## 辅助工具

用量、权限、隐私与窗口管理 · **17** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [sands321/curtain](https://github.com/sands321/curtain) | 为屏幕共享和桌面智能体提供隐私遮挡。 | 🟪 HTML | 0 |
| ◆ [saphid/skydive-usage](https://github.com/saphid/skydive-usage) | 用 macOS 小组件或终端查看 Skydive 和 Codex 的剩余用量。 | 🟧 Swift | 0 |
| [mu-sec/wechat-computer-use-fix](https://github.com/mu-sec/wechat-computer-use-fix) | 处理 Mac 上微信窗口的截屏兼容性问题。 | 🟪 Shell | 3 |
| [caezium/computer-use-monitor](https://github.com/caezium/computer-use-monitor) | 观察电脑操作会话并提供退出入口。 | 🟧 Swift | 1 |
| [adbarc92/agent-ux](https://github.com/adbarc92/agent-ux) | 为可操作网页提供界面组件、审查工具与 WebMCP 连接。 | 🟩 TypeScript | 0 |
| [AnCoSONG/anti-skydive](https://github.com/AnCoSONG/anti-skydive) | 检测异常快速的界面操作事件。 | 🟪 Kotlin | 0 |
| [BuiltByJL/skydive-memory](https://github.com/BuiltByJL/skydive-memory) | 把本地项目规则整理成可用的任务上下文。 | 🟧 Swift | 0 |
| [ChaosRealmsAI/skydive-timer](https://github.com/ChaosRealmsAI/skydive-timer) | 菜单栏快捷入口、浮动计时器和用量显示。 | 🟧 Swift | 0 |
| [chrisjo-dev/skydive-focus-shortcut](https://github.com/chrisjo-dev/skydive-focus-shortcut) | 快捷键聚焦 Skydive 输入框。 | ⬜ — | 0 |
| [danksluker-alt/Watson](https://github.com/danksluker-alt/Watson) | 在 Mac 顶部集中显示桌面智能体的活动。 | 🟩 TypeScript | 0 |
| [ddrager/homebrew-tap](https://github.com/ddrager/homebrew-tap) | 提供 Dive Bar 的 Homebrew 安装配方。 | 🟪 Ruby | 0 |
| [depletionmode/omarchy-freefall-plugin](https://github.com/depletionmode/omarchy-freefall-plugin) | 为 Omarchy 提供非官方客户端的菜单栏入口。 | 🟦 Python | 0 |
| [liuruihan123/AISentinelTray](https://github.com/liuruihan123/AISentinelTray) | 在桌面上识别并暂停正在运行的智能体。 | 🟦 Python | 0 |
| [numoru-ia/agente-escritorio-mac-check](https://github.com/numoru-ia/agente-escritorio-mac-check) | 检查 Mac 上现有的屏幕和辅助功能授权。 | 🟪 Shell | 0 |
| [orlandoferrer/decodex](https://github.com/orlandoferrer/decodex) | 查看会话后的桌面操作权限记录。 | 🟦 Python | 0 |
| [wanxb/bbing-tools](https://github.com/wanxb/bbing-tools) | 包含 Skydive 使用量计算工具。 | ⬜ — | 0 |
| [wunianze666-netizen/parachute](https://github.com/wunianze666-netizen/parachute) | 为电脑操作智能体提供隐私遮罩和隐藏指令提示。 | 🟩 TypeScript | 0 |

[↑ 返回分类导航](#分类导航)

## 桌面替代实现

独立实现语音、视觉和桌面操作 · **242** 个项目

[Python 96](#python) · [Swift 52](#swift) · [Rust 36](#rust) · [JS与TS 30](#js与ts) · [其他语言 10](#其他语言) · [未标注 18](#未标注)

### Python

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 通过语音和屏幕画面操作 Mac，可选择不同模型。与同名 Skydive 客户端是两个项目。 | 🟦 Python | 12,735 |
| ◆ [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | 排名第一的完全本地、免费开源 OpenAI Skydive 替代方案：在本机完成语音、决策和电脑操作。 | 🟦 Python | 471 |
| ◆ [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | 用精简的视觉控制循环演示如何操作桌面、网页或机械臂。 | 🟦 Python | 109 |
| [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) | 用语音或打字引导 Mac 执行任务。 | 🟦 Python | 3,707 |
| [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) | 在 Mac 上将语音转成文字，再由助手规划并执行鼠标动作。 | 🟦 Python | 115 |
| [Abhishek764/opensky](https://github.com/Abhishek764/opensky) | 面向多个桌面系统的语音操作助手。 | 🟦 Python | 27 |
| [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) | 支持文字、语音和 MCP 的跨平台桌面助手。 | 🟦 Python | 18 |
| [the-ternellius/OPENDIVE](https://github.com/the-ternellius/OPENDIVE) | 在 Mac 上结合语音控制和字幕提示。 | 🟦 Python | 10 |
| [wr-web/openskydive](https://github.com/wr-web/openskydive) | 面向桌面应用的实时操作智能体。 | 🟦 Python | 10 |
| [ChenlizheMe/deepseek-open-skydive](https://github.com/ChenlizheMe/deepseek-open-skydive) | 用托盘助手控制桌面和浏览器。 | 🟦 Python | 9 |
| [priyanshusta/ZEHEN](https://github.com/priyanshusta/ZEHEN) | 在 Windows 桌面助手中加入屏幕感知。 | 🟦 Python | 9 |
| [pesach/Parachuting](https://github.com/pesach/Parachuting) | Windows 上的语音与视觉操作工具。 | 🟦 Python | 7 |
| [mikilezen/arsidesk](https://github.com/mikilezen/arsidesk) | 面向 Windows 的电脑操作智能体。 | 🟦 Python | 6 |
| [okyssta/opendive](https://github.com/okyssta/opendive) | 支持说话或打字操控桌面。 | 🟦 Python | 6 |
| [harsha7123/DeskPilot](https://github.com/harsha7123/DeskPilot) | 用 Claude 操作 Windows 应用。 | 🟦 Python | 4 |
| [joshibhai13/F.R.I.D.A.Y](https://github.com/joshibhai13/F.R.I.D.A.Y) | 带浮动交互层的桌面与移动助手。 | 🟦 Python | 4 |
| [hasanyahsitr/opendive](https://github.com/hasanyahsitr/opendive) | 面向 Windows 和 Mac 的浮动语音助手。 | 🟦 Python | 3 |
| [nishankk18/glide](https://github.com/nishankk18/glide) | Mac 语音与画面助手。 | 🟦 Python | 3 |
| [PrabhashNandan78/winfall](https://github.com/PrabhashNandan78/winfall) | Windows 语音与画面交互。 | 🟦 Python | 3 |
| [starixs/SeedDive](https://github.com/starixs/SeedDive) | 基于 Freefall 的中文 Mac 语音助手。 | 🟦 Python | 3 |
| [anzal1/openskydive](https://github.com/anzal1/openskydive) | 支持更换底层模型的语音操作工具。 | 🟦 Python | 2 |
| [atsicadellianef-hub/freefall-windows](https://github.com/atsicadellianef-hub/freefall-windows) | 面向 Windows 和 Mac 的独立版本。 | 🟦 Python | 2 |
| [hrabanazviking/RuneForgeAI-SnowFall](https://github.com/hrabanazviking/RuneForgeAI-SnowFall) | 面向 Linux 的独立实现。 | 🟦 Python | 2 |
| [kareem-g/swoop](https://github.com/kareem-g/swoop) | Linux 上的语音与屏幕助手。 | 🟦 Python | 2 |
| [naveen672/max](https://github.com/naveen672/max) | 在 Mac 上用语音引导 Claude 操作。 | 🟦 Python | 2 |
| [aaa-g/Bell](https://github.com/aaa-g/Bell) | 包含 Skydive 快速交互模式的智能体框架。 | 🟦 Python | 1 |
| [AdirBuskila/wingsuit](https://github.com/AdirBuskila/wingsuit) | 用按键说话控制 Windows。 | 🟦 Python | 1 |
| [AiChaosN/Claude4Dive](https://github.com/AiChaosN/Claude4Dive) | Windows 上的独立复现实验。 | 🟦 Python | 1 |
| [AlbertAlchemist/wingsuit](https://github.com/AlbertAlchemist/wingsuit) | 实时语音驱动电脑操作。 | 🟦 Python | 1 |
| [CoolersCoder/RH-OpenSkydive](https://github.com/CoolersCoder/RH-OpenSkydive) | OpenSkydive 社区实现。 | 🟦 Python | 1 |
| [deongdion/OpenSkydive](https://github.com/deongdion/OpenSkydive) | 能感知屏幕并执行鼠标和键盘动作的助手。 | 🟦 Python | 1 |
| [Jeremy8776/groundjump](https://github.com/Jeremy8776/groundjump) | 通过语音操作前台应用。 | 🟦 Python | 1 |
| [Lihaila/tellwise](https://github.com/Lihaila/tellwise) | 在 Mac 上通过语音和屏幕交互。 | 🟦 Python | 1 |
| [MudassarZia/local-skydive](https://github.com/MudassarZia/local-skydive) | 探索本地模型驱动的 Windows 桌面操作。 | 🟦 Python | 1 |
| [nandkishorrathodk-art/AVC](https://github.com/nandkishorrathodk-art/AVC) | AVC 电脑操作原型。 | 🟦 Python | 1 |
| [qbicorn/skydiver](https://github.com/qbicorn/skydiver) | 带记忆机制的语音与屏幕助手。 | 🟦 Python | 1 |
| [Qian-456/xianyin-browser](https://github.com/Qian-456/xianyin-browser) | 面向 Windows 的多步浏览器操作。 | 🟦 Python | 1 |
| [ramitbuilds/OpenSkydive](https://github.com/ramitbuilds/OpenSkydive) | 多平台语音交互实现。 | 🟦 Python | 1 |
| [ReallyFloppyPenguin/OpenDive](https://github.com/ReallyFloppyPenguin/OpenDive) | 面向 Linux 的实时电脑操作。 | 🟦 Python | 1 |
| [rishu-tgbmrk11-boop/mini-skydive](https://github.com/rishu-tgbmrk11-boop/mini-skydive) | 用视觉模型执行口述任务。 | 🟦 Python | 1 |
| [roshanr11/tandem](https://github.com/roshanr11/tandem) | 参考 Skydive 的任务交互设计。 | 🟦 Python | 1 |
| [Roshu18/quicker](https://github.com/Roshu18/quicker) | 在 Windows 上按 Ctrl+Space，用语音或文字发起桌面操作。 | 🟦 Python | 1 |
| [rpaszekdev/opendive](https://github.com/rpaszekdev/opendive) | 可自行选择模型的 Mac 桌面实现。 | 🟦 Python | 1 |
| [sgtkellogg2/orbital-dive](https://github.com/sgtkellogg2/orbital-dive) | 本地语音与桌面交互。 | 🟦 Python | 1 |
| [somsagar07/open-dive](https://github.com/somsagar07/open-dive) | 本地模型驱动的语音桌面助手，附网页互动和模型比较。 | 🟦 Python | 1 |
| [stephenprasetyachrismawan/open-dive](https://github.com/stephenprasetyachrismawan/open-dive) | 使用自己的模型订阅实现电脑操作。 | 🟦 Python | 1 |
| [tapsboy/freefall](https://github.com/tapsboy/freefall) | Freefall 独立原型，仍在开发。 | 🟦 Python | 1 |
| [vipulgote1999/openskydive](https://github.com/vipulgote1999/openskydive) | Linux 优先的复现实验。 | 🟦 Python | 1 |
| [yuwenGueen/clouddive](https://github.com/yuwenGueen/clouddive) | 通过云端开发环境提供持久化 Linux 桌面。 | 🟦 Python | 1 |
| [zzm1234560621-prog/skydive-ds](https://github.com/zzm1234560621-prog/skydive-ds) | Windows 原生桌面助手。 | 🟦 Python | 1 |
| [Aitherium/awdive](https://github.com/Aitherium/awdive) | 在本机运行的语音与视觉助手。 | 🟦 Python | 0 |
| [alexchen1337/clickround](https://github.com/alexchen1337/clickround) | macOS 实时语音和文本操作。 | 🟦 Python | 0 |
| [AndresPonce507/freefall-fork-507](https://github.com/AndresPonce507/freefall-fork-507) | Freefall 的独立衍生版本，接入 Claude 以语音操控 Mac。 | 🟦 Python | 0 |
| [ANiket2926-lab/pointerloom](https://github.com/ANiket2926-lab/pointerloom) | 在 Windows 和 Linux 上预览动作，再通过语音或文字操作。 | 🟦 Python | 0 |
| [anubhavraj14/personal-skydive](https://github.com/anubhavraj14/personal-skydive) | 本地语音控制实验。 | 🟦 Python | 0 |
| [AXT224/OpenSkydive](https://github.com/AXT224/OpenSkydive) | 跨平台实时视觉与语音交互设计。 | 🟦 Python | 0 |
| [bcs2025047-maker/open-skydive](https://github.com/bcs2025047-maker/open-skydive) | 面向 Windows 的本地语音和视觉操作。 | 🟦 Python | 0 |
| [benomahony/freefall](https://github.com/benomahony/freefall) | 用文字委托本地桌面任务。 | 🟦 Python | 0 |
| [bigerbigernerd/open-skydive](https://github.com/bigerbigernerd/open-skydive) | 低延迟语音桌面助手。 | 🟦 Python | 0 |
| [cesalazar/divide](https://github.com/cesalazar/divide) | Linux 桌面语音控制。 | 🟦 Python | 0 |
| [colabsolutionsllc/Sky](https://github.com/colabsolutionsllc/Sky) | 跨平台语音与屏幕交互。 | 🟦 Python | 0 |
| [crawfordxx/skywan](https://github.com/crawfordxx/skywan) | 扩展 Freefall 的 Mac 语音操作。 | 🟦 Python | 0 |
| [divyanshsinghtomar-ds/skydive-linux](https://github.com/divyanshsinghtomar-ds/skydive-linux) | 在 Linux 上通过语音或文字操作桌面。 | 🟦 Python | 0 |
| [girishhardia/jamun-ai](https://github.com/girishhardia/jamun-ai) | Windows 免手动语音操作原型。 | 🟦 Python | 0 |
| [Heman10x-NGU/openskydive](https://github.com/Heman10x-NGU/openskydive) | 带设备端语音识别的 Mac 助手。 | 🟦 Python | 0 |
| [Idk507/updraft](https://github.com/Idk507/updraft) | Windows 原生电脑操作设计。 | 🟦 Python | 0 |
| [Jayhub27/skydive-linux](https://github.com/Jayhub27/skydive-linux) | 在 Linux 上提供浏览器镜像和桌面操作。 | 🟦 Python | 0 |
| [jiangjiangshishi123/skydive-doubao-qianwen](https://github.com/jiangjiangshishi123/skydive-doubao-qianwen) | 为 Freefall 增加中文模型接入。 | 🟦 Python | 0 |
| [juandda0/paracaidas](https://github.com/juandda0/paracaidas) | 通过文字和语音控制 GNOME 桌面。 | 🟦 Python | 0 |
| [keremt-dev/opendive](https://github.com/keremt-dev/opendive) | 独立的语音与桌面操作实现。 | 🟦 Python | 0 |
| [LEON-gittech/ParallaxOS](https://github.com/LEON-gittech/ParallaxOS) | 探索区分人和智能体的桌面视图。 | 🟦 Python | 0 |
| [manncodes/open-skydive](https://github.com/manncodes/open-skydive) | 在 Windows 和 Linux 上运行的本地助手。 | 🟦 Python | 0 |
| [marcusleg/freedive](https://github.com/marcusleg/freedive) | 用语音操作 Linux 上的 GNOME。 | 🟦 Python | 0 |
| [moabbas7/jumpmaster](https://github.com/moabbas7/jumpmaster) | Jumpmaster 独立实现。 | 🟦 Python | 0 |
| [mrstarnge09/Skydive-for-Windows-E.V.E.-Desktop-Co-Pilot-](https://github.com/mrstarnge09/Skydive-for-Windows-E.V.E.-Desktop-Co-Pilot-) | Windows 11 桌面助手。 | 🟦 Python | 0 |
| [nawinsharma/sewak](https://github.com/nawinsharma/sewak) | 语音驱动的独立实现。 | 🟦 Python | 0 |
| [nilolabs6901/spelunking](https://github.com/nilolabs6901/spelunking) | 在浮动工具栏中通过语音或文字引导 Claude。 | 🟦 Python | 0 |
| [onuracar-dev/wincu-live](https://github.com/onuracar-dev/wincu-live) | Windows 11 实时语音与视觉引擎。 | 🟦 Python | 0 |
| [PHANTOMTONYT/line](https://github.com/PHANTOMTONYT/line) | 面向 Windows 和 Android 的语音助手。 | 🟦 Python | 0 |
| [Pingobytes/skyclaude](https://github.com/Pingobytes/skyclaude) | 用语音引导 Claude 操作 KDE 或 Windows。 | 🟦 Python | 0 |
| [prathameshxd/Hush](https://github.com/prathameshxd/Hush) | 基于截图的视觉交互原型。 | 🟦 Python | 0 |
| [rohithyalla718-pixel/skydost](https://github.com/rohithyalla718-pixel/skydost) | Windows 优先的屏幕助手。 | 🟦 Python | 0 |
| [rriyansh/skydive-macagent](https://github.com/rriyansh/skydive-macagent) | 带预演模式和本地模型接入的 Mac 助手。 | 🟦 Python | 0 |
| [Saipavanq/Airfall](https://github.com/Saipavanq/Airfall) | 持续感知屏幕与语音的桌面助手。 | 🟦 Python | 0 |
| [shahroodazerov-stack/local-skydive](https://github.com/shahroodazerov-stack/local-skydive) | 本地 Skydive 风格助手。 | 🟦 Python | 0 |
| [shishirmehto/cantata](https://github.com/shishirmehto/cantata) | 面向 Mac 的语音与屏幕助手。 | 🟦 Python | 0 |
| [sunil5092/jarvis](https://github.com/sunil5092/jarvis) | 项目内置本地桌面操作模块。 | 🟦 Python | 0 |
| [tejassachdeva2710/Glide](https://github.com/tejassachdeva2710/Glide) | Windows 上的实时语音操作。 | 🟦 Python | 0 |
| [terencela/spacedive](https://github.com/terencela/spacedive) | macOS 端语音操作。 | 🟦 Python | 0 |
| [theneer/jarvis](https://github.com/theneer/jarvis) | Linux 桌面助手，文档提供功能对比。 | 🟦 Python | 0 |
| [TinevimboMusingadi/Skydive-clone-](https://github.com/TinevimboMusingadi/Skydive-clone-) | 面向 Excalidraw 的交互原型。 | 🟦 Python | 0 |
| [vasu-devs/paraglide](https://github.com/vasu-devs/paraglide) | Linux 原生屏幕标注与语音交互。 | 🟦 Python | 0 |
| [w2112515/skydive-open](https://github.com/w2112515/skydive-open) | 面向 Linux 的纯视觉桌面自动化。 | 🟦 Python | 0 |
| [webmatze/omadive](https://github.com/webmatze/omadive) | 用语音管理 Omarchy Linux 的窗口与工作区，同时提供 MCP 服务。 | 🟦 Python | 0 |
| [yuchenwang3/open-skydive](https://github.com/yuchenwang3/open-skydive) | 结合屏幕截图和辅助功能树操作 Mac。 | 🟦 Python | 0 |
| [zhengguoguo58-max/AeroVision](https://github.com/zhengguoguo58-max/AeroVision) | 基于 Freefall 的 Windows 中文助手。 | 🟦 Python | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

### Swift

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| [milind-soni/tiptour-macos](https://github.com/milind-soni/tiptour-macos) | 为 macOS 提供实时语音控制。 | 🟧 Swift | 770 |
| [zicojiao/opendive](https://github.com/zicojiao/opendive) | macOS 上的独立实现。 | 🟧 Swift | 110 |
| [castor639/airglide](https://github.com/castor639/airglide) | Airglide 桌面助手原型。 | 🟧 Swift | 82 |
| [kendrekaran/freefall](https://github.com/kendrekaran/freefall) | 通过文字或语音实时操作 Mac。 | 🟧 Swift | 55 |
| [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive) | 使用语音和本地模型控制 Mac。 | 🟧 Swift | 45 |
| [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | 用语音发出指令并实时观察桌面操作的 MiniSkydive 项目。 | 🟧 Swift | 36 |
| [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive) | 用实时语音驱动 Mac。 | 🟧 Swift | 21 |
| [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive) | 面向桌面任务的 Mac 应用，提供本地文字识别。 | 🟧 Swift | 21 |
| [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) | 原生 Mac 语音与屏幕引导应用。 | 🟧 Swift | 12 |
| [falcons-eyes/open-skydive](https://github.com/falcons-eyes/open-skydive) | 探索用本地模型控制 Mac。 | 🟧 Swift | 5 |
| [itcharge/SayDo](https://github.com/itcharge/SayDo) | 面向 macOS 的语音驱动助手。 | 🟧 Swift | 4 |
| [Mosi-AI/SlimSkydive](https://github.com/Mosi-AI/SlimSkydive) | 用 Swift 实现 Mac 端屏幕操作。 | 🟧 Swift | 4 |
| [BurdenOff/fluidAct](https://github.com/BurdenOff/fluidAct) | 个性化 Mac 语音助手。 | 🟧 Swift | 3 |
| [DhanushNehru/SpaceDive](https://github.com/DhanushNehru/SpaceDive) | 读取当前窗口并在设备上处理请求。 | 🟧 Swift | 3 |
| [gxcsoccer/skydive-re](https://github.com/gxcsoccer/skydive-re) | 用 Swift 实现浮窗输入、屏幕标注和操作确认。 | 🟧 Swift | 3 |
| [federicobarrosgiuffrida/Volo](https://github.com/federicobarrosgiuffrida/Volo) | 使用本地听写操作 Mac。 | 🟧 Swift | 2 |
| [owainlewis/skyfall](https://github.com/owainlewis/skyfall) | 轻量级 macOS 语音控制。 | 🟧 Swift | 2 |
| [pvasylets/DiveSky](https://github.com/pvasylets/DiveSky) | 基于 Swift 和系统辅助功能的语音操作。 | 🟧 Swift | 2 |
| [wenfengwang/opendive](https://github.com/wenfengwang/opendive) | macOS 桌面语音助手。 | 🟧 Swift | 2 |
| [atripathi0104-prog/GLIDE](https://github.com/atripathi0104-prog/GLIDE) | 受 Skydive 启发的桌面助手。 | 🟧 Swift | 1 |
| [codewithbro95/skyfloe](https://github.com/codewithbro95/skyfloe) | 设备端电脑操作原型。 | 🟧 Swift | 1 |
| [gasxchenzho/kestrel](https://github.com/gasxchenzho/kestrel) | 原生 Mac 语音与屏幕交互。 | 🟧 Swift | 1 |
| [JulianRjz/AutoSky](https://github.com/JulianRjz/AutoSky) | 基于 SwiftUI 的 Mac 控制助手。 | 🟧 Swift | 1 |
| [Open-Dev-Society/OpenSkydive](https://github.com/Open-Dev-Society/OpenSkydive) | 独立开发的 Mac 语音助手。 | 🟧 Swift | 1 |
| [tannerfaust/Bellyflop](https://github.com/tannerfaust/Bellyflop) | 带本地语音识别的 Mac 原生助手。 | 🟧 Swift | 1 |
| [wdzhwsh4067/woodox](https://github.com/wdzhwsh4067/woodox) | 设备端 Mac 语音控制。 | 🟧 Swift | 1 |
| [1xxalexx1/freefall](https://github.com/1xxalexx1/freefall) | 使用自选模型驱动 Mac 并显示屏幕标注。 | 🟧 Swift | 0 |
| [4912sanskar-arch/skydive-mac](https://github.com/4912sanskar-arch/skydive-mac) | 本地优先的 Mac 桌面原型。 | 🟧 Swift | 0 |
| [Akshay80909/Sidehand](https://github.com/Akshay80909/Sidehand) | 实验性 macOS 本地助手。 | 🟧 Swift | 0 |
| [anirajkumar/OpenClick](https://github.com/anirajkumar/OpenClick) | OpenClick 社区替代实现。 | 🟧 Swift | 0 |
| [AshtonVaughan/Skydive](https://github.com/AshtonVaughan/Skydive) | 面向 Apple Silicon 的 Mac 原生助手。 | 🟧 Swift | 0 |
| [ben4mn/second-hand](https://github.com/ben4mn/second-hand) | 根据实时屏幕内容在 Mac 上执行任务。 | 🟧 Swift | 0 |
| [Bill-Fei/ai-intercom](https://github.com/Bill-Fei/ai-intercom) | 通过按键对讲操作 Mac。 | 🟧 Swift | 0 |
| [caoxing9/openskydive](https://github.com/caoxing9/openskydive) | 在 Mac 上以语音引导桌面操作。 | 🟧 Swift | 0 |
| [devloverbay/cncontrol](https://github.com/devloverbay/cncontrol) | 在原生 macOS 语音助手中加入屏幕控制。 | 🟧 Swift | 0 |
| [Enntity/triplelindy](https://github.com/Enntity/triplelindy) | 在 macOS 上实时执行桌面任务。 | 🟧 Swift | 0 |
| [gxinxing/kestrel](https://github.com/gxinxing/kestrel) | 使用 Swift 构建 Mac 端助手。 | 🟧 Swift | 0 |
| [HardikCoder45/swan](https://github.com/HardikCoder45/swan) | 通过声音控制 Mac 应用。 | 🟧 Swift | 0 |
| [HarnessMD/SpaceWalk](https://github.com/HarnessMD/SpaceWalk) | Mac 本地交互助手的早期版本。 | 🟧 Swift | 0 |
| [harsheet35/reflex](https://github.com/harsheet35/reflex) | 在 Mac 上用本地命令跨浏览器、访达和文本编辑器审阅发布内容。 | 🟧 Swift | 0 |
| [loperdev/wingsuit](https://github.com/loperdev/wingsuit) | 通过本地或远程模型操作 Mac。 | 🟧 Swift | 0 |
| [markadamsaz/glide](https://github.com/markadamsaz/glide) | Mac 本地语音操作实验。 | 🟧 Swift | 0 |
| [muqsitnawaz/open-dive](https://github.com/muqsitnawaz/open-dive) | Mac 实时电脑交互实验。 | 🟧 Swift | 0 |
| [olivier-motium/opendive](https://github.com/olivier-motium/opendive) | 用语音和标记引导 Mac 用户定位控件。 | 🟧 Swift | 0 |
| [Prakashmaheshwaran/OpenSkyDive](https://github.com/Prakashmaheshwaran/OpenSkyDive) | Mac 语音和视觉操作。 | 🟧 Swift | 0 |
| [prasadkirpekar/opendive](https://github.com/prasadkirpekar/opendive) | macOS 桌面控制原型。 | 🟧 Swift | 0 |
| [qkunio/OpenSkyDive](https://github.com/qkunio/OpenSkyDive) | 用原生 Mac 应用进行实时屏幕交互。 | 🟧 Swift | 0 |
| [Sdefendre/tandem](https://github.com/Sdefendre/tandem) | 带操作轨迹显示的 Mac 语音控制。 | 🟧 Swift | 0 |
| [shayne-snap/SkyKite](https://github.com/shayne-snap/SkyKite) | 在 Mac 上指向目标后发出语音指令。 | 🟧 Swift | 0 |
| [Siim/superdive](https://github.com/Siim/superdive) | 在 Mac 上进行实时语音交互。 | 🟧 Swift | 0 |
| [simplexai-labs/open-skydive](https://github.com/simplexai-labs/open-skydive) | 通过本地会话引擎和原生 macOS 浮层实现屏幕共享控制。 | 🟧 Swift | 0 |
| [Suman-11-web/AEROPILOT](https://github.com/Suman-11-web/AEROPILOT) | 受 Skydive 和 Freefall 启发的个人助手。 | 🟧 Swift | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

### Rust

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 轻量的跨平台 Rust 桌面助手。 | 🟨 Rust | 221 |
| [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit) | 用 Rust 与 Tauri 实验可打断的桌面交互。 | 🟨 Rust | 27 |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | 结合语音和屏幕视频控制桌面。 | 🟨 Rust | 19 |
| [sourabhsinha396/opendive](https://github.com/sourabhsinha396/opendive) | 可选本地模型的桌面助手。 | 🟨 Rust | 12 |
| [Freefall-Windows/Freefall-Windows](https://github.com/Freefall-Windows/Freefall-Windows) | 将桌面语音与画面交互移植到 Windows。 | 🟨 Rust | 3 |
| [kaanarici/computah-live](https://github.com/kaanarici/computah-live) | 在 Mac 上实验语音、屏幕指向与绘图。 | 🟨 Rust | 3 |
| [nanfengy/Swoop](https://github.com/nanfengy/Swoop) | 支持中文语音和录屏交办的 Windows 助手。 | 🟨 Rust | 2 |
| [PansaLegrand/open-source-skydive](https://github.com/PansaLegrand/open-source-skydive) | 以基准任务为起点的桌面交互实验。 | 🟨 Rust | 2 |
| [AnshKanyadi/freedive](https://github.com/AnshKanyadi/freedive) | 支持模型切换的实时交互实现。 | 🟨 Rust | 1 |
| [heka-vault/ghost](https://github.com/heka-vault/ghost) | 常驻 Linux 桌面的语音助手。 | 🟨 Rust | 1 |
| [mimimaikai33/rustdive](https://github.com/mimimaikai33/rustdive) | 在本地用 Rust 实现电脑操作。 | 🟨 Rust | 1 |
| [Mvkd108/COMPUSEAGENT\_NATIVE](https://github.com/Mvkd108/COMPUSEAGENT_NATIVE) | Windows 原生桌面助手。 | 🟨 Rust | 1 |
| [navzar81-dev/MIKO](https://github.com/navzar81-dev/MIKO) | Windows 浮动桌面伙伴。 | 🟨 Rust | 1 |
| [PixifyAI/OpenSkyDive](https://github.com/PixifyAI/OpenSkyDive) | 本地 Skydive 风格的交互实现。 | 🟨 Rust | 1 |
| [vicfei/Skydive](https://github.com/vicfei/Skydive) | 面向 Linux 的实时桌面运行时。 | 🟨 Rust | 1 |
| [Yanhu007/open-skydive](https://github.com/Yanhu007/open-skydive) | 跨平台实时电脑操作引擎。 | 🟨 Rust | 1 |
| [alifconstantine/ConstDive](https://github.com/alifconstantine/ConstDive) | 使用 Tauri 构建的独立实现。 | 🟨 Rust | 0 |
| [azvyae/gesit](https://github.com/azvyae/gesit) | 从系统托盘启动语音与桌面控制。 | 🟨 Rust | 0 |
| [ceyhuncakir/OpenSkydive](https://github.com/ceyhuncakir/OpenSkydive) | 在本地将实时屏幕交给模型处理。 | 🟨 Rust | 0 |
| [dalonga-kohi/parachute](https://github.com/dalonga-kohi/parachute) | 探索实时语音与桌面交互。 | 🟨 Rust | 0 |
| [erubboli/waypilot](https://github.com/erubboli/waypilot) | 面向 Linux 桌面的独立实现。 | 🟨 Rust | 0 |
| [frankzvitale/wingsuit](https://github.com/frankzvitale/wingsuit) | 面向 Wayland 的桌面操作原型。 | 🟨 Rust | 0 |
| [gatesenman/openSkydive](https://github.com/gatesenman/openSkydive) | 使用 Rust 和 Tauri 实现语音操作，窗口控制和原生快捷键目前仅支持 Windows。 | 🟨 Rust | 0 |
| [genclass-dev/OpenDive](https://github.com/genclass-dev/OpenDive) | 屏幕感知与电脑操作。 | 🟨 Rust | 0 |
| [hemreduru/opensky-desktop](https://github.com/hemreduru/opensky-desktop) | 基于 Rust 的跨平台桌面助手。 | 🟨 Rust | 0 |
| [imMamdouhaboammar/glide](https://github.com/imMamdouhaboammar/glide) | 用 Rust 实现 Mac 语音与屏幕交互。 | 🟨 Rust | 0 |
| [lewis-spruce/rustfall](https://github.com/lewis-spruce/rustfall) | 用 Rust 实现 macOS 桌面助手。 | 🟨 Rust | 0 |
| [Looka-info/Midori](https://github.com/Looka-info/Midori) | 包含 Skydive 风格的电脑操作模式。 | 🟨 Rust | 0 |
| [POuRIos/machdive](https://github.com/POuRIos/machdive) | 实验桌面实时视频感知和动作反馈。 | 🟨 Rust | 0 |
| [Ritul-Jaiswal-21/tellmac](https://github.com/Ritul-Jaiswal-21/tellmac) | 通过说话或打字给 Mac 下达操作指令。 | 🟨 Rust | 0 |
| [romanyrefaat1/skydive-locally](https://github.com/romanyrefaat1/skydive-locally) | Mac 本地辅助功能与桌面控制原型。 | 🟨 Rust | 0 |
| [Samad126/ghosthand](https://github.com/Samad126/ghosthand) | 基于 Rust 的可打断交互实现。 | 🟨 Rust | 0 |
| [sampathkumar-co/Opendive](https://github.com/sampathkumar-co/Opendive) | 实验低延迟桌面操作。 | 🟨 Rust | 0 |
| [shubs-d/Freefall](https://github.com/shubs-d/Freefall) | 可选模型的电脑操作工具。 | 🟨 Rust | 0 |
| [WilShi/canopy](https://github.com/WilShi/canopy) | 基于 Rust 的 Mac 交互实验。 | 🟨 Rust | 0 |
| [zzzeal2026/SkyRise](https://github.com/zzzeal2026/SkyRise) | Windows 屏幕指向和语音交互。 | 🟨 Rust | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

### JS与TS

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [saadkamal/opensky](https://github.com/saadkamal/opensky) | 在 macOS、Windows 和 Linux 上用文字或语音分派桌面任务。 | 🟩 JavaScript | 1,568 |
| [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) | 支持跨平台屏幕标注、语音控制和操作确认。 | 🟩 JavaScript | 122 |
| [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) | 在桌面端使用语音和屏幕画面交互。 | 🟩 TypeScript | 17 |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | 通过意图描述委托后台操作。 | 🟩 JavaScript | 13 |
| [JordanDalton/wingsuit](https://github.com/JordanDalton/wingsuit) | 面向 Mac 的桌面交互复现。 | 🟩 TypeScript | 3 |
| [nisbenz/skydive-clone](https://github.com/nisbenz/skydive-clone) | 可替换模型的桌面操作原型。 | 🟩 TypeScript | 3 |
| [AZERDSQ131/Open-Skydive](https://github.com/AZERDSQ131/Open-Skydive) | 本地优先的语音操作后端。 | 🟩 TypeScript | 2 |
| [Conradmaker/freedive](https://github.com/Conradmaker/freedive) | 可打断的跨平台助手。 | 🟩 TypeScript | 2 |
| [mdsabibahamedsad/Open-Skydive](https://github.com/mdsabibahamedsad/Open-Skydive) | 跨平台电脑操作应用。 | 🟩 TypeScript | 2 |
| [ramgopal99/saydo](https://github.com/ramgopal99/saydo) | 通过语音分配电脑任务。 | 🟩 TypeScript | 2 |
| [xuhao1/OpenSpaceDive](https://github.com/xuhao1/OpenSpaceDive) | 面向 Mac 和 Windows 的流式桌面协作。 | 🟩 TypeScript | 2 |
| [aryamthecodebreaker/openskydive](https://github.com/aryamthecodebreaker/openskydive) | Windows、macOS 和 Linux 的视觉操作界面。 | 🟩 TypeScript | 1 |
| [himanshu231204/bitbot](https://github.com/himanshu231204/bitbot) | Windows 上的语音与屏幕助手。 | 🟩 JavaScript | 1 |
| [Pavanspoojary/Open-Skydive](https://github.com/Pavanspoojary/Open-Skydive) | 支持语音和文字的桌面操作。 | 🟩 JavaScript | 1 |
| [Yangheyu123/ProSkydive](https://github.com/Yangheyu123/ProSkydive) | 中文桌面助手和语音播报。 | 🟩 JavaScript | 1 |
| [Aadhihub/wingmate](https://github.com/Aadhihub/wingmate) | Windows 与 Mac 语音控制。 | 🟩 JavaScript | 0 |
| [anilkumara9/opensky](https://github.com/anilkumara9/opensky) | OpenSky 桌面操作重建实验。 | 🟩 JavaScript | 0 |
| [Bharyang/skydune](https://github.com/Bharyang/skydune) | 支持语音和文字的桌面操作。 | 🟩 JavaScript | 0 |
| [chadaramkarunakar16/handglide](https://github.com/chadaramkarunakar16/handglide) | 在 Windows 上通过语音或文字操作电脑，可选择多种模型。 | 🟩 TypeScript | 0 |
| [glidebridge-ai/glidebridge](https://github.com/glidebridge-ai/glidebridge) | Windows 桌面控制替代方案。 | 🟩 JavaScript | 0 |
| [kishore-404-dotcom/skydive-win](https://github.com/kishore-404-dotcom/skydive-win) | Windows 实时语音和画面交互，结合控件定位和语音听写。 | 🟩 TypeScript | 0 |
| [kuma-sannn/ScubaDive](https://github.com/kuma-sannn/ScubaDive) | 在 Windows 上使用实时语音和浏览器操作。 | 🟩 TypeScript | 0 |
| [Melinda-Mel/OpenSkydive](https://github.com/Melinda-Mel/OpenSkydive) | 面向中文口令的 Mac 助手。 | 🟩 JavaScript | 0 |
| [onemanorbit/ozerfly](https://github.com/onemanorbit/ozerfly) | 可自行选择模型的桌面助手。 | 🟩 JavaScript | 0 |
| [Phorceon/riprod](https://github.com/Phorceon/riprod) | Windows 桌面操作工具集。 | 🟩 TypeScript | 0 |
| [pradyumn10-alt/jal](https://github.com/pradyumn10-alt/jal) | 面向 Windows 和 macOS 的语音桌面助手。 | 🟩 JavaScript | 0 |
| [sivasaiboggu/SkyGlide](https://github.com/sivasaiboggu/SkyGlide) | Windows 浮动助手与窗口操作。 | 🟩 JavaScript | 0 |
| [travislynn21/maximum-velocity](https://github.com/travislynn21/maximum-velocity) | Windows 上的本地多智能体操作。 | 🟩 JavaScript | 0 |
| [vindows/openskydive](https://github.com/vindows/openskydive) | Mac 本地桌面操作和实时语音交互。 | 🟩 TypeScript | 0 |
| [vinghunter-blip/skydiveai](https://github.com/vinghunter-blip/skydiveai) | 基于 Open Skydive 的桌面助手，支持语音、文字和逐步确认。 | 🟩 JavaScript | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

### 其他语言

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | 在同一个语音入口使用桌面工具和编程助手。 | 🟪 Go | 463 |
| [dandandujie/notype](https://github.com/dandandujie/notype) | 跨端语音和文本控制工具。 | 🟪 Go | 14 |
| [bedhere/MidCue](https://github.com/bedhere/MidCue) | Windows 中文语音引导和操作预览。 | 🟪 C# | 1 |
| [cyanseek/OpenSkydive-Windows](https://github.com/cyanseek/OpenSkydive-Windows) | 通过语音操作 Windows 上的 Excel 和 PowerPoint。 | 🟪 C# | 1 |
| [abhinv98/blink](https://github.com/abhinv98/blink) | 通过按键给 Mac 发语音命令。 | 🟪 HTML | 0 |
| [annasba07/glide](https://github.com/annasba07/glide) | 面向 Windows 和 macOS 的语音引导。 | 🟪 Go | 0 |
| [ayhan-gurbangeldiyev/openrustdive](https://github.com/ayhan-gurbangeldiyev/openrustdive) | Rust 独立实现，仍在开发。 | 🟪 HTML | 0 |
| [qiubite0/win-cua](https://github.com/qiubite0/win-cua) | Windows 桌面操作引擎及多种调用接口。 | 🟪 C# | 0 |
| [VIEViti/Viti-SkyBridge](https://github.com/VIEViti/Viti-SkyBridge) | Windows 上的早期实现。 | 🟪 C# | 0 |
| [zerwiz/rodd](https://github.com/zerwiz/rodd) | 语音窗口中的屏幕观察与指示模式。 | 🟪 Java | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

### 未标注

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| [openskydive/skydive](https://github.com/openskydive/skydive) | 本地优先的语音控制原型，仍在开发。 | ⬜ — | 2 |
| [Sinista121/rustdive](https://github.com/Sinista121/rustdive) | Rust 桌面视觉与语音助手，仍在开发。 | ⬜ — | 1 |
| [ThePeeps191/OpenDive](https://github.com/ThePeeps191/OpenDive) | OpenDive 社区实现。 | ⬜ — | 1 |
| [AidenNovak/open-skydive](https://github.com/AidenNovak/open-skydive) | 针对中文使用场景优化的实时桌面交互。 | ⬜ — | 0 |
| [aifbr/rasante](https://github.com/aifbr/rasante) | 葡萄牙语的 Mac 语音与屏幕助手。 | ⬜ — | 0 |
| [craftlab-ai/skycraft](https://github.com/craftlab-ai/skycraft) | 面向 Windows 和 Linux 的可打断原型。 | ⬜ — | 0 |
| [CyberTronicsAI/HardDive](https://github.com/CyberTronicsAI/HardDive) | 将屏幕观察和电脑输入移到外部硬件的设计。 | ⬜ — | 0 |
| [Developer-Parth/handglide](https://github.com/Developer-Parth/handglide) | Windows 语音桌面助手，结合屏幕捕获、键鼠输入与界面自动化。 | ⬜ — | 0 |
| [harshsinha-12/reflex-agent](https://github.com/harshsinha-12/reflex-agent) | 探索实时桌面操作与打断。 | ⬜ — | 0 |
| [niranjansri1208-jpg/Open-skydive](https://github.com/niranjansri1208-jpg/Open-skydive) | 面向 Windows 的桌面助手。 | ⬜ — | 0 |
| [open-skydive/skydive-app](https://github.com/open-skydive/skydive-app) | 采用 AwesomeOs 的独立应用。 | ⬜ — | 0 |
| [themanojdesai/freedive](https://github.com/themanojdesai/freedive) | 受公开演示启发的实现设计。 | ⬜ — | 0 |
| [themanojdesai/openskydive](https://github.com/themanojdesai/openskydive) | OpenSkydive 系列的总体设计。 | ⬜ — | 0 |
| [themanojdesai/openskydive-agent](https://github.com/themanojdesai/openskydive-agent) | OpenSkydive 系列的屏幕动作执行模块。 | ⬜ — | 0 |
| [themanojdesai/openskydive-desktop](https://github.com/themanojdesai/openskydive-desktop) | OpenSkydive 系列的桌面入口。 | ⬜ — | 0 |
| [themanojdesai/openskydive-voice](https://github.com/themanojdesai/openskydive-voice) | OpenSkydive 系列的实时语音模块。 | ⬜ — | 0 |
| [XM-71-HOPE/openskydive](https://github.com/XM-71-HOPE/openskydive) | 跨平台实时桌面操作。 | ⬜ — | 0 |
| [zaoann8/open-skydive](https://github.com/zaoann8/open-skydive) | 非官方中文 macOS 实现。 | ⬜ — | 0 |

[↑ 返回桌面分类](#桌面替代实现) · [返回分类导航](#分类导航)

## 移动端替代实现

直接在手机上感知画面和操作应用 · **14** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [Manishkumarsingh41/action-android](https://github.com/Manishkumarsingh41/action-android) | 用语音和屏幕感知直接操作 Android 应用。 | 🟪 Kotlin | 1 |
| [ALKYH/AIDE](https://github.com/ALKYH/AIDE) | 在移动助手中提供实验性手机操作模式。 | 🟪 Kotlin | 2 |
| [akborana3/hermes-bridge](https://github.com/akborana3/hermes-bridge) | 面向 Android 的交互实现。 | 🟪 Kotlin | 1 |
| [dxxd116/AndroidFly](https://github.com/dxxd116/AndroidFly) | 受 Skydive 启发的 Android 项目。 | 🟪 Kotlin | 1 |
| [Panelv4/CRADEL](https://github.com/Panelv4/CRADEL) | Android 优先的多平台助手。 | 🟪 Kotlin | 1 |
| [Ishaan-Gpt/arc-phone-agent](https://github.com/Ishaan-Gpt/arc-phone-agent) | 面向手机操作的交互智能体。 | 🟪 Kotlin | 0 |
| [its-zain-dev/skydroid](https://github.com/its-zain-dev/skydroid) | 在 Android 设备上用模型驱动操作。 | 🟪 Kotlin | 0 |
| [kalpanikp/Freefall-Android](https://github.com/kalpanikp/Freefall-Android) | 针对 Android 操作的语音助手。 | 🟪 Kotlin | 0 |
| [naughtynova69/PocketSkydive](https://github.com/naughtynova69/PocketSkydive) | 研究手机与桌面上的本地操作。 | 🟦 Python | 0 |
| [Nomi011/NoseDive-](https://github.com/Nomi011/NoseDive-) | Android 手机上的替代实现。 | ⬜ — | 0 |
| [Quraeshi99/Sarathi](https://github.com/Quraeshi99/Sarathi) | 面向移动设备的交互助手。 | 🟪 Kotlin | 0 |
| [shivamkumarrj15-sudo/eminence](https://github.com/shivamkumarrj15-sudo/eminence) | Android 手机上的操作助手。 | 🟪 Kotlin | 0 |
| [StarLight1212/open-skydive-moblie](https://github.com/StarLight1212/open-skydive-moblie) | 手机端实时操作研究。 | ⬜ — | 0 |
| [veerex758/skydrive](https://github.com/veerex758/skydrive) | 本地优先的 Android 实现。 | 🟪 Kotlin | 0 |

[↑ 返回分类导航](#分类导航)

## 同类能力插件

为其他智能体实现类似的桌面交互 · **36** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [howtomakeaname/dsh-skydive](https://github.com/howtomakeaname/dsh-skydive) | 在 DeepSeek Harness 中流式规划并批量执行桌面操作。 | 🟩 JavaScript | 2 |
| ◆ [kingMid/deskglide](https://github.com/kingMid/deskglide) | 面向 Windows 的 MCP 和命令行工具，支持操作预览与人工接管。 | 🟦 Python | 0 |
| [x3r081/antigravity-computer-use](https://github.com/x3r081/antigravity-computer-use) | 面向 Antigravity 的电脑操作扩展。 | 🟩 JavaScript | 3 |
| [Cerbur/dsh-deepdive](https://github.com/Cerbur/dsh-deepdive) | 低延迟视觉桌面操作插件。 | 🟩 TypeScript | 2 |
| [makersradar/stormrider-mcp](https://github.com/makersradar/stormrider-mcp) | 通过 MCP 提供类似 Skydive 的交互能力。 | 🟦 Python | 2 |
| [Verisw/dsh-skydive](https://github.com/Verisw/dsh-skydive) | 面向 DeepSeek Harness 的实时桌面控制。 | 🟩 JavaScript | 2 |
| [demeyer1/autobot-gemini](https://github.com/demeyer1/autobot-gemini) | 使用 Gemini 控制 Mac 和 Chrome。 | 🟦 Python | 1 |
| [IPADS-SAI/openskydive](https://github.com/IPADS-SAI/openskydive) | DeepSeek Harness 的开源电脑操作扩展。 | 🟧 Swift | 1 |
| [pithpusher/backdesk](https://github.com/pithpusher/backdesk) | 面向 Windows 后台操作的 MCP 服务。 | 🟪 C# | 1 |
| [qiming520/ds-skydive](https://github.com/qiming520/ds-skydive) | 通过辅助功能树操作 Mac 的扩展。 | 🟧 Swift | 1 |
| [Resova137/touchdown](https://github.com/Resova137/touchdown) | 提供 Windows 操作引擎、MCP 服务与技能。 | 🟦 Python | 1 |
| [retro-labs/OpenSkydive](https://github.com/retro-labs/OpenSkydive) | 在屏幕上指示控件，逐步确认点击、输入与滚动，可连接 DSH、ACP 和 MCP。 | 🟨 Rust | 1 |
| [57ggfk/open-skydive](https://github.com/57ggfk/open-skydive) | 通过技能和 MCP 暴露实时电脑操作。 | ⬜ — | 0 |
| [Btt1996/bt-dive](https://github.com/Btt1996/bt-dive) | 为 Windows 上的 MCP 智能体提供可撤销的访问入口。 | 🟪 C# | 0 |
| [caerdfasgrae/arisu-computer-use](https://github.com/caerdfasgrae/arisu-computer-use) | 面向 Antigravity 的 Windows 电脑操作插件。 | 🟦 Python | 0 |
| [civen-cn/dsh-skydive](https://github.com/civen-cn/dsh-skydive) | 带后台执行的语音插件。 | 🟩 JavaScript | 0 |
| [dongsheng123132/dsh-skydive-freefall](https://github.com/dongsheng123132/dsh-skydive-freefall) | 为 DeepSeek Harness 增加桌面操作能力。 | 🟪 Shell | 0 |
| [DrNetzach/dshdive](https://github.com/DrNetzach/dshdive) | DeepSeek Harness 桌面操作实验。 | 🟩 JavaScript | 0 |
| [fatihacan1/bellyflop](https://github.com/fatihacan1/bellyflop) | 通过 MCP 让模型了解并操作 Windows 应用。 | 🟨 Rust | 0 |
| [GADCA/dsh-speakdive](https://github.com/GADCA/dsh-speakdive) | 含语音会话对照记录的扩展。 | 🟪 C# | 0 |
| [KexinZhangResearch/dsh-plugin-deepdive](https://github.com/KexinZhangResearch/dsh-plugin-deepdive) | 受 Freefall 和 Skydive 启发的控制插件。 | 🟧 Swift | 0 |
| [Kirakila7/dsh-skydive-lite](https://github.com/Kirakila7/dsh-skydive-lite) | 带配套操作条、工具和技能的插件。 | 🟩 JavaScript | 0 |
| [krazyjakee/chutewire](https://github.com/krazyjakee/chutewire) | 通过 MCP 单独观察 Linux 窗口，上游说明仍无法直接连接 Skydive。 | 🟨 Rust | 0 |
| [liuchang8877/dsh-plugin-sash-dexter](https://github.com/liuchang8877/dsh-plugin-sash-dexter) | 参考 Skydive 交互设计的桌面操作插件。 | 🟦 Python | 0 |
| [LLYlab/LDCS](https://github.com/LLYlab/LDCS) | DeepSeek Harness 的语音操作原型。 | 🟦 Python | 0 |
| [Mrkennyhungry/dsh-skydive](https://github.com/Mrkennyhungry/dsh-skydive) | DeepSeek Harness 的桌面交互扩展。 | 🟦 Python | 0 |
| [nicochase/hermes-gemini-live-inline](https://github.com/nicochase/hermes-gemini-live-inline) | 含可选桌面操作模式的语音插件。 | 🟩 JavaScript | 0 |
| [NithinSGowda/dsh-skyfall](https://github.com/NithinSGowda/dsh-skyfall) | 面向 DeepSeek Harness 的实时语音会话。 | 🟩 JavaScript | 0 |
| [oceanz0312/dsh-skydive](https://github.com/oceanz0312/dsh-skydive) | 持续视觉与低延迟桌面插件。 | 🟪 HTML | 0 |
| [rhinorescuejason-cpu/freefall-anywhere](https://github.com/rhinorescuejason-cpu/freefall-anywhere) | 为 Freefall 提供 macOS 与 Windows 的 MCP 集成套件。 | 🟩 JavaScript | 0 |
| [seujung/agent-jarvis](https://github.com/seujung/agent-jarvis) | 具有屏幕感知组件的智能体扩展。 | 🟩 JavaScript | 0 |
| [strangewrapping/dsh-skydive](https://github.com/strangewrapping/dsh-skydive) | DeepSeek Harness 的伴随式桌面控制。 | 🟩 TypeScript | 0 |
| [SuperInstance/freefall-thor](https://github.com/SuperInstance/freefall-thor) | 结合 Freefall 的集成实验。 | 🟦 Python | 0 |
| [thakshak/FlyHigh](https://github.com/thakshak/FlyHigh) | 以 MCP 服务形式提供电脑操作工具。 | ⬜ — | 0 |
| [usersx/dsh-skydive](https://github.com/usersx/dsh-skydive) | 支持打断的语音桌面交互插件。 | 🟩 JavaScript | 0 |
| [zkcpku/OpenWebSkydive](https://github.com/zkcpku/OpenWebSkydive) | 通过 Chrome 扩展进行实时语音和视觉网页控制，提供 MCP 接口。 | 🟩 TypeScript | 0 |

[↑ 返回分类导航](#分类导航)

## 应用与工作流

教学、创作和其他具体任务 · **14** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [molly554/whiteboard-ai-tutor](https://github.com/molly554/whiteboard-ai-tutor) | 在互动白板上边讲解边画图，探索可随时打断的教学交互。 | 🟪 HTML | 620 |
| ◆ [rhinorescuejason-cpu/voice-nle-macros-mcp](https://github.com/rhinorescuejason-cpu/voice-nle-macros-mcp) | 面向视频剪辑的语音快捷键和编辑宏。 | 🟩 JavaScript | 0 |
| [yuribeats/prowave](https://github.com/yuribeats/prowave) | 为音乐制作软件提供可供 Skydive 操作的控件。 | 🟨 Rust | 20 |
| [51bodila/skydive\_tv](https://github.com/51bodila/skydive_tv) | 将实时语音与画面交互移到电视上。 | 🟦 Python | 2 |
| [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive) | 仿照屏幕标注体验实现浮动文字框。 | 🟦 Python | 2 |
| [jagathsrujan/engineering-prompt-assistant](https://github.com/jagathsrujan/engineering-prompt-assistant) | 包含工程任务的视觉提示词与操作流程。 | 🟧 Swift | 0 |
| [kgy7247/jumpsuit-skill](https://github.com/kgy7247/jumpsuit-skill) | 通过技能编排观察、规划与执行。 | ⬜ — | 0 |
| [pristren/skydive-codex-workflow-library](https://github.com/pristren/skydive-codex-workflow-library) | 用 Skydive 和 Codex 创建的本地工作流库原型。 | 🟩 JavaScript | 0 |
| [rhinorescuejason-cpu/ai-video-agent-skills](https://github.com/rhinorescuejason-cpu/ai-video-agent-skills) | 提供从屏幕演示到竖屏教程的剪辑流程。 | ⬜ — | 0 |
| [samliu0102-ctrl/is-my-match-a-bot](https://github.com/samliu0102-ctrl/is-my-match-a-bot) | 提供手机镜像与电脑操作配合的使用案例。 | ⬜ — | 0 |
| [sichaozhang1112/rda-simulator](https://github.com/sichaozhang1112/rda-simulator) | 在道路模拟界面上测试交互的示例提示词。 | 🟩 JavaScript | 0 |
| [technomozart/wickline](https://github.com/technomozart/wickline) | 含面向 Skydive 的语音任务简报。 | 🟦 Python | 0 |
| [xfey/skydive-skills](https://github.com/xfey/skydive-skills) | 收集用于图形界面任务的技能。 | 🟦 Python | 0 |
| [zzsystems/tigersystem](https://github.com/zzsystems/tigersystem) | 包含受 Skydive 启发的实时多画板工具。 | 🟦 Python | 0 |

[↑ 返回分类导航](#分类导航)

## 评测与技术分析

实验记录、基准任务和实现分析 · **17** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [anneheartrecord/skydive-eval](https://github.com/anneheartrecord/skydive-eval) | 逐局记录游戏任务的提示词、操作表现与结果。 | 🟦 Python | 1 |
| ◆ [Nexting-ai/open-skydive-bench](https://github.com/Nexting-ai/open-skydive-bench) | 比较任务结果、打断响应和操作延迟，附离线评判器与可复现样例。 | 🟦 Python | 1 |
| [leezhuuuuu/Skydive-Research](https://github.com/leezhuuuuu/Skydive-Research) | 分析流式桌面操作的架构，整理复现实验设计。 | ⬜ — | 26 |
| [aezizhu/skydive-reverse-engineering](https://github.com/aezizhu/skydive-reverse-engineering) | 独立撰写的 macOS 客户端实现分析。 | 🟪 C | 1 |
| [ClementineY/inside-skydive](https://github.com/ClementineY/inside-skydive) | 对照两个 ChatGPT 版本整理客户端结构。 | 🟪 HTML | 1 |
| [nagiflow/thunder-computer-use](https://github.com/nagiflow/thunder-computer-use) | 含针对点击目标任务的性能对照。 | 🟨 Rust | 1 |
| [anoop22/mac-voice-agent-research](https://github.com/anoop22/mac-voice-agent-research) | 探讨在本地 Mac 上运行实时语音桌面智能体的可行性。 | ⬜ — | 0 |
| [divyanshsinghtomar-ds/skydive-teardown](https://github.com/divyanshsinghtomar-ds/skydive-teardown) | 社区撰写的 Mac 端技术拆解。 | ⬜ — | 0 |
| [Hoswan/ai-wiki-public](https://github.com/Hoswan/ai-wiki-public) | 包含对 Skydive 设计的专题分析。 | 🟪 HTML | 0 |
| [jiacongfang/skydive-lightroom-results](https://github.com/jiacongfang/skydive-lightroom-results) | 整理 Lightroom 修图任务、输出和对照查看器，注意区分参与测试的产品。 | 🟦 Python | 0 |
| [LdwS123/skydive-review](https://github.com/LdwS123/skydive-review) | 社区作者对 OpenAI Skydive 使用体验的评分与评述。 | 🟪 HTML | 0 |
| [learningpro/OpenSkyDive](https://github.com/learningpro/OpenSkyDive) | 面向低延迟桌面交互的独立研究。 | ⬜ — | 0 |
| [norbertgrzenkowicz/nstack](https://github.com/norbertgrzenkowicz/nstack) | 记录交互设计参考与人工引导的操作方式。 | 🟩 TypeScript | 0 |
| [shivshil/macos-application-analyzer](https://github.com/shivshil/macos-application-analyzer) | 包含 macOS 应用及其电脑操作接口的分析。 | 🟦 Python | 0 |
| [tcmartin/noground](https://github.com/tcmartin/noground) | 整理对照实验条件和测量结果。 | 🟨 Rust | 0 |
| [thegreatLUCY/mac-jepa](https://github.com/thegreatLUCY/mac-jepa) | 在 macOS 上对比双视图和无画面基线的界面定位效果，记录失败假设。 | 🟦 Python | 0 |
| [tomamateimihaii/Skydive-Lab](https://github.com/tomamateimihaii/Skydive-Lab) | 本地视觉模型与轻量推理实验。 | 🟦 Python | 0 |

[↑ 返回分类导航](#分类导航)

## 专题与案例库

项目清单、使用指南和演示集 · **26** 个项目

| 仓库 | 用途 | 主语言 | ★ |
| --- | --- | --- | ---: |
| ◆ [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) | 按任务浏览机器人实验、公开演示及其项目链接。 | 🟦 Python | 79 |
| ◆ [Wanli-Lee/awesome-skydive](https://github.com/Wanli-Lee/awesome-skydive) | 按应用和任务查找社区视频与一手使用记录。 | 🟦 Python | 9 |
| ◆ [BobQC/Awesome-Skydive-for-Robotics](https://github.com/BobQC/Awesome-Skydive-for-Robotics) | 按智能体与机器人之间的控制接口整理操作案例。 | ⬜ — | 0 |
| [songshikang0111/awesome-REA-cases](https://github.com/songshikang0111/awesome-REA-cases) | 包含 Freefall 重建案例。 | 🟦 Python | 513 |
| [Frank-ZY-Dou/awesome-ai-3d-modeling-robotics](https://github.com/Frank-ZY-Dou/awesome-ai-3d-modeling-robotics) | 包含专门的屏幕控制与机器人案例章节。 | ⬜ — | 107 |
| [kejun/blogpost](https://github.com/kejun/blogpost) | 包含分析流式电脑操作延迟的文章。 | 🟦 Python | 37 |
| [47thtechcorner/RayCodes\_Freefall\_Agent](https://github.com/47thtechcorner/RayCodes_Freefall_Agent) | Freefall 的社区使用说明。 | 🟪 HTML | 8 |
| [Ruiqi-Yan/Awesome-Skydive](https://github.com/Ruiqi-Yan/Awesome-Skydive) | 收集 Skydive 相关项目和资源。 | ⬜ — | 3 |
| [OnlyTerp/skydive-audio-routing](https://github.com/OnlyTerp/skydive-audio-routing) | 记录混合麦克风和视频声音的设置。 | ⬜ — | 2 |
| [sleep2agi/Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) | 汇集替代实现和实时语音、视频交互资源。 | ⬜ — | 2 |
| [az9713/ai-deep-dives](https://github.com/az9713/ai-deep-dives) | 按主题组织相关文章与提示词。 | 🟪 HTML | 1 |
| [shuklaRushi52/free-ai-resources](https://github.com/shuklaRushi52/free-ai-resources) | 包含 ChatGPT Skydive 速查表。 | 🟦 Python | 1 |
| [Valen-Team/valen-team.github.io](https://github.com/Valen-Team/valen-team.github.io) | 包含 Open Skydive 的配套文档。 | 🟪 MDX | 1 |
| [grafikcemm/bilgisayar-ajanlari-rehberi](https://github.com/grafikcemm/bilgisayar-ajanlari-rehberi) | 介绍 Skydive 与其他电脑操作工具的土耳其语指南。 | ⬜ — | 0 |
| [hlyProjectHub/Codex-GPT](https://github.com/hlyProjectHub/Codex-GPT) | 包含 Skydive 与 Codex 的任务选择说明。 | ⬜ — | 0 |
| [inematds/le-sua-mente](https://github.com/inematds/le-sua-mente) | 以葡萄牙语整理任务表达示例。 | 🟪 HTML | 0 |
| [inematds/skydive](https://github.com/inematds/skydive) | 介绍 ChatGPT for Mac 中的 Skydive 与使用案例。 | 🟪 HTML | 0 |
| [koo8chun/skydive-guide](https://github.com/koo8chun/skydive-guide) | 对照免费与开源 Skydive 替代方案的网页指南。 | 🟪 HTML | 0 |
| [lemontia/aron-ai-kit](https://github.com/lemontia/aron-ai-kit) | 含订阅前的体验与使用说明。 | 🟪 HTML | 0 |
| [ltBai/MiniSkydive](https://github.com/ltBai/MiniSkydive) | 介绍 SkyDive-Memory 的语音交互、桌面动作和长期记忆设计。 | 🟪 CSS | 0 |
| [MiniSkydive/miniskydive.github.io](https://github.com/MiniSkydive/miniskydive.github.io) | MiniSkydive 的项目介绍页。 | 🟪 CSS | 0 |
| [prixgigdev3/skydive](https://github.com/prixgigdev3/skydive) | 面向创业者的 Skydive 功能介绍。 | 🟪 HTML | 0 |
| [suwa-sh/zenn-contents](https://github.com/suwa-sh/zenn-contents) | 含日文的 Mac 端交互与确认流程介绍。 | 🟪 Astro | 0 |
| [testxu-2016/openskydivehub-starter-kit](https://github.com/testxu-2016/openskydivehub-starter-kit) | 用于开源桌面助手的配置模板。 | 🟦 Python | 0 |
| [themanojdesai/openskydive-web](https://github.com/themanojdesai/openskydive-web) | OpenSkydive 系列的文档和演示。 | ⬜ — | 0 |
| [timhwang/celery-man-ui](https://github.com/timhwang/celery-man-ui) | 提供可交互的使用指南和 React 样例。 | 🟩 TypeScript | 0 |

[↑ 返回分类导航](#分类导航)

---

项目说明来自上游资料，收录不代表独立验证或官方认可。仿真演示不能证明真机效果。
