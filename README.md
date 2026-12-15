# NinebotDash 热主题包

NinebotDash 热加载主题包（HotTheme packages）合集仓库。App 内「主题市场 → 导入 → Git 导入」可直接粘贴本仓库地址安装。

## 主题列表

### L地图（id: `lmap`，v1.0.1）

全屏地图动态主题（参考 @Fancy LDark 方案迭代）：

- 导航中 / 有 GPS 定位：显示真实高德地图（含街道名、地标），随航向旋转
- 无 GPS / 无导航：回退程序性矢量街道（假网格填充视野，不空白）
- 东八区 7:00–18:30 自动切昼夜：白天亮白冷色底，夜间纯黑底，HUD 文字高反差+光晕
- 仪表盘：左上常驻大号时速、时钟，左中/左下无框排布路口转向指引、整瓦功率/纵向 G 值、原厂胎压与电量里程，底栏 ETA
- 无导航时显示「地图巡航待命」

> 说明：真实地图瓦片（含街道名）由 App core 加载（需 GPS 定位/导航中 + 高德 key）。
> 其白天米黄 / 夜间暗黑的底色由 core 控制，Flux 主题无法改色；要「白天亮白」的真实地图仍需 APK core 更新。

## 导入方式

**方式一（推荐）· 仓库直链**

Git 导入框粘贴：

```
https://github.com/jick477/ninebotdash-hotthemes
```

App 会读取仓库根目录的 `theme.json` 与 `LMapTheme.swift`。

**方式二 · ndtheme 直链**

Git 导入框粘贴：

```
https://raw.githubusercontent.com/jick477/ninebotdash-hotthemes/main/lmap-v1.0.1.ndtheme
```

## 文件说明

- `theme.json` — 主题清单（schemaVersion 1）
- `LMapTheme.swift` — 入口源码（entry: `drawLMapTheme`）
- `lmap-v1.0.1.ndtheme` — 打包产物（theme.json + LMapTheme.swift）
