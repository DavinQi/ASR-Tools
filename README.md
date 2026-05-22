# ASR-Tools

> 一站式语音识别与 AI 对话调试工具集。基于纯前端技术（HTML/CSS/JS）构建，无需后端即可运行，用于 WS 语音实时字幕、录音转 MP3、流式 AI 会话等场景的调试与验证。

## 在线体验

直接打开 `docs/index.html` 即可使用工具集导航页，或单独在浏览器中打开各工具页面。

```bash
# 方式一：直接用浏览器打开
docs/index.html

# 方式二：启动本地静态服务器（推荐，避免跨域限制）
cd docs && python3 -m http.server 8080
# 然后访问 http://localhost:8080
```

## 功能概览

| 工具 | 文件 | 核心能力 |
|------|------|----------|
| 实时语音识别 | `lod-media.html` | 捕获系统音频，通过 WebSocket 实时传输至 Fun-ASR 服务，即时显示识别结果 |
| AI Agent 对话 | `chat-aliAgent-Stream.html` | 阿里云百炼智能助手流式对话，支持思考过程展示、会话管理与打字机效果 |
| 多格式音频流提取 | `lod-webm-many.html` | 上传音频文件（WebM/MP3/WAV/OGG/M4A/FLAC/AAC 等），模拟双声道独立配置与实时识别 |
| 本地 Docker 测试 | `local-docker.html` | 针对本地 Docker 容器化部署的 ASR 服务进行连通性与功能验证 |
| 本地录音下载 | `system-audio-to-mp3.html` | 录制系统/麦克风音频并导出为 MP3 格式，用于数据测试与样本留存 |

## 快速开始
## 预览地址 
https://davinqi.github.io/ASR-Tools

![image.png](https://img.cdn.apipost.cn/client/user/1391646/avatar/78805a221a988e79ef3f42d7c5bfd4186a0ffd537761c.png "image.png")

1. **克隆仓库**
   ```bash
   git clone https://github.com/DavinQi/ASR-Tools
   cd ASR-Tools
   ```

2. **启动工具**
   - 若仅需使用 AI 对话或本地录音功能，直接用浏览器打开对应 HTML 文件即可。
   - 若需测试实时语音识别，请先部署后端 ASR 服务（默认连接 `ws://localhost:8080/ws/asr`），再打开 `lod-media.html` 或 `local-docker.html`。

3. **配置后端地址**
   - 各工具页面内通常包含可编辑的服务地址输入框，按实际部署环境修改 WebSocket / HTTP 接口地址即可。

## 项目结构

```
ASR-Tools/
├── README.md                          # 项目说明
└── docs/                              # 工具集目录
    ├── index.html                     # 工具导航首页
    ├── lod-media.html                 # 实时语音识别
    ├── chat-aliAgent-Stream.html      # AI Agent 流式对话
    ├── lod-webm-many.html             # 多格式音频流提取
    ├── local-docker.html              # 本地 Docker 测试
    └── system-audio-to-mp3.html       # 本地录音下载
```

## 浏览器支持

- Chrome / Edge / Firefox 最新稳定版
- 需要支持 Web Audio API、WebSocket、MediaDevices.getUserMedia
- 建议使用 HTTPS 或 localhost 环境，以确保麦克风/系统音频采集权限正常申请

## 注意事项

- 部分功能（如系统音频捕获）依赖于浏览器权限，首次使用时请允许相关权限申请。
- 实时语音识别工具默认连接本地 ASR 服务，请确保服务已启动或修改页面中的连接地址。
- 各工具为独立单页应用，可直接复制单个 HTML 文件到目标环境使用。

## License

[MIT](LICENSE)
