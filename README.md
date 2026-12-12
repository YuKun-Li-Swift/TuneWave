<div align="center">

# 🎵 TuneWave · 悦音音乐

### 由「闪电工作室」呈现 · Apple Watch 上的网易云音乐播放器

**为手腕而生的「离线优先」在线音乐播放器**

![watchOS 10+](https://img.shields.io/badge/watchOS-10.0%2B-1F8DEC?logo=apple&logoColor=white)
![Swift 5](https://img.shields.io/badge/Swift-5-FA7343?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0B84FF?logo=apple&logoColor=white)
![SwiftData](https://img.shields.io/badge/SwiftData-2E7CF6)
![MIT License](https://img.shields.io/badge/License-MIT-97CA00)
[![CI](https://github.com/YuKun-Li-Swift/TuneWave/actions/workflows/ci.yml/badge.svg)](https://github.com/YuKun-Li-Swift/TuneWave/actions/workflows/ci.yml)

**歌单播放 · 双语歌词 · 耳机遥控 · 0.5–5× 倍速 · 扫码登录 · 批量下载**

</div>

---

## ✨ 功能特性

| 能力 | 说明 |
|---|---|
| 📥 **离线优先播放** | 音频、封面、歌词先下载落地，播放时读本地喂给 AVPlayer——放下手腕断网也照常播 |
| 🎶 **三种播放模式** | 单曲循环 / 列表循环 / 随机（优先从未播放过的歌里抽），选择自动记忆 |
| 💬 **双语歌词** | LRC 原文 + 译文解析，60fps 时间轴高亮，watchOS 10 独立视图适配 |
| 🎨 **流体动态背景** | 内嵌 ColorThief 从专辑封面提取 9 色，生成随播放律动的背景动画 |
| 🎧 **耳机 / 锁屏遥控** | Now Play 封面曲名、上/下一曲、±10s、0.5×–5× 倍速；按歌单长度自动切换按钮策略 |
| 📲 **三种登录方式** | 扫码 / 验证码 / 密码；Cookie 加密落库并自动续期 |
| 📦 **批量下载与存储管理** | 歌单批量下载、存储统计、离线垃圾清理 |
| 🌐 **弱网友好** | `waitsForConnectivity`：放下手腕请求挂起、抬腕自动继续，而不是弹「网络错误」 |
| 🧠 **内存安全** | 三层 Shell 设计，App 300MB 内存水位内，歌单再大也不会把音频 Data 一次读进内存 |
| ⚖️ **音质按场景取舍** | 在线播放 64k 换加载速度，下载缓存 320k 换音质 |

## 🏗️ 架构一览

```mermaid
flowchart TB
    subgraph UI["View 层 · SwiftUI"]
        A["播放页 / 歌单 / 登录 / 设置"]
    end
    subgraph LOGIC["状态与逻辑层"]
        B["MusicPlayerHolder<br/>播放引擎 · 切歌 · NowPlay"]
        C["MusicLoader<br/>四步下载管线"]
        D["PlayListModel<br/>歌单拉取与并行解析"]
        E["LyricsModel · YiLoginModel<br/>歌词解析 · 登录续期"]
    end
    subgraph DATA["持久化 · SwiftData"]
        F["YiMusic<br/>音频 / 封面 / 歌词 externalStorage"]
        G["YiUser<br/>Cookie 加密存储"]
    end
    subgraph NET["网络层"]
        H["Alamofire / URLSession<br/>waitsForConnectivity · 1h 超时"]
        I["自建 NeteaseCloudMusicApi 后端"]
    end
    A --> B
    A --> C
    A --> D
    B --> F
    C --> F
    C --> H
    D --> H
    E --> H
    E --> G
    H --> I
```

## 🧠 三个关键设计

### 1️⃣ 「在线只是幌子，一切按本地对待」

手表后台断网、前台网速也慢，所以不做流式播放：**先把歌完整下载到本地，播放永远走本地文件**。在线与离线只是「取音源」的差别，之后的链路完全一致。

### 2️⃣ 三层 Shell，压住内存水位

| 类型 | 携带内容 | 用途 |
|---|---|---|
| `YiMusicShell` | 仅 `musicID` | 最轻量，随机播放的已播记录 |
| `YiMusicDetailedShell` | 曲名、封面临时 URL | 列表渲染 |
| `YiMusic`（模型本体） | 完整音频 / 封面 Data | 播放与落库 |

列表永远只持有轻量壳，点歌时才回查数据库取出本体。

### 3️⃣ 四步下载管线

| 步骤 | 内容 |
|---|---|
| step1 | `/song/url` 取链接：在线 `br=64000`（求快），下载 `br=320000`（求质） |
| step2 | 封面：在线取小图，下载取大图 |
| step3 | `/lyric` 拉原文 + 译文 |
| step4 | 音频直链下载（永不过期超时），带实时进度 |

step1 必须先于 step4，其余可并行。

## 🚀 快速开始

**前置条件**：macOS + Xcode 15.4 及以上 · Apple Watch（watchOS 10+）或模拟器 · 一个自建的 [NeteaseCloudMusicApi](https://gitlab.com/Binaryify/neteasecloudmusicapi) 后端

**1 · 部署后端**

```bash
npm install -g NeteaseCloudMusicApi
NeteaseCloudMusicApi        # 默认监听 http://localhost:3000
```

**2 · 填写后端地址**（克隆后必做）

编辑 `TuneWave Watch App/Environments.swift`：

```swift
let baseAPI = "http://192.168.1.100:3000"  // 改成你部署的地址
let developerContact = "你的联系方式"        // 出错弹窗里展示给用户
```

**3 · 运行**

用 Xcode 打开 `TuneWave.xcodeproj` → 选择 scheme **TuneWave Watch App** → 目标选 Apple Watch 真机或 watchOS 模拟器 → ⌘R。

> ℹ️ 扫码登录的 unikey 直连网易云官方接口，其余接口全部走你自建的后端。

## 🔌 用到的后端接口

| 分类 | 路由 | 说明 |
|---|---|---|
| 登录 | `/captcha/sent` `/login/cellphone` | 验证码 / 密码登录 |
| | `/login/status` `/user/detail` `/login/refresh` | 登录态与 Cookie 续期 |
| | `/login/qr/check` | 扫码轮询（801 待扫 / 802 待确认 / 800 取消 / 803 成功） |
| 歌单 | `/user/playlist` `/playlist/detail` `/playlist/track/all` | 我的歌单与曲目（单次上限 1000 首） |
| 音频 | `/song/url` `/lyric` | 播放链接与歌词 |

## 📁 项目结构

```
TuneWave Watch App/          # 主体：watchOS App
├── Music/                   # 播放引擎、下载管线、歌词
│   ├── PlayerHolder/        #   AVPlayer · NowPlay · 远程控制 · 音频会话
│   ├── Lyrics/              #   LRC 解析与高亮（含 OS10 适配）
│   └── BatchDownload/       #   批量下载
├── Login/                   # 密码 / 验证码 / 扫码登录
├── PlayList/                # 歌单拉取、在线 → 本地映射
├── SettingPgae/             # 设置：清理空间 / 按钮模式 / 静音模式
├── UserContainer/           # SwiftData 用户与 Cookie 模型
├── ColorThiefSwift/         # 内嵌取色算法（动态背景）
├── ErrorHandler/            # 统一的本地化错误文案
├── Environments.swift       # ★ 后端地址，克隆后必改
└── TuneWaveApp.swift        # 入口

TuneWave/                    # iOS 配套 target（目前为占位工程）
.github/workflows/ci.yml     # 持续集成
```

## 🤖 持续集成

每次 push / PR 自动运行（[Actions](https://github.com/YuKun-Li-Swift/TuneWave/actions)）：

1. **仓库卫生检查**（ubuntu）：README 非空、仓库不含 `.DS_Store`
2. **watchOS 编译验证**（macos-15）：探测 scheme 后以 `generic/platform=watchOS Simulator` 编译、关闭代码签名；仓库未共享 scheme 时自动回退 `-target` 方式

> 当前测试 target 仍为 Xcode 模板占位，暂未纳入 CI。

## ⚖️ 免责声明

- 本 App **不是网易云音乐官方应用**，与网易云及其商标无任何关系；
- 开发者不提供任何音乐资源，**音乐版权归属网易云所有**，登录使用的是你自己的网易云账号；
- 仅供个人技术验证，**不进行任何商业行为**；
- 源代码依照 [MIT 许可证](LICENSE) 开源。

## 📄 License

MIT © YuKun Li
