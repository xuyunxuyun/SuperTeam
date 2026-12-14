# 第三方组件许可声明

> 本项目画布目录 `canvas/script/` 与 `SuperLive/canvas/script/` 下的库文件、字体、地图数据，
> 均为第三方组件，**不受本项目 CC BY-NC-SA 4.0 许可证约束**，各自遵循其原始许可证。
> 本文件汇总其许可类型、版权归属与来源，以便使用者履行相应的署名与保留义务。

---

## 一、JavaScript / CSS 库

| 本地文件 | 组件 | 版本 | 许可证 | 版权人 | 来源 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `canvas/script/echarts-5.5.0.min.js`<br>`SuperLive/canvas/script/echarts-5.5.0.min.js` | Apache ECharts | 5.5.0 | Apache-2.0 | Apache Software Foundation | cdn.jsdelivr.net/npm/echarts@5.5.0 |
| `canvas/script/vis-network-9.1.2.min.js` | vis-network | 9.1.2 | MIT | Almende B.V. 与 visjs contributors | cdn.jsdelivr.net/npm/vis-network@9.1.2 |
| `SuperLive/canvas/script/vis-network-9.1.9.min.js` | vis-network | 9.1.9 | MIT | visjs contributors | unpkg.com/vis-network@9.1.9 |
| `canvas/script/html2canvas-1.4.1.min.js` | html2canvas | 1.4.1 | MIT | Niklas von Hertzen | cdn.jsdelivr.net/npm/html2canvas@1.4.1 |
| `canvas/script/gridstack-10.3.1-all.js`<br>`canvas/script/gridstack-10.3.1.min.css` | gridstack | 10.3.1 | MIT | gridstack contributors | cdn.jsdelivr.net/npm/gridstack@10.3.1 |
| `SuperLive/canvas/script/jszip-3.10.1.min.js` | JSZip | 3.10.1 | MIT 或 GPLv3（双许可，使用者任选） | Stuart Knightley 等 | cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1 |
| `canvas/script/lame-1.2.0.all.js` | lamejs | 1.2.0 | LGPL-3.0 | lamejs contributors | cdn.jsdelivr.net/npm/lamejs@1.2.0 |
| `SuperLive/canvas/script/lame-1.2.1.min.js` | lamejs | 1.2.1 | LGPL-3.0 | lamejs contributors | cdn.jsdelivr.net/npm/lamejs@1.2.1 |
| `SuperLive/canvas/script/oxipng-2.3.0.mjs` | @jsquash/oxipng（WASM 版） | 2.3.0 | Apache-2.0 | jsquash contributors | cdn.jsdelivr.net/npm/@jsquash/oxipng@2.3.0 |
| `canvas/script/fontawesome-all-6.0.0-beta3.min.css`<br>`SuperLive/canvas/script/fontawesome-all-6.0.0-beta3.min.css` | Font Awesome Free | 6.0.0-beta3 | 图标 CC BY 4.0／字体 SIL OFL 1.1／代码 MIT | Fonticons, Inc. | cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3 |

## 二、字体文件

`canvas/script/webfonts/` 与 `SuperLive/canvas/script/webfonts/` 下的 8 个字体文件
（`fa-brands-400`、`fa-regular-400`、`fa-solid-900`、`fa-v4compatibility`，各含 `.woff2` 与 `.ttf`）
属于 Font Awesome Free，许可证为 **SIL Open Font License 1.1**，版权人 Fonticons, Inc.。

## 三、地图数据

`canvas/script/geo/` 下 79 个 `*_full.json` 为中国行政区划 GeoJSON，
来源为阿里云 DataV 地理小工具（`geo.datav.aliyun.com/areas_v3/bound/`）。
该数据由 DataV 公开提供，此处仅作离线缓存以便画布断网可用。
如需商用或再分发，请自行核对该数据源的最新授权声明。

---

## 四、使用者义务提示

1. 上述第三方组件的版权声明与许可文本，以其**原始来源页面**为准；
   本文件为汇总索引，不替代各组件的完整许可证文本。
2. **Apache-2.0**（ECharts、oxipng）要求保留版权与许可声明、注明修改（若有）；
   各文件头部已内嵌许可注释，未作修改。
3. **LGPL-3.0**（lamejs）在其以独立文件形式分发、且未被修改的前提下，
   通常允许与本项目一同分发；如对其作修改或静态链接进其他程序，需另行遵守 LGPL 条款。
4. **MIT**（vis-network、html2canvas、gridstack、JSZip、Font Awesome 代码部分）
   要求保留版权声明与许可文本。
5. **CC BY 4.0**（Font Awesome 图标）与 **SIL OFL 1.1**（字体）
   要求保留署名与许可声明；字体不得单独出售。

本项目对这些第三方组件仅作**按原样转载**与本地缓存，未修改其源码。
