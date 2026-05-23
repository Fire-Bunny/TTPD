# Shattered Pixel Dungeon Code Wiki

## 1. 项目概述

Shattered Pixel Dungeon 是一个基于 Pixel Dungeon 的 Roguelike RPG 游戏项目，使用 Java 语言开发，采用 libGDX 游戏框架。该项目支持 Android、iOS 和桌面平台。

**项目特点：**
- 随机生成的关卡、物品、敌人和陷阱
- 多平台支持（Android、iOS、桌面）
- 丰富的英雄、职业和天赋系统
- 完整的剧情和任务系统

**许可证：** GPLv3

## 2. 项目架构

### 2.1 项目结构

```
├── SPD-classes/          # 基础框架和工具类
│   └── src/main/java/com/watabou/
│       ├── glwrap/       # OpenGL 封装
│       ├── noosa/        # 游戏引擎核心
│       └── utils/        # 通用工具类
├── core/                 # 核心游戏逻辑
│   └── src/main/java/com/shatteredpixel/shatteredpixeldungeon/
├── android/              # Android 平台实现
├── ios/                  # iOS 平台实现
├── desktop/              # 桌面平台实现
└── services/             # 服务模块（更新、新闻等）
```

### 2.2 核心模块说明

| 模块 | 职责 |
|------|------|
| `SPD-classes` | 提供基础图形渲染、游戏引擎框架和工具类 |
| `core` | 包含所有核心游戏逻辑、实体、物品、关卡等 |
| `android/ios/desktop` | 各平台特定的实现代码 |
| `services` | 更新服务、新闻服务等功能模块 |

## 3. 主要依赖

### 3.1 技术栈

| 技术/框架 | 版本 | 用途 |
|-----------|------|------|
| Java | 1.8 | 主要开发语言 |
| libGDX | 1.11.0 | 游戏开发框架 |
| libGDX Controllers | 2.2.2 | 控制器支持 |
| libGDX FreeType | 1.11.0 | 字体渲染 |
| JSON | 20170516 | 数据解析 |
| Gradle | 7.4.2 | 构建系统 |

### 3.2 平台要求

- **Android:** 最低 SDK 14，目标 SDK 31
- **Java:** Java 8 兼容性

## 4. 核心类说明

### 4.1 游戏入口和主类

**`ShatteredPixelDungeon`** ([`core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/ShatteredPixelDungeon.java`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\core\src\main\java\com\shatteredpixel\shatteredpixeldungeon\ShatteredPixelDungeon.java))

游戏的主入口类，继承自 `com.watabou.noosa.Game`，负责：
- 初始化游戏系统和设置
- 加载音效和音乐
- 管理场景切换
- 处理向后兼容性

**`Dungeon`** ([`core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/Dungeon.java`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\core\src\main\java\com\shatteredpixel\shatteredpixeldungeon\Dungeon.java))

核心游戏状态管理器，负责：
- 管理当前游戏关卡
- 管理英雄、物品、敌人状态
- 处理游戏进度保存/加载
- 管理有限掉落物品

### 4.2 游戏场景

主要场景类位于 `com.shatteredpixel.shatteredpixeldungeon.scenes` 包：

| 场景 | 用途 |
|------|------|
| `GameScene` | 主游戏场景，处理游戏玩法和渲染 |
| `TitleScene` | 标题画面 |
| `StartScene` | 游戏开始/角色选择 |
| `HeroSelectScene` | 英雄职业选择 |
| `RankingsScene` | 排行榜 |
| `BadgesScene` | 成就展示 |
| `InterlevelScene` | 关卡切换画面 |
| `WelcomeScene` | 欢迎画面 |
| `AlchemyScene` | 炼金场景 |

### 4.3 角色和实体系统

**`Actor`** - 所有游戏实体的基类

**`Char`** - 角色基类，继承自 `Actor`

**`Hero`** ([`core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/actors/hero/Hero.java`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\core\src\main\java\com\shatteredpixel\shatteredpixeldungeon\actors\hero\Hero.java)) - 玩家角色

**英雄系统相关类：**
- `HeroClass` - 英雄职业（战士、法师、盗贼、女猎人）
- `HeroSubClass` - 英雄转职职业
- `Talent` - 天赋系统
- `Belongings` - 物品栏管理
- `HeroAction` - 英雄动作

**`Mob`** - 敌人基类，包含大量具体敌人实现

### 4.4 Buff 系统

Buff 系统位于 `com.shatteredpixel.shatteredpixeldungeon.actors.buffs` 包：
- `Buff` - 所有 buff 的基类
- 包含 50+ 种具体 buff 实现（如 `Bleeding`, `Poison`, `Bless`, `Charm` 等）
- `FlavourBuff` - 风味 buff（仅视觉效果）
- `ShieldBuff` - 护盾类 buff

