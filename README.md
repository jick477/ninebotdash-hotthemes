# NinebotDash 热主题包

NinebotDash 热加载主题包（HotTheme packages）合集仓库。App 内「主题市场 → 导入 → Git 导入」可直接粘贴本仓库地址安装。

## 主题列表

### L地图（id: `lmap`，v1.0.0）

程序性街道全屏动态主题（参考 @Fancy LDark 方案迭代）：

- 程序性矢量街道铺满整块屏幕，随航向旋转、随里程滚动，中央/右侧视野完整留给街道与高亮骑行路线
- 东八区 7:00–18:30 自动切昼夜：白天亮白冷色底，夜间纯黑底，街道双层描边+填充高反差保证清晰度
- 仪表盘：左上常驻大号时速、时钟，左中/左下无框排布路口转向指引、整瓦功率/纵向 G 值、原厂胎压与电量里程，底栏 ETA
- 无导航时显示「地图巡航待命」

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
https://raw.githubusercontent.com/jick477/ninebotdash-hotthemes/main/lmap-v1.0.0.ndtheme
```

## 文件说明

- `theme.json` — 主题清单（schemaVersion 1）
- `LMapTheme.swift` — 入口源码（entry: `drawLMapTheme`）
- `lmap-v1.0.0.ndtheme` — 打包产物（theme.json + LMapTheme.swift）
