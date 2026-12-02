# YuriStream

**抖音直播录制 · 弹幕采集 · AI 内容分析一体化工具**

基于 [DouyinLiveRecorder](https://github.com/ihmily/DouyinLiveRecorder) 深度二次开发，
整合 [douyinLive](https://github.com/jwwsjlm/douyinLive) Go 弹幕网关，
实现「开播自动录制 → 弹幕时间轴对齐 → AI 内容总结 → B站投稿」的全流程自动化。

> 本项目仅用于学习与技术交流，请遵守相关法律法规及平台用户协议，勿用于商业用途。

---

## ✨ 功能特性

- 📹 **多平台直播录制** — 基于 ffmpeg 无重编码拉流，支持抖音 / 快手 / B站 / 虎牙 / 斗鱼 / TikTok 等 50+ 平台；画质选择、按时分片、自动转封装（MP4/M4A/MP3）
- 💬 **抖音弹幕采集** — 本地 WebSocket 网关直采，弹幕按 JSONL 落盘；时间戳以录制锚点对齐，ffmpeg 断流重录零漂移；合并分片时自动重映射并标记画面缺口
- 🎬 **边录边播 / 仅转播** — 独立 HLS 打包进程，与录制互不干扰，秒开低延迟
- 🎵 **AI 内容分析** — SenseVoice / faster-whisper 语音转写 → LLM 时间轴总结（闲聊/唱歌/游戏/感谢分段）→ 歌单提取：Shazam / ACRCloud 指纹投票（二分防吞歌、弱命中降权）+ 本地歌词库检索（汉字+拼音双通道）+ LLM 三票仲裁；置信度 high/mid/low 分层，人工修改自动学习为别名表与补丁，重跑终身重放
- 📤 **B站投稿助手** — 一键生成标题/简介/可点击歌单时间戳，转载来源自动解析（用户主页 → 稳定直播间地址）
- 🖥️ **Web 管理界面** — Vue3 + Element Plus + FastAPI：监控管理、录像树、分片合并、AI 总结弹窗、内嵌 canvas 弹幕引擎（B站同款方案）全部在浏览器完成

---

## 🏗️ 架构

```
                     ┌──────────────────────────────────┐
  抖音服务器 ←─WSS──► │   douyinLive (Go 弹幕网关)        │
  (protobuf 弹幕)     │ 签名 · 浏览器指纹 · 重连 · 解析   │
                     └──────────┬───────────────────────┘
                                │ 本地 WS  ws://127.0.0.1:1088/ws/{room}
                                ▼
                        ┌───────────────┐ ◄── 开播检测 / 拉流地址
                        │   collector   │
                        │ 弹幕落盘+台账 │
                        └──────┬────────┘
                               │ .danmaku.jsonl / segments.json
 ┌────────────┐  ffmpeg拉流    ▼
 │  recorder  │ ──────────► 录像分片 ──合并──► 弹幕时间轴重映射(缺口丢弃)
 │  (Python)  │
 └────────────┘                          │
                                         ▼
                     ┌────────────────────────────────────┐
                     │  webapi (FastAPI) + App.vue (Vue3) │
                     │ 播放·弹幕·SSE·AI分析·投稿·监控管理  │
                     └────────────────────────────────────┘
```

| 组件 | 来源 | 职责 |
|---|---|---|
| `douyinLive` | [jwwsjlm/douyinLive](https://github.com/jwwsjlm/douyinLive) (Go) | 抖音弹幕协议网关，**防风控核心** |
| `recorder` | fork 自 [ihmily/DouyinLiveRecorder](https://github.com/ihmily/DouyinLiveRecorder) | 多平台直播流拉取与录制 |
| `src/danmaku/collector.py` | 自研 sidecar | 弹幕与录像分片的时间轴对齐 |
| `webapi.py` / `App.vue` | 自研 | Web 管理、HLS 转播、弹幕播放器 |
| `analysis.py` | 自研 | ASR 转写 + LLM 时间轴 + 歌单识别流水线 |
| `bili_intro.py` | 自研 | B站投稿 payload 生成 |

职责边界：**Go 网关不碰落盘，collector 不碰协议，recorder 不碰弹幕**——任何一层都可以单独替换。

---

## 🛡️ 防风控设计

抖音的风控本质在回答一个问题：「你是真人浏览器吗？」本项目从四层递进伪装。

### 第一层：签名体系 —— 证明「算得对」

| 场景 | 算法 | 实现 |
|---|---|---|
| WS 握手 `signature` | 13 参数 canonical 串 → MD5 得 X-MS-STUB → webmssdk.js 算法 → 16 字符 | Go **原生复刻**（RC4 + 双重 MD5 + 自定义 base64 字母表 `Dkdpgh4ZKsQB80/...`），与插桩原版 JS **逐字节差分测试**；原生握手失败自动降级 **Goja 嵌入式 JS 引擎**跑真 webmssdk.js（同会话 UA/Cookie/指纹绑定）；再不行可切 TikHub 在线签名 |
| HTTP `a_bogus` | SM3 国密哈希三轮 + RC4(key=`y`) + s4 魔改 base64 编码表 | Go 原生，SM3 经官方测试向量校验，参数顺序对齐浏览器抓包 |
| App 端 `X-Bogus` | JSVMP 虚拟机混淆 | Node.js 执行 `x-bogus.js` |

### 第二层：身份指纹 —— 证明「长得像」

- **传输层**：req/v3 `ImpersonateChrome` 伪装 TLS ClientHello（JA3）/ HTTP/2 指纹（Chrome 133），连 HTTP/3 都保持一致
- **Web 画像**：每会话随机抽选 5 套预设之一（如 1080p+RTX3060 / 125% 缩放+Iris Xe），屏幕/可用区/窗口内外尺寸自洽（inner < outer < screen），WebGL 显卡字符串、canvas 种子、时区 -480、zh-CN 全对齐——**画像参数会真实流入 web/enter、im/fetch、WS 查询串三处**
- **PC 桌面画像**：完整复刻 Electron 客户端——`douyin/8.5.1 ... awemePcClient/8.5.1 buildId/469669512` UA；`X-AWEME-*` 专有头（设备名 = MD5 派生 32 位 hex，GUID = SHA512 派生 128 位）；Client Hints 只声明 `Chromium` 不含 `Google Chrome`；13 个桌面端固定 Cookie
- **动态轮换**：重连时更换 UA + 整套指纹（最短间隔 8s）；连续失败重建 HTTP 客户端（TLS 会话缓存一并清除）

### 第三层：行为节奏 —— 证明「动得像」

- 应用层 protobuf 心跳（`hb` 帧），周期 10s 或采用握手响应 `ping-interval`
- 每条消息回 ACK，**逐字节回显帧头 `im-internal_ext` 原值**（与 Response 内同名字段存在系统性差异，回错即暴露）
- 重连指数退避 1.5s → 60s + ≤1200ms 随机抖动
- 状态防抖：WS 断线后用 HTTP 兜底探测，**连续 2 次确认离线才断开**，单次抖动不断线
- 匿名会话探测连续失败 3 次才轮换身份，绝不每轮轮询都换（那样反而像机器）
- 多客户端查同一房间：singleflight 探测合并 + 8 路信号量限流，不自我 DDoS
- 无 Cookie 时自动注册匿名 `ttwid`（注册接口 2s 超时回退直播首页获取）

### 第四层：状态语义 —— 「错得对」

把上游响应分三态，防止把「被风控」误判成「不存在」：

| 状态 | 判定 | 行为 |
|---|---|---|
| 确认在线 | web/enter `status=2` / 页面 SSR 状态 | 建立 WS 推送 |
| 确认离线 | `status=4` 或页面「直播已结束」 | 进入轮询监控 |
| **未知/受限** | HTTP 200 验证页、web/enter 空响应、解析不出状态 | 报「上游可能受限」，提示配 Cookie / 换 IP，**保留客户端等待**——只有明确 404/410 才判定房间不存在 |

### 基础设施

- **Cookie**：配置 Cookie 优先，可按房间独立配置；发送前查重排序，日志脱敏不泄露
- **代理**：HTTP CONNECT / SOCKS5，支持按房间固定代理；走代理时自动关闭 HTTP/3 防传输指纹不一致；环境代理规则一次性快照，HTTP 重建与 WS 拨号行为一致
- **采集端限速**：主播名解析信号量限流（2 并发），Shazam 识别 1.5s 间隔 + 请求预算上限

---

## 🚀 快速开始

### 1. 启动弹幕网关（douyinLive）

```bash
# 需要 Go 1.24+
cd douyinLive
cp config.example.yaml config.yaml   # 按需配置 cookie / 代理 / 协议画像
go run ./cmd/douyinLive              # 监听 ws://127.0.0.1:1088
```

### 2. 安装录制端依赖

```bash
pip install fastapi uvicorn httpx websockets loguru execjs tqdm distro requests
pip install faster-whisper funasr inaSpeechSegmenter pypinyin scikit-learn rapidfuzz shazamio
# ffmpeg 需加入 PATH（首次运行可自动下载）
```

### 3. 启动 Web 服务

```bash
python webapi.py        # 默认 127.0.0.1:8000，YS_PORT 可改端口
```

打开浏览器访问 `http://127.0.0.1:8000`：粘贴直播间 URL → 解析 → 开始录制。
录制中的会话自动挂接弹幕采集；点「观看直播」边录边播；录像树里点「视频总结」生成时间轴与歌单。

### 4. 环境变量（.env）

| 变量 | 默认 | 说明 |
|---|---|---|
| `ASR_MODEL` | `small` | faster-whisper 模型尺寸（2核 CPU 建议 `base`） |
| `ASR_PROVIDER` | `sensevoice` | `sensevoice` / `whisper` |
| `SONG_PROVIDER` | 空 | `shazam` 或 `acrcloud`（空=不识别歌曲） |
| `ACR_HOST` / `ACR_ACCESS_KEY` / `ACR_ACCESS_SECRET` | - | ACRCloud 凭证（免费额度） |
| `RECOG_SCAN_INTERVAL` | 0 | 全量粗扫间隔秒数（0=关闭；60 ≈ ¥2.4/场 基本不漏歌） |
| `LLM_BASE_URL` / `LLM_API_KEY` / `LLM_MODEL` | OpenAI / - / `gpt-4o-mini` | 任意 OpenAI 兼容接口 |
| `DANMU_WS_BASE` | `ws://127.0.0.1:1088/ws/` | 弹幕网关地址 |
| `YS_PORT` | `8000` | Web 服务端口 |

---

## 📁 目录结构

```
├── main.py                  # 录制主循环（监控/拉流/转封装/推送）
├── webapi.py                # FastAPI：状态/管理/播放/合并/AI/弹幕接口
├── App.vue                  # Vue3 前端（弹幕引擎/播放器/管理界面）
├── analysis.py              # AI 分析流水线（转写→总结→歌单识别）
├── bili_intro.py            # B站投稿 payload 生成
├── msg_push.py              # 开播/关播推送（钉钉/微信/TG/Bark/ntfy/邮箱…）
├── config/
│   ├── config.ini           # 录制/推送/Cookie 配置
│   ├── URL_config.ini       # 监控列表（唯一事实源，Web 增删即改此文件）
│   └── danmaku_config.ini   # 按主播弹幕开关
├── src/
│   ├── spider.py            # 50+ 平台直播流地址解析
│   ├── stream.py            # 画质选择/源地址优选
│   ├── ab_sign.py           # a_bogus 签名（SM3+RC4）
│   ├── room.py              # 房间号换算（主页/短链 → web_rid）
│   └── danmaku/collector.py # 弹幕采集 sidecar（jsonl+分段台账+重映射）
├── js/                      # 各平台签名脚本（x-bogus/taobao/migu/liveme/…）
├── play_cache/              # 转封装/AI 分析/歌词库缓存（源录像永不修改）
└── downloads/               # 录像输出目录
```

---

## 🙏 致谢

- [ihmily/DouyinLiveRecorder](https://github.com/ihmily/DouyinLiveRecorder) — 录制底座
- [jwwsjlm/douyinLive](https://github.com/jwwsjlm/douyinLive) — 抖音弹幕协议与签名实现
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) / [FunASR SenseVoice](https://github.com/modelscope/FunASR) / [inaSpeechSegmenter](https://github.com/ina-foss/inaSpeechSegmenter) — 语音与音乐段检测
- [shazamio](https://github.com/dotX12/shazamio) / [ACRCloud](https://www.acrcloud.cn) — 歌曲指纹
- [hls.js](https://github.com/video-dev/hls.js) / [Element Plus](https://element-plus.org) — 前端播放与组件

## ⚠️ 免责声明

本项目仅供个人学习与技术研究使用。使用本项目产生的任何数据，请遵守《中华人民共和国网络安全法》《中华人民共和国著作权法》及目标平台用户协议，**禁止用于任何商业用途**。录制他人直播内容并传播可能侵犯主播及平台权益，由此产生的一切法律责任由使用者自行承担。
