# NinebotDash 热主题包

NinebotDash 热加载主题包（HotTheme packages）合集仓库。App 内「主题市场 → 导入 → Git 导入」可直接粘贴本仓库地址或下方直链安装。

## 主题列表

### L地图（id: `lmap`，v1.0.2）

全屏地图动态主题（参考 @Fancy LDark 方案迭代）：

- 导航中 / 有 GPS 定位：显示真实高德地图（含街道名、地标），随航向旋转
- 无 GPS / 无导航：回退程序性矢量街道（假网格填充视野，不空白）
- **日出日落天文算法自动切昼夜**（随经纬度/季节变化，与地图瓦片昼夜一致）：白天亮白冷色底，夜间纯黑底，HUD 文字高反差+光晕
- 仪表盘：左上常驻大号时速、时钟，左中/左下无框排布路口转向指引、整瓦功率/纵向 G 值、原厂胎压与电量里程，底栏 ETA
- 无导航时显示「地图巡航待命」

> v1.0.2 起昼夜判定改用 App core 天文算法（`ctx.fx.dayMode`），**需配合含该绑定的底包 APK**。
> 真实地图瓦片（含街道名）由 App core 加载（需 GPS 定位/导航中 + 高德 key）。
> 其白天米黄 / 夜间暗黑的底色由 core 控制，Flux 主题无法改色；要「白天亮白」的真实地图仍需 APK core 更新。

### 竞速-L（id: `bladel2`，v1.0.0）

橙黑锋锐折线运动主题（内置 `bladel` 的热加载版）：

- 超大斜体主车速 + 折线形功率/纵向 G 推进带 + 动能回收槽
- 右侧无框直显实时功率、峰值功率与骑行统计
- 支持导航视口动态让位
- 恒暗黑橙黑配色（无昼夜切换）

## 导入方式

### L地图

**方式一 · 仓库直链**（拉根目录 theme.json）

```
https://github.com/jick477/ninebotdash-hotthemes
```

**方式二 · ndtheme 直链**

```
https://raw.githubusercontent.com/jick477/ninebotdash-hotthemes/main/lmap-v1.0.2.ndtheme
```

### 竞速-L

**ndtheme 直链**

```
https://raw.githubusercontent.com/jick477/ninebotdash-hotthemes/main/bladel2/bladel2-v1.0.0.ndtheme
```

## 文件说明

- `theme.json` / `LMapTheme.swift` / `lmap-v1.0.2.ndtheme` — L地图（根目录）
- `bladel2/` — 竞速-L（子目录：theme.json + BladeSportLTheme.swift + bladel2-v1.0.0.ndtheme）
