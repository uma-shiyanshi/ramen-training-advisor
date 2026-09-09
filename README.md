<div align="center">

# 🏋️ ramen-training-advisor

**训练决策器（手写逻辑移植）**

![仓库](https://img.shields.io/badge/仓库-xf8410-8B5CF6?style=flat-square) ![分支](https://img.shields.io/badge/分支-1-10B981?style=flat-square) ![版本](https://img.shields.io/badge/版本-0-F59E0B?style=flat-square) ![CI](https://img.shields.io/badge/CI-1-3B82F6?style=flat-square)

</div>

---
> 📌 **一句话定位**：训练决策器（手写逻辑移植）

## 🧭 项目定位

拉面杯训练环节决策器：移植 hzyhhzy/UmaAi 的 HandwrittenLogic 手写逻辑（statusWeights/jibanValue/vitalFactor/reserveStatusFactor），加动态权重（属性超 85% 上限衰减、削减权重转移给有空间属性）。

## ✨ 核心功能
- hzyhhzy 手写逻辑移植（Kotlin）- 动态权重衰减与转移- 配卡权重模板（3速1耐1智1友人等）

## 🌿 分支导览（共 1 个分支全览）

<details open>
<summary><b>点击收起/展开全部分支用途说明</b></summary>

| 分支 | 用途说明 |
|---|---|
| `main` | 主干 |
| `workbench/audit-fix` | 审计修复线 |

</details>

## 🏷️ 版本历史

无 release。

完整版本列表 ➡️ [Releases 页](../../releases)

## ⚙️ CI 流水线（共 1 条）

| 流水线 | 用途说明 |
|---|---|
| Android CI | 编译 + 单测 |


---

## 📜 历史介绍存档

> 以下为仓库原有介绍，**内容未删改**，仅移入存档区（新版介绍以本页上方为准）。

<details>
<summary><b>点击展开原 README</b></summary>

# ramen-training-advisor

拉面杯训练决策器 — 手机端

## 来源

- 训练逻辑：[hzyhhzy/UmaAi](https://github.com/hzyhhzy/UmaAi) `HandwrittenLogic.cpp` Kotlin 移植
- 数据来源：[hlpatch](https://github.com/xf8410/hlpatch) SO 插件 `/summary` 端点

## 配卡

3速1耐1智1友人

## 权重

| 属性 | 基础权重 | 上限 |
|------|---------|------|
| 速度 | 10 | 2200 |
| 耐力 | 5 | 1700 |
| 力量 | 3 | 1700 |
| 根性 | 2 | 1700 |
| 智力 | 6 | 1800 |

属性超过85%上限时权重自动衰减，转移给还有空间的属性。

## 拉面选择预设

- Y1（T2）：速/耐/智
- Y2（T26）：2号/3号/5号
- Y3（T50）：速/耐/智
- URA：中间

## 使用

1. 手机安装 hlpatch SO 插件（端口18765）
2. 进游戏主界面后安装hook
3. 启动本App，授悬浮窗权限
4. 开浮窗，训练界面自动显示建议


</details>
