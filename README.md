# 翻译悬浮球 · Android 悬浮窗翻译应用

一个**免 root** 的 Android 悬浮窗翻译工具：任何应用上方都能呼出小圆点，输入即译；也支持框选截屏 OCR 翻译、四六级 / 考研词书高亮、离线模型兜底。

> 零服务器、零账号。联网时走在线翻译，**断网时自动降级到设备端模型**，不联网也能翻。

**⬇ [下载 APK](https://github.com/cnmddnmdb/Floating-window/releases/latest)** · 当前 v1.1 · Debug 签名，安装时需允许「未知来源」

---

## ✨ 功能特性

### 翻译
- 🎈 **悬浮圆点**：全局悬浮、可拖动、位置记忆；单击展开 / 上滑收起
- 🌐 **在线翻译**：MyMemory 公共 API
- 📴 **离线翻译**：设备端运行 **NLLB-600M**（Meta，1.3GB，int8 量化，覆盖 200 种语言）与 **Opus-MT**（108MB，轻量快速），另有 ML Kit 最省电档
- 🔁 **三级降级链**：在线 API → 你指定的本地模型 → 其它已装模型，任一级失败自动往下走
- 🎛️ **模式可切**：在线优先 / 只用本地（完全不联网）
- 📖 **句中释义**：独立的释义模型，两档可选（标准版 483MB 求快、高精度版约 1.2GB 求准）

### 取词
- 🖼️ **拍照英语**：拍照或从相册选图 → OCR 整页识别 → **点词查释义、按住滑选短语**；命中的短语与可收藏词用不同颜色标注，可收藏短语，也可一键全文翻译
- ✍️ **文本输入**：直接输入即译，支持中英互译
- 📚 **词书高亮**：四级 / 六级 / 考研 / 高考 / 中考词汇加粗标注（词汇表内置）
- 📖 **词汇解释**：内置 7000+ 离线词典，Free Dictionary API 兜底
- ⭐ **生词本**：查到的词可收藏入库，按词书归类

### 外观与交互
- 🎨 **自定义配色**：圆点 RGB 调色 + 20 种预设色，全局 UI 跟随变色
- 🏠 **底部栏交互**：单击弹簧动画收起 / 展开内容区
- 📜 **智能滚动条**：结果区超过 10 行自动出现

## 📱 界面预览

| 主界面 | 悬浮翻译 |
|---|---|
| ![主界面](部分预览图/01-主界面.jpg) | ![悬浮翻译](部分预览图/02-悬浮翻译.jpg) |

| 离线模型 | 拍照英语 |
|---|---|
| ![离线模型](部分预览图/03-离线模型.jpg) | ![拍照英语](部分预览图/04-拍照英语.jpg) |

更多截图见 [`部分预览图/`](部分预览图/)

## 🛠️ 技术栈

| 项 | 说明 |
|---|---|
| 语言 / UI | Kotlin，单模块，ViewBinding |
| 最低支持 | Android 8.0（API 26），targetSdk 34 |
| 在线翻译 | MyMemory（免费）、Free Dictionary API（词义兜底） |
| 离线翻译 | NLLB-600M、Opus-MT（设备端推理） |
| OCR | Google ML Kit 文字识别（中英，设备端推理，免网络） |
| 网络 | OkHttp 4 + Kotlin Coroutines |
| 动画 | SpringAnimation（androidx.dynamicanimation） |

## 🚀 构建与安装

### 方式一：Android Studio
直接打开项目根目录，等 Gradle Sync 完成后点 Run。

### 方式二：命令行（Windows）

1. 安装 JDK 17 与 Android SDK（含 Platform 34），或先用 Android Studio 打开一次让依赖自动下载；
2. 执行：

```powershell
.\build-apk.ps1
```

产物：`app\build\outputs\apk\debug\app-debug.apk`

3. 手机开启「开发者模式 + USB 调试」后安装：

```bash
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

### 首次使用

1. 打开 App → 授予「悬浮窗」（显示在其他应用上层）与「屏幕捕获」权限；
2. 需要离线翻译的话，在「模型设置」里下载端上模型；
3. 回到任意界面，点圆点输入文本即可翻译。

## 📂 项目结构

```
TranslateApp/
├── app/src/main/java/com/translate/app/
│   ├── MainActivity.kt              # 主界面（权限引导 / 设置入口）
│   ├── FloatingService.kt           # 圆点悬浮窗服务（核心）
│   ├── SquareFloatService.kt        # 截屏翻译方形悬浮窗
│   ├── ProjectionPermissionActivity.kt # 屏幕捕获授权
│   ├── TranslateHelper.kt           # 在线翻译 API 封装
│   ├── MtText.kt / NllbLanguages.kt # 端上翻译模型的文本处理与语种表
│   ├── ModelSettingsActivity.kt     # 模型下载与模式切换
│   ├── DictionaryManager.kt         # 离线词典管理
│   ├── WordBooks.kt 等              # 五套词书词汇表
│   └── SettingsActivity.kt          # 设置页
├── app/src/main/assets/dictionary.json  # 离线词典
├── 部分预览图/                      # 界面截图
├── build-apk.ps1                    # 一键编译脚本
└── app/build.gradle                 # 依赖配置
```

## ⚠️ 已知限制 / Roadmap

- 在线翻译依赖 MyMemory 免费接口，长句质量一般；`TranslateHelper.kt` 里可替换成任意商用 API
- **截屏翻译（方形悬浮窗框选 OCR）目前不稳定**：屏幕捕获授权与部分机型的悬浮窗层级存在冲突，取词偶尔失败。代码保留在 `SquareFloatService.kt`，正在调整，暂不建议作为主要取词方式
- 端上模型首次需自行下载，占用空间较大（NLLB-600M 1.3GB、Opus-MT 108MB、句中释义高精度版约 1.2GB），建议 Wi-Fi 下下载
- OCR 仅支持中英（ML Kit 内置模型）
- 待做：更多翻译源接入、通知栏快捷磁贴、深色模式

## 📄 License

[MIT](LICENSE)
