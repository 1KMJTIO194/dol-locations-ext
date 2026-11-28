# DoL 地点扩展 LocationsExt

《Degrees of Lewdity》**ModLoader 模组**：增加**旅店**、**公寓可购买房间**与**森林快速旅行**。
**不修改任何游戏文件**，全部通过 ModLoader 的段落替换（TweeReplacer）实现。

> 当前版本：**v1.8.1** · 适配 **DoL 0.5.12.13**（0.5.11.9 的补丁锚点同样兼容）
> 语言：中文 · 许可：MIT（代码）

## 新增内容

| 地点 | 位置 | 功能 |
|---|---|---|
| **旅店** | High Street（商业街）底部新增链接 | £40/晚单间（原版 `<<sleep>>` 睡眠流程）；当天可自由进出；隔天会遇到贝利式拦路；**淋浴间**：租客免费，否则 £5（原版 `<<wash>>`）；**衣柜**（原版衣柜界面，退出回房间） |
| **待售的房间** | Flats（Barb Street 公寓楼）底部新增链接 | £62000 一次付清买下；买下后链接变为「回到自己的房间」 |
| **自己的房间** | 公寓楼走廊尽头 | 睡觉、**衣柜**、离开 |
| **房间升级** | 自己房间 →「看看能添置什么」 | 舒适床垫 £300 ／ 加装淋浴间 £200 ／ 二手书架 £150（每天看书放松一次） |
| **森林快速旅行** | 森林入口 | 按距离计算步数；运动技能加速；提供单一「快速出林」选项 |

## 实现方式

- 睡眠/醒来：原版 `<<sleep>>` + `<<wakingEffects $sleepHoursTotal>>`
- 洗澡：原版 `<<wash>>`；衣柜：原版 `<<wardrobeSelection>>` / `<<wardrobewear>>` / `<<wardrobe>>`
- 旅店/公寓/森林全部为独立段落，不覆盖原版段落；不改游戏文件
- 状态变量：`$caeFlatsRoom`、`$caeInnStays`、`$caeFlatsBed` / `$caeFlatsBath` / `$caeFlatsShelf`、`$daily.caeFlatsRead`

## 安装

1. ModLoader → 添加 zip → 选 `LocationsExt_v1.8.1.zip`
2. 刷新页面
3. 前置：ModLoader + TweeReplacer

## 构建

```powershell
powershell -ExecutionPolicy Bypass -File .\build-locations.ps1
# 指定游戏目录：
powershell -ExecutionPolicy Bypass -File .\build-locations.ps1 -GameDirOverride '<游戏目录>' -OutDir '<输出目录>'
```

## 目录

```
LocationsExt/
  boot.json
  twee/LocationsExt.tw
  dist/js/probe.js
build-locations.ps1
```

## 声明

- 非官方模组，《Degrees of Lewdity》版权归 **Vrelnir** 所有，请支持正版
- 本 mod 只含自写代码与文本，不含任何游戏资源；免费发布、禁止商用