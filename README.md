# 太原市一周天气预报热力图

一个纯静态、可直接预览的太原市 7 天天气预报热力图网站。

## 功能

- 未来 7 天逐小时天气热力图
- 本地内置太原示意地图，无第三方地图瓦片/CDN 依赖
- 支持气温、降水概率、相对湿度、10 米风速切换
- 支持动态播放、时间滑块、当前小时定位
- 支持白天/夜晚/自动模式
- 实时更新：默认每 30 分钟刷新一次 Open-Meteo 预报数据
- 稳定性兜底：天气接口失败时自动使用本地离线演示数据，页面仍可打开和播放

## 预览

- 可预览页面：<https://raw.githack.com/3425103436/taiyuan-weather-heatmap/main/index.html>
- GitHub 仓库：<https://github.com/3425103436/taiyuan-weather-heatmap>

> 如需 GitHub Pages，可在仓库 Settings → Pages 中选择 `main / root`，启用后访问：`https://3425103436.github.io/taiyuan-weather-heatmap/`

## 数据说明

天气预报接口：Open-Meteo Forecast API，无需密钥。地图与前端资源全部内置在 `index.html`，减少国内网络访问中由于地图瓦片、字体、前端 CDN 引起的不稳定。
