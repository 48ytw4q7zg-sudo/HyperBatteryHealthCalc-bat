# HyperBattery 真实诊断样本集：登记与验收规范

## 当前状态

当前 Git 仓库中没有可独立复核的真实 Android 诊断 ZIP 样本。自动化测试使用的嵌套 ZIP、Health 节点、batterystats 与 charge_logger 内容都是合成 fixture，不代表任何具体手机的实测容量。

现有人工清单提到的 Xiaomi 15 Pro / haotian / BP2A.250605.031.A3 数值来自外部建议，原始 ZIP 不在本仓库，故只作为待复核线索，不是已确认的样本记录。

## 样本登记规则

收到真实样本后，先登记来源元数据，再做人工验收：

- 必需：厂商、营销型号、设备代号（如可安全提供）、Android/HyperOS 版本、build family、采集月份、诊断包类型、存在的容量来源（Health / batterystats / charge_logger）、解析器版本、审核状态。
- 期望结果逐字段注明来源：设计容量、最小/最大/上次学习容量、满充容量、Charge counter、电量百分比、BMS SoH、循环次数。
- 不得从网上猜测标称容量，也不得用营销型号推导设备实际电池容量。
- 同一型号若存在不同地区版本、电池供应商或固件，应分开登记，不应合并成一个机型真值。

## 隐私与存储

原始 bugreport/诊断 ZIP 可能含有账号、设备标识、网络、应用和蓝牙数据。不要把原始未脱敏 ZIP 提交到公开仓库。验收人员应在本地仓库外读取原始包；如需贡献可复现样本，应先删除或替换 IMEI/序列号、Android ID、账号/邮箱/电话号码、Wi-Fi SSID/BSSID、IP/MAC、位置、通知内容、应用包名、蓝牙设备名与 MAC 等信息，并检查文本、嵌套归档及报告输出。对外分享前由维护者复核脱敏结果。

## 容量来源与计算验收矩阵

| 情况 | 预期设计容量来源 | 决策 |
|---|---|---|
| 有有效 hardware Health 设计容量 | hardware Health | 最高优先级；按归档排序取最后一个有效 Health 快照 |
| 无 Health，有合理且与估算差异不超过 30% 的 BMS 设计容量 | charge_logger BMS | 作为 batterystats 估算的更高优先级补充 |
| 无 Health，BMS 超出 1000–20000 mAh 或与 batterystats 估算相差超过 30% | batterystats 估算 | 保留估算值并输出 BMS 拒绝原因 |
| 无 Health、无有效 BMS、但有估算 | batterystats 估算 | 标记中等置信度 |
| 当前容量同时有最小学习值与 Charge counter | batterystats 最小学习容量 | Charge counter 只作为交叉参考 |
| 缺少学习值且当前电量至少 95%，有有效 Charge counter | 满电状态 Charge counter | 估算值，不能等同于满充学习容量 |

## 验收流程

1. 样本登记为 pending，记录设备信息与采集月份，不要先填入期望容量。
2. 在仓库外保留原包；生成 SHA-256 与文件大小，仅供本地验收追踪。
3. 用 CLI 生成 TXT/JSON，再用 GUI 对同一文件复核；确认报告指纹一致。
4. 核对设计容量来源、当前容量来源、健康度、循环次数、BMS SoH 冲突告警、跨快照时间顺序。
5. 执行脱敏导出并用敏感字段清单检查；审核通过后仅发布脱敏样本或字段级期望结果。

## 样本清单

机器可读登记表见 [real-sample-corpus-manifest.json](real-sample-corpus-manifest.json)。目前 samples 为空；只有完成来源核验和隐私复核的实机样本才能加入。
