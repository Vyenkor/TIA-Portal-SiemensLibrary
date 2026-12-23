# TIA Portal Siemens Library

A Siemens TIA Portal V21 library collection for reusable PLC control blocks.

This repository keeps ready-to-import TIA library archives, expanded global libraries, XML block exports, and UDT source files for review and version tracking.

## 作者与许可

**作者**　vyen　·　[GitHub 仓库](https://github.com/Vyenkor/TIA-Portal-SiemensLibrary)　·　[Notification-Required Source License v1.0](LICENSE)

使用自研库前，请按 [LICENSE 第 3 条](LICENSE) 书面通知作者。可通过 [GitHub Issue](https://github.com/Vyenkor/TIA-Portal-SiemensLibrary/issues/new) 提交完整通知，发出后即可使用，无须等待批准。分发时保留版权声明和许可全文或链接，并说明重大修改。第三方库遵循各自条款。

Copyright (c) 2026 Vyenkor. All rights reserved.

### 在博途中查看

打开 FB 的块属性查看作者 `vyen`，展开块注释查看仓库地址和许可链接。UDT 的标题和注释也包含署名。下表列出已加署名的当前版本，历史版本保持原样。

| 全局库 | 署名范围 | 博途 V21 离线编译通过的 CPU |
|---|---|---|
| [FlowControl v0.1.4](archives/FlowControl/FlowControl-v0.1.4.zal21) | FB2100、FB2101、UDT_FlowControl | 1214C V4.6、1214C G2 V1.0、1511-1 PN V2.9 |
| [MotionControl v0.1.1](archives/MotionControl/MotionControl-v0.1.1.zal21) | FB2102，另附 [UDT_MotionControl 源文件](blocks/udt/UDT_MotionControl/UDT_MotionControl-v0.1.1.udt) | 1214C V4.6（FB2102） |
| [SingleSolCyl](archives/SingleSolCyl/SingleSolCyl.zal21) | FB2103、FB2104 | 1214C V4.6、1214C G2 V1.0、1511-1 PN V2.9 |

MotionControl 原版在本次测试的 S7-1500 上有 10 个编译错误，涉及轴状态字段和 LReal 到 Real 的转换。此次保留原有逻辑。独立的 UDT_MotionControl 仅更新源文件头，未纳入归档编译。

## FlowControl v0.1.4

[Download the V21 library](archives/FlowControl/FlowControl-v0.1.4.zal21) · [升级说明与引脚表](docs/FlowControl-v0.1.4.md) · [更新记录](CHANGELOG.md)

FlowControl chains sequential processes using a one-scan completion pulse. Version 0.1.4 adds the interrupted step as the only new output. All eight inputs are unchanged.

### 快速使用

1. 在博途 V21 中还原全局库，将 [UDT_FlowControl](blocks/udt/UDT_FlowControl/UDT_FlowControl-v0.1.4.udt) 和下表中任一 FB 复制到项目。每个流程分配独立实例。
2. 将流程 A 的 `完成` 接到流程 B 的 `启动`，每个周期先调用 A 再调用 B。B 只在收到上升沿且启动条件满足时启动。若当时 `启动允许` 为假，这一拍不会缓存。
3. 用 MOVE 直接更新 `当前步`。暂停时保留步号，撤销暂停后继续。正常完成后给新的启动上升沿即可重跑，无需复位或完成确认。

| 程序块 | 适用场景 | 导出文件 |
|---|---|---|
| FlowControl_LAD · FB2100 | 用梯形图维护控制逻辑和工艺步序 | [LAD XML](blocks/xml/FlowControl/FlowControl_LAD-v0.1.4.xml) |
| FlowControl_SCL · FB2101 | 用 SCL 维护控制逻辑，用梯形图维护工艺步序 | [SCL XML](blocks/xml/FlowControl/FlowControl_SCL-v0.1.4.xml) |

**中断诊断**　两个 FB 均新增 `中断步`（Int），对应 UDT 末尾的 `o_i中断步`。运行中停止、中止或联锁断开时记录原步号。复位清零，下次中断更新。例如在第 2 步停止后，当前步为 0，中断步为 2。新启动仍从第 1 步开始。

**中止行为变化**　v0.1.3 的中止和复位共用清除逻辑。v0.1.4 中止时当前步归零，故障、故障代码和中断步保留。若有故障，撤销中止并复位后才能再次启动。

**升级与验证**　v0.1.3 的原有输入、输出和 UDT 成员顺序保留。更新实例 DB 后请重新编译，并核对使用固定地址的变量和数组步长。从归档还原后，S7-1200、S7-1200 G2、S7-1500 的 PLC 软件均编译通过，错误和警告均为 0。未做 PLCSIM 或实机验证。

## FlowControl + Siemens PackML

[下载组合包](integrations/FlowControl-PackML/FlowControl-v0.1.4-PackML.zip) · [查看接线示例与使用条款](integrations/FlowControl-PackML/README.md)

以机器人上料和工位加工为例，LPMLV2022 管理整站模式与状态，FlowControl 用单扫描完成脉冲串联两个流程。组合包包含 FlowControl v0.1.4 的 V21 归档和 Siemens LPMLV2022 V1.0.0 的完整 V15.1 目录。请先升级西门子库的副本。三种 PLC 的编译结果仅覆盖 FlowControl，两个库尚未联合验证。

The bundle includes the original Siemens LPMLV2022 library for use with FlowControl. Siemens terms apply separately to the third-party example. See the [integration notes](integrations/FlowControl-PackML/README.md).

## Contents

```text
archives/
  FlowControl/
    FlowControl.zal21
    FlowControl-v0.1.1.zal21
    FlowControl-v0.1.2.zal21
    FlowControl-v0.1.3.zal21
    FlowControl-v0.1.4.zal21
  MotionControl/
    MotionControl.zal21
    MotionControl-v0.1.1.zal21
  SingleSolCyl/
    SingleSolCyl.zal21

blocks/
  xml/
    FlowControl/
    MotionControl/
    SingleSolCyl/
  udt/
    UDT_FlowControl/
    UDT_MotionControl/

integrations/
  FlowControl-PackML/
    FlowControl-v0.1.4-PackML.zip
    README.md

libraries/
  FlowControl/
    FlowControl/
    FlowControl-v0.1.1/
    FlowControl-v0.1.2/
    FlowControl-v0.1.3/
    FlowControl-v0.1.4/
  MotionControl/
    MotionControl/
    MotionControl-v0.1.1/
  SingleSolCyl/
    SingleSolCyl/
```

## Directory Guide

### `archives/`

Compressed TIA Portal global library archives, grouped by library name.

Use these when you want the simplest import path in TIA Portal.

### `libraries/`

Expanded TIA Portal global library folders, grouped by library name and version.

These folders intentionally include TIA internal folders such as `System`, `TMP`, `Vci`, `XRef`, `IM`, and `AdditionalFiles`. Do not delete or ignore these folders when you want the `.al21` library to remain openable in TIA Portal.

### `blocks/xml/`

TIA Openness XML exports of PLC blocks. These files are the best place to review behavior changes in GitHub.

### `blocks/udt/`

PLC data type source files used by the libraries.

## Usage

1. Download the required `.zal21` file from `archives/` or the GitHub Release page.
2. Open TIA Portal V21.
3. Open the global library or retrieve the archive.
4. Drag the required blocks or types into your PLC project.

## Notes

- The native libraries target TIA Portal V21. The bundled Siemens example retains its original V15.1 format.
- `FlowControl` now includes base, `v0.1.1`, `v0.1.2`, `v0.1.3`, and [`v0.1.4`](docs/FlowControl-v0.1.4.md) exports.
- `MotionControl` now includes base and `v0.1.1` exports.
- `SingleSolCyl` has archive, expanded library, and LAD/SCL XML block exports.
- Keep XML exports in Git for easier diff and review.
- Keep `.zal21` archives for convenient reuse.
- Keep expanded `.al21` library folders complete. Their internal folders are part of the TIA library structure.

## 中文说明

这个仓库用于保存西门子 TIA Portal V21 可复用 PLC 库，包括：

- `.zal21` 全局库归档，方便下载和导入。
- 展开后的 `.al21` 全局库目录，方便直接打开和版本跟踪。
- FB/FC 等块的 XML 导出文件，方便在 GitHub 查看差异。
- UDT 数据类型源文件。

注意：`libraries/` 下面的 `System`、`TMP`、`Vci`、`XRef`、`IM` 等目录不要删除，它们是 TIA 展开库结构的一部分。