### 4.5 Blob 系统

Blob 系统位于 `com.shatteredpixel.shatteredpixeldungeon.actors.blobs` 包：
- `Blob` - 区域效果基类
- 包含 `Fire`, `ToxicGas`, `WaterOfHealth`, `Freezing` 等多种效果

### 4.6 物品系统

**核心物品类：**

| 类 | 说明 |
|----|------|
| `Item` | 所有物品基类 |
| `EquipableItem` | 可装备物品基类 |
| `KindOfWeapon` | 武器基类 |
| `KindofMisc` | 其他装备 |

**主要物品类型：**
- 武器（包括近战武器、导弹武器）
- 盔甲
- 戒指
- 药水（包括普通药水和稀有药水）
- 卷轴（包括普通卷轴和稀有卷轴）
- 法杖
- 神器
- 植物和种子
- 食物

### 4.7 关卡系统

关卡系统位于 `com.shatteredpixel.shatteredpixeldungeon.levels` 包：

**关卡基类和类型：**
- `Level` - 所有关卡的基类
- `RegularLevel` - 常规关卡基类
- `SewerLevel`, `PrisonLevel`, `CavesLevel`, `CityLevel`, `HallsLevel` - 五个区域的普通关卡
- `SewerBossLevel`, `PrisonBossLevel`, `CavesBossLevel`, `CityBossLevel`, `HallsBossLevel` - 各个区域的 Boss 关卡

**关卡相关类：**
- `Terrain` - 地形类型定义
- `Room` - 房间系统（包括特殊房间、秘密房间等）
- `LevelTransition` - 关卡过渡

### 4.8 用户界面

UI 类主要位于以下包：
- `com.shatteredpixel.shatteredpixeldungeon.ui` - 游戏 UI 组件
- `com.shatteredpixel.shatteredpixeldungeon.windows` - 游戏窗口/对话框
- `com.watabou.noosa.ui` - 基础 UI 组件

## 5. 资源系统

### 5.1 资源目录结构

`core/src/main/assets` 目录包含：
```
assets/
├── effects/          # 特效图片
├── environment/      # 环境和地图瓦片
├── fonts/            # 字体文件
├── gdx/              # libGDX UI 资源
├── interfaces/       # 界面图片
├── messages/         # 多语言文本（properties 文件）
├── music/            # 背景音乐（ogg 格式）
└── sounds/           # 音效文件（mp3 格式）
```

### 5.2 多语言支持

项目通过 properties 文件提供多种语言支持，包括：
- 英文
- 中文
- 日文
- 韩文
- 俄文
- 以及多种欧洲语言

## 6. 项目运行方式

### 6.1 Android 平台

使用 Android Studio 打开项目，运行 `android` 模块。详细步骤见 [`docs/getting-started-android.md`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\docs\getting-started-android.md)。

### 6.2 桌面平台

详细步骤见 [`docs/getting-started-desktop.md`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\docs\getting-started-desktop.md)。

### 6.3 iOS 平台

详细步骤见 [`docs/getting-started-ios.md`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\docs\getting-started-ios.md)。

## 7. 构建系统

使用 Gradle 作为构建工具，主要配置文件：
- [`build.gradle`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\build.gradle) - 项目根构建文件
- [`SPD-classes/build.gradle`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\SPD-classes\build.gradle) - 基础模块配置
- [`core/build.gradle`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\core\build.gradle) - 核心模块配置
- [`android/build.gradle`](file:///f:\TTTPD\shattered-pixel-dungeon-master\shattered-pixel-dungeon-master\android\build.gradle) - Android 模块配置

## 8. 开发注意事项

1. **向后兼容性：** `ShatteredPixelDungeon` 类中包含大量版本兼容性代码
2. **许可证：** 项目使用 GPLv3 许可证，修改后需要开源
3. **不接受 PR：** 项目不接受 Pull Request，但代码可用于学习和二次开发
4. **Google Play 发布：** 如要发布到 Google Play，需要先联系原作者

## 9. 关键文件清单

| 文件 | 重要性 |
|------|--------|
| `ShatteredPixelDungeon.java` | 游戏主入口 |
| `Dungeon.java` | 游戏核心状态管理 |
| `Hero.java` | 玩家角色 |
| `Level.java` | 关卡系统基类 |
| `Actor.java` / `Char.java` | 实体系统基类 |
| `Assets.java` | 资源定义 |
| `SPDSettings.java` | 游戏设置 |

---

*最后更新：2025-05-23*
