# lingshu_app

灵枢中医健康应用。项目介绍、运行环境和演示方式见仓库根目录 [README.md](../README.md)。

## 运行

在本目录执行：

```bat
copy .env.example .env
flutter pub get
flutter devices
flutter run
```

把 `.env` 中的 `DASHSCOPE_API_KEY` 换成有效的阿里云百炼密钥后，舌诊、面诊和文本问诊才会返回模型结果。密钥留空时，应用可以打开，音乐和八段锦仍可使用。`.env` 不会被提交到 Git。改完 `.env` 后需要重新执行 `flutter run`。
