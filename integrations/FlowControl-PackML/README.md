# FlowControl v0.1.4 与 Siemens LPMLV2022

以机器人上料和工位加工为例，PackML 管理整站模式与状态，FlowControl 分别执行上料流程 A 和加工流程 B。两个流程沿用单扫描脉冲交接。

## 导入

1. 解压组合包，在博途 V21 还原 `FlowControl-v0.1.4.zal21`。复制 `UDT_FlowControl` 和 FB2100（LAD）或 FB2101（SCL 控制、LAD 步序）。A、B 各用一个实例。
2. 保留 `LPMLV2022` 原目录，复制整个目录后再升级。库入口为 `LPMLV2022.al15_1`，原始格式为 V15.1。用博途将副本升级到目标版本，并保留同级 `System` 和其他子目录。
3. 每个扫描周期先更新整站状态，再按 A、B 顺序调用流程。下表使用布尔接口 `LPMLV2022_UnitModeStateManagerBool`（FB30111）。若工程使用 FB30110，请按库中常量解析 `UnitModeCurrent` 和 `StateCurrent`。同一台设备只需一套状态管理器。

## 接线示例

| FlowControl 参数 | 示例信号 |
|---|---|
| A、B 的 `启动允许` | `ProductionModeActive AND ExecuteStateActive`，再分别与各自的工艺许可相与 |
| A 的 `启动` | 首件启动脉冲。连续循环时可接 B 上一扫的 `完成` 脉冲 |
| B 的 `启动` | A 的 `完成` |
| A、B 的 `暂停` | `HoldingStateActive OR HeldStateActive OR UnholdingStateActive`。若工艺允许挂起续跑，再并入 Suspending、Suspended、Unsuspending 三个状态 |
| A、B 的 `停止` | `StoppingStateActive` |
| A、B 的 `中止` | `AbortingStateActive` |
| A、B 的 `联锁正常` | 各自工艺联锁的实时结果 |
| A、B 的 `中断步` | 分别显示在 HMI 的上料和加工诊断页 |

`启动允许` 仅影响新启动。撤销暂停后流程从原步继续，暂停期间也应每扫调用 FB。若 A 完成时 B 尚未获准启动，B 会错过这一拍。应在 A 交接前确认 B 能接收，或在条件恢复后重新发出启动上升沿。

A 的 `完成` 只说明上料结束。FB30111 的 `SC` 上升沿表示整站当前状态的动作已经完成。例如在 Stopping 中，整站逻辑需检查两条流程及设备的停机反馈，再发出一次 `SC`。机器人停机和安全联锁由设备控制与安全系统处理。

## 验证和来源

- FlowControl 从 V21 归档还原后，在 S7-1200、S7-1200 G2 和 S7-1500 上分别离线编译 PLC 软件，均为 0 错误、0 警告。自研库使用随包 LICENSE，使用前请按条款书面通知作者。
- Siemens LPMLV2022 V1.0.0 保持原始目录的 9 个文件不变。该第三方示例适用[西门子手册第 2 页的使用条款](https://cache.industry.siemens.com/dl/files/198/109821198/att_1143917/v1/LPMLV2022_SIMATIC_V1_0_en.pdf#page=2)，仅随自研产品组合提供。参见[西门子条目 109821198](https://support.industry.siemens.com/cs/ww/en/view/109821198)及[布尔接口说明](https://cache.industry.siemens.com/dl/files/198/109821198/att_1143917/v1/LPMLV2022_SIMATIC_V1_0_en.pdf#page=19)。
- 本示例描述接线关系。组合包未做联合编译、PLCSIM 仿真或实机联调。
