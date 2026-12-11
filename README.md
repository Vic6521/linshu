# 灵枢

灵枢是一个面向日常健康管理的手机应用。用户可以拍摄舌象或面部照片，由视觉语言模型给出体质倾向和调理建议；也可以进行文本问诊、播放本地舒缓音乐，以及对照视频练习八段锦并由摄像头做姿态比对。

应用名称在手机上显示为「灵枢 · AI」。工程目录是 `lingshu_app`。

## 功能与是否需要模型密钥

| 功能 | 怎么用 | 是否需要 DashScope API Key |
| --- | --- | --- |
| 首页、欢迎页 | 打开应用后自动进入 | 否 |
| 舌诊、面诊 | 底部「问诊」中拍照或从相册选图 | 是，且手机需要能访问外网 |
| 文本问诊 | 问诊页中的文字对话 | 是 |
| 五音播放 | 底部「心灵」 | 否，音频在 `assets/music` |
| 八段锦 | 底部「运动」，使用摄像头和本地示范视频 | 否，姿态识别在手机本地完成 |
| 女神专区 | 底部对应入口，含周期记录等页面 | 页面本身不需要；其中由模型生成的建议需要 |

首页上的睡眠、心率、体质卡片是界面示意，不是实时采集的生理数据。

## 运行环境

- Flutter 3.35 或更高版本。本项目 `pubspec.yaml` 要求 Dart `^3.9.2`，已在 Flutter 3.35.4 / Dart 3.9.2 下完成 `flutter pub get`。
- Android Studio，或已安装 Android SDK 的命令行环境。命令行执行 `flutter doctor`，Android toolchain 一项需要通过。
- 一台 Android 真机，或 Android 模拟器。舌诊、面诊和八段锦要用摄像头，真机更合适。手机需打开开发者选项和 USB 调试。
- 本仓库只包含 Android 与 iOS 工程，没有 Windows 桌面或 Web 工程。iOS 需要在 macOS 上用 Xcode 运行。

## 运行步骤

以下命令以 Windows 为例。先安装 Flutter，并把 Flutter 的 `bin` 目录加入 PATH。

1. 克隆仓库并进入应用目录：

```bat
git clone https://github.com/Vic6521/linshu.git
cd linshu\lingshu_app
```

2. 生成配置文件。仓库里只有模板 `.env.example`，没有可用密钥。不复制这一步，`flutter run` 会因为缺少资源文件 `.env` 而失败。

```bat
copy .env.example .env
```

3. 用编辑器打开 `lingshu_app\.env`，填写 DashScope API Key。只想先看界面、音乐和八段锦时，可以把这一项留空，应用仍能启动；舌诊、面诊和文本问诊会在请求模型时失败。

```
DASHSCOPE_API_KEY=这里换成你的密钥
DASHSCOPE_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
DASHSCOPE_MODEL=qwen3.5-plus
APP_API_BASE_URL=http://127.0.0.1:8787
```

密钥在阿里云百炼控制台创建：<https://bailian.console.aliyun.com/> 。创建后选择兼容 OpenAI 的调用方式，模型可用 `qwen3.5-plus`，也可改成账号里已开通的其他通义千问模型。`.env` 已被 Git 忽略，填写后的文件不会进入仓库。

4. 安装依赖并运行：

```bat
flutter pub get
flutter devices
flutter run
```

`flutter devices` 能看到手机或模拟器后，再执行 `flutter run`。有多台设备时指定一台，例如 `flutter run -d <设备ID>`。

首次编译会下载 Gradle 和 Android 依赖，需要网络，时间会比较长。安装完成后，手机会先播放欢迎视频，大约 8 秒后进入主界面。底部依次是首页、问诊、女神、心灵、运动。

## 老师或他人拿到仓库后如何演示

克隆下来的代码不包含可用的 API Key，因此不能在不配置的情况下直接看到舌诊、面诊和文本问诊的模型结果。

可以这样演示：

1. 按上面的步骤把 `.env.example` 复制为 `.env`。
2. 在自己的电脑上打开这个 `.env`，填入一把有效的 DashScope Key。密钥来源可以是演示者自己的百炼账号，也可以由项目作者另行提供。请通过邮件或即时消息单独发送，不要把密钥写回 GitHub。
3. 保存后执行 `flutter pub get` 和 `flutter run`。
4. 问诊页拍摄或选择一张舌象、面部照片，或进入文本问诊发送一句话，即可看到模型返回。

音乐和八段锦不依赖这把密钥。复制出 `.env` 后即使密钥为空，这两部分也可以操作。

## 后端

当前界面里的音乐来自应用内资源，不需要启动后端。`lingshu_backend` 是一个独立的 Express 服务，提供五音曲目接口，默认没有接到界面上。

如果要单独运行它，需要安装 Node.js，然后：

```bat
cd lingshu_backend
npm install
npm start
```

服务默认监听 `8787` 端口。浏览器访问 `http://127.0.0.1:8787/health`，返回 `{"ok":true}` 即表示已启动。

## 常见问题

- 提示找不到 `.env`：还没有执行 `copy .env.example .env`。
- 舌诊或问诊失败：检查 `.env` 里的密钥是否完整、账号是否开通对应模型、手机能否访问外网。改完 `.env` 后需要重新执行 `flutter run`，热重载不会重新打包这个资源文件。
- `flutter devices` 为空：确认手机已解锁、已允许 USB 调试，或先在 Android Studio 里启动模拟器。
- Android toolchain 报错：打开 Android Studio 的 SDK Manager，安装 Android SDK 和对应的 Build-Tools，然后重新执行 `flutter doctor`。
