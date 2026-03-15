# 天气音乐页面（Open‑Meteo）

[English](README.en.md) | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

这是一个基于 Open‑Meteo 天气数据的静态页面示例。
页面会根据当前天气自动切换背景（晴/多云/雨/雪/夜间），并显示温度 / 湿度 / 风速，同时内嵌音乐播放器。

## 运行方式

### 1) 直接打开 `index.html`
在文件管理器中双击 `index.html` 直接打开即可（如果浏览器允许本地文件访问）。

### 2) 用本地服务器（推荐）
在项目根目录运行：

```powershell
python -m http.server 8000
```

然后访问：

```
http://localhost:8000
```

## 文件说明

- `index.html`：主页面
- `api.txt`：本地 mock 数据（可用于离线测试）
- `wallhaven-*.jpg/png`：背景图（不同天气使用不同图片）

## 图片来源

背景图片来自 wallhaven.cc（`wallhaven-*.jpg/png`），请根据该站点的使用许可进行分发或替换。

## 音乐来源

内嵌播放器使用的是网易云音乐外链（`music.163.com`），请遵循该平台的版权与使用规则。

## 说明

- 天气数据来自 Open‑Meteo 官方接口，无需 API Key。
- 页面通过 JS 实时请求天气并根据温度、湿度、时间切换主题。

## 其他语言

本项目也提供多语言版本：
- `README.en.md`（英文）
- `README.fr.md`（法文）
- `README.es.md`（西班牙文）
- `README.ru.md`（俄文）
- `README.ar.md`（阿拉伯文）
