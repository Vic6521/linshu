# lingshu_app

灵枢 · AI 的 Flutter 工程。项目背景、功能和技术说明见仓库根目录 [README.md](../README.md)。

## 运行

舌诊、面诊和文本问诊需要你自己的 DashScope API Key。打开 [阿里云百炼控制台](https://bailian.console.aliyun.com/) 申请，不要使用他人的密钥。

在本目录执行：

```bat
copy .env.example .env
```

编辑 `.env`，把 `DASHSCOPE_API_KEY` 换成刚申请的密钥，然后：

```bat
flutter pub get
flutter devices
flutter run
```

密钥留空时应用可以打开，音乐和八段锦仍可使用。`.env` 不会被提交到 Git。改完 `.env` 后需要重新执行 `flutter run`。
