---
title: 框架详解 (六)：新项目标准开发流程与断点/流线续接实战
published: 2026-12-16
description: 结合 M22 机台实战经验，系统梳理基于 BoTech 框架从零开发新项目的 7 步标准流程、四层架构与三套步序号边界、不改 AutoConv/CurStnStatus 的断点与流线续接闭环、多载具在途 FIFO 队列设计以及生产数据落盘避坑指南。
image: /images/framework-detailed-guide.jpg
category: 工业控制
tags:
  - 工业控制
  - 架构设计
  - 断点续接
draft: false
series: "BoTech 工业自动化框架开发实战"
series_order: 6
---

> [!IMPORTANT]
> **免责声明**：本文章内容仅用于个人学习、技术交流与笔记归档使用。

<details open class="in-post-toc-card border border-neutral-200/80 dark:border-neutral-700/80 rounded-xl p-4 my-4 bg-neutral-50/50 dark:bg-neutral-800/30">
<summary class="font-bold text-base cursor-pointer select-none text-neutral-800 dark:text-neutral-200 flex items-center justify-between outline-none">
📑 本篇目录（点击收起 / 展开）
</summary>

<div class="max-h-72 overflow-y-auto mt-3 pt-2 border-t border-neutral-200/60 dark:border-neutral-700/60 hide-scrollbar">

## 目录

- [13. 四层架构与核心边界（开发前必读）](#13-四层架构与核心边界开发前必读)
  - [13.1 四层职责划分](#131-四层职责划分)
  - [13.2 三套独立步序号与 `SetStep` 语义](#132-三套独立步序号与-setstep-语义)
  - [13.3 两套流线数组与两套握手信号](#133-两套流线数组与两套握手信号)
  - [13.4 SN 传递规律与 `PrevFLNum == -1` 兜底承接](#134-sn-传递规律与-prevflnum---1-兜底承接)
- [14. 新项目标准开发流程（7 步 SOP）](#14-新项目标准开发流程7-步-sop)
  - [14.1 从零开发 7 步执行路线](#141-从零开发-7-步执行路线)
  - [14.2 不改 `AutoConv.cs` 的 5 大扩展入口](#142-不改-autoconvcs-的-5-大扩展入口)
  - [14.3 新增一个工站的 10 步检查清单](#143-新增一个工站的-10-步检查清单)
- [15. 断点续接与流线续接工程实战](#15-断点续接与流线续接工程实战)
  - [15.1 断点续接的 3 层中断分类](#151-断点续接的-3-层中断分类)
  - [15.2 流线续接的核心目的](#152-流线续接的核心目的)
  - [15.3 不改 `CurStnStatus` 的流线续接 5 步闭环](#153-不改-curstnstatus-的流线续接-5-步闭环)
  - [15.4 现场实例走查：工位内断电 vs 半路断电](#154-现场实例走查工位内断电-vs-半路断电)
  - [15.5 工位间多载具在途的 FIFO 队列扩展](#155-工位间多载具在途的-fifo-队列扩展)
- [16. 生产数据落盘与界面控件避坑指南](#16-生产数据落盘与界面控件避坑指南)
  - [16.1 写入时机与 `Unit_CT` / `Cycle_Time` 计算](#161-写入时机与-unit_ct--cycle_time-计算)
  - [16.2 `DataLoadRefresh` 与 CSV 契约避坑](#162-dataloadrefresh-与-csv-契约避坑)
  - [16.3 流线控件错位与实战踩坑对照表](#163-流线控件错位与实战踩坑对照表)

</div>
</details>

---

在完成前五篇对硬件配置、运动控制、Conveyor 状态机、Task SOP 与 API 的拆解后，本篇结合 **M22 自动化检测与搬运机台**的真实改造与排障经验，补充最贴近工程落地的三块核心内容：**新项目从零开发的标准流程**、**不改底层 `AutoConv` 的断点/流线续接闭环**，以及**生产数据落盘与界面控件的高频避坑点**。

---

## 13. 四层架构与核心边界（开发前必读）

在动手写任何新项目代码前，必须先建立清晰的层次边界意识。许多现场 Bug（如数据错位、控件重影、状态机卡死）本质上都是**跨层越界修改**导致的。

### 13.1 四层职责划分

```text
┌─────────────────────────────────────────────────────────────┐
│ 界面层  Frm_Engineering / Frm_Production / 流线与表格控件     │
│         —— 只读数据（mConvData / CSV），绝不反向控制流程       │
├─────────────────────────────────────────────────────────────┤
│ 工站层  5_Tasks/Task0X_xxx.cs                                │
│         AutoRun() → 分支(TaskSelect) → 步序(StaInfo.StepIdx)  │
│         —— 干活、判结果、写产品数据、维护工艺阶段               │
├─────────────────────────────────────────────────────────────┤
│ 项目流线层 5_Tasks/A0.Conveyors.cs  (ConvEvent)               │
│         钩子：Data_Change / HandleCurrentStation / Start_Send │
│         —— 桥接框架流线与工站，握手靠 CustStatus               │
├─────────────────────────────────────────────────────────────┤
│ 框架流线层 AncillaryProject/Conveyor/AutoConv.cs (nConveyor)  │
│         状态机：StaStep 10→20→30→40→70→80→100→160             │
│         —— 只管“料在哪、何时停、何时放”，一般不去修改         │
└─────────────────────────────────────────────────────────────┘
```

* **AutoConv 管“物理搬运”**：只根据 `Conveyor.xml` 配置与传感器信号推进 `CurStnStatus`。
* **ConvEvent 管“胶水翻译”**：把位置事件翻译成工站能懂的 `"等待装配"` / `"装配完成"`，并处理多工位共电机互锁与断链 SN 传递。
* **Task0X 管“工艺业务”**：扫码、检测、搬运、判 OK/NG、保存断点档案与落盘生产数据。
* **界面层管“只读展示”**：读 CSV 与 `mConvData` 刷新表格和控件，不参与状态机驱动。

---

### 13.2 三套独立步序号与 `SetStep` 语义

BoTech 框架中同时存在三套编号，各自独立，混用必出 Bug：

1. **工站步序 `StaInfo.StepIdx`**（由工站内 `Step` 枚举定义，**从 10 开始**）：
   * `SetStep(ref StaInfo, 0, true)` 会把 `0` 归一成基类常量 `流程开始步序 = 10`，因此枚举中不要定义 `= 0` 的有效业务步。
   * 同簇动作紧邻编号（如 `30/31/32`），跨动作簇留空号（如 `40`），方便后期插步；历史步号只增不减，避免重排引发遗漏。
   * 框架保留号：`异常步序号 = 30000`、`流程结束步序 = 20000`、`9000` 报警退出。
   * **关键语义**：`SetStep` 设的是**“下一步”**而非“当前步”。因为 `AutoRun()` 是 `switch (StaInfo.StepIdx)` 进入的，改 `StepIdx` 只影响**下一次**调度循环，每个 `case` 末尾必须 `break`。
2. **流线步序 `ConveyorData.StepIdx`（`AutoConv.StaStep` 10~160）**：
   * 完全由框架 `AutoConv.cs` 内部推进，业务代码不要直接修改它。
3. **工站分支 `TaskSelect`（二级状态机）**：
   * 当工站逻辑较复杂时，外层用 `switch (TaskSelect)` 拆成几个大阶段（如 `等待载具到位`、`取载具`、`下CCD检测`、`换料`、`流程结束`），内层用 `switch (StaInfo.StepIdx)`。
   * **必防陷阱**：若 `TaskSelect` 初始值为 `-1`，外层 `switch` 会全部跳过导致“启动后工站不动、日志不刷”。必须在 `Step.运行前检查` 入口显式重置 `TaskSelect` 为初始分支。

---

### 13.3 两套流线数组与两套握手信号

| 对比维度 | `mFunction.ConveyorData[]`（框架侧） | `AutoConv.mConvData[]`（项目侧） |
| :--- | :--- | :--- |
| **类型与长度** | `CoreFunction.Conveyor[25]` | `AutoConv.ConvData[25]`（配对 `mConvDatatemp[25]`） |
| **写入方** | `AutoConv` 状态机 | `ConvEvent` + `Task0X` |
| **存储内容** | 位置、IO、速度、SN、`ProdStatus` | SN、`Carrier_SN`、各 CCD 结果、`FinalResult`、时间戳 |
| **读取方** | 流线界面控件（位置/颜色） | 生产表格、MES 上传、断点档案 |

> [!TIP]
> **`mConvDatatemp[]` 是段间中转站**：载具从 A 站流向 B 站时，A 的数据先在 `FlowOutStart` 克隆到 `mConvDatatemp[A]`，等 B 站到位触发 `Data_Change` 再拷入 `mConvData[B]`。这样 A 站在载具离开后即可安全接收下一件，不会串台。

两套握手信号的职责边界如下：

* **`CurStnStatus`（框架 ↔ 钩子，英文）**：`AutoConv` 写入状态（如 `"PRODUCT_ARRIVED"`、`"CURRENT_STATION_PROCESSING"`），`ConvEvent` 处理完后回写 `"SWAP_COMPLETED"`、`"PROCESSING_COMPLETED"`。**业务 Task 绝不直接修改 `CurStnStatus`**。
* **`CustStatus`（钩子 ↔ 工站，中文）**：仅三个值——`""`（空闲）、`"等待装配"`（钩子通知工站干活）、`"装配完成"`（工站通知钩子放行）。

---

### 13.4 SN 传递规律与 `PrevFLNum == -1` 兜底承接

在 `AutoConv.cs` 的到位判断中，**只有 `PrevFLNum != -1` 时框架才会自动搬运 `ProdStatus` 和 `SN`（同时清空上游 `SN`）**。由此得出两条重要推论：

1. **项目侧 `mConvData[]` 不会自动继承框架侧的 `SN`**，必须由项目代码主动承接。
2. **`PrevFLNum == -1` 的流线段（如首段或跨回流线断链段）拿不到上游 `SN`**，必须在 `HandleCurrentStation` 的 `SubStepIdx == 10` 到位瞬间手动传递，并在传完后**立即清空上游 `SN`**，避免两个流线控件同时显示同一个条码。

此外，在空跑模式（`VirtualRun`）下，当某段 `NextFLNum == -1` 时，框架会在 `TimeOut(500ms)` 后无条件清空该段的 `SN` 和 `ProdPres`。因此**承接载具 SN 必须在到位的 `SubStepIdx == 10` 瞬间完成**：

```csharp
private static void 承接载具SN(int StaNum)
{
    string fwSn = mFunction.ConveyorData[StaNum].SN;
    if (string.IsNullOrEmpty(fwSn) && StaNum == (int)LineId.缓存流线)
        fwSn = mConvData[(int)LineId.检测流线].SN; // 框架侧已被清空时，用上游兜底

    // 即使为空也必须覆盖清空，绝不能保留上一件的旧 SN！
    mConvData[StaNum].SN = fwSn ?? "";
    mConvData[StaNum].Carrier_SN = fwSn ?? "";
}
```

---

## 14. 新项目标准开发流程（7 步 SOP）

### 14.1 从零开发 7 步执行路线

基于 BoTech 框架启动一个新机台项目时，建议严格按 **“先定骨架与数据 → 再通流线空跑 → 再写工站业务 → 再补断点续接 → 最后联调破坏性测试”** 的顺序推进：

1. **第 1 步：工程建档与点位/拓扑定义（搭骨架）**
   * 规范路径：参数放 `BZ-Parameter`，生产 CSV/日志放 `BZ-Data`，恢复档案放 `BZ_ParPath\Recovery\`。
   * 在 `ParName` / `EnumName` 中统一定义轴号、`InNo`、`OutNo`、`Task_ID`、`LineId`、报警枚举。
   * 配置 `Conveyor.xml`（注意 XML 为 25 个 `<Conveyor>` 节点，**数组下标 1-based**，第 0 个为占位；修改后必须同步到 `BZ_ExePath` 运行目录及备份目录）。
2. **第 2 步：精简数据模型与打通外部通信（定接口）**
   * 在 `ConvData.cs` 与 `PickingData.cs` 中只保留本机真实用到的字段（对应表格列与 CSV 表头），并完善 `Clear()` 方法；**修改 `AutoConv` 工程下的类后必须重新编译生成 `AutoConv.dll`**。
   * 在 `2_Load` / `4_Assist` 中配置前后机 PLC、扫码枪、CCD 视觉、MES 接口，先用单点收发验证通畅。
3. **第 3 步：打通流线层（先让空载具跑通整线）**
   * 不修改 `AutoConv.cs`，所有逻辑写在 `A0.Conveyors.cs`。
   * 在 `nConvEvent.ConvLoad` 中绑定首段/末段跨机交互委托（注意核对 `对接前机内流线编号` 与 `对接后机内流线编号` 是否指向真正的入口和出口，避免绑到中间段导致握手失效）。
   * 此时先让工站空挂起（收到 `"等待装配"` 延时后直接回 `"装配完成"`），验证空载具从进料到出料的物理流转、传感器防抖与 SN 传递。
4. **第 4 步：逐站编写 `Task0X` 业务状态机**
   * 细化动作步序（每个独立动作占一个步号），所有气缸/运动先安全避让再平移，结果写入 `mConvData[本站]`。
5. **第 5 步：补齐断点续接与流线续接闭环**
   * 在关键节点落盘业务档案与流线快照，在 `Ready()` 中实现“物理归位 → 传感器双核对 → 保护续接”逻辑（详见第 15 节）。
6. **第 6 步：界面只读展示与人工干预入口**
   * `Frm_Engineering` / `Frm_Production` 只读 `mConvData` 与生产 CSV；预留“人工清线 / 单段清数据”按钮，应对异常核对不通过时的尾料处理。
7. **第 7 步：4 阶段标准联调与验收**
   * **脱机空跑**：跑通整线传递、工站闭环、CT/UPH/稼动统计、表格置顶刷新、流线控件 SN 不重复不错位。
   * **单站实机单循环**：标定 CCD、示教点位、验证真空/气缸超时报警。
   * **全线联动 + 堵料测试**：验证节拍、下游满料等待、前后机联机握手。
   * **破坏性测试（上线前必测）**：运行中按暂停、拉安全门、强关软件重启，验证断点/流线续接不撞机、不丢料、不错位。

---

### 14.2 不改 `AutoConv.cs` 的 5 大扩展入口

`A0.Conveyors.cs` 中的 `ConvEvent` 提供了全部业务扩展钩子，日常开发无需触碰 `AutoConv.cs`：

| 扩展方法 | 触发时机（`CurStnStatus`） | 典型扩展用途 |
| :--- | :--- | :--- |
| **`ConvRun(short ConvID)`** | 每次状态机回调 | 仅作事件分发器，**保持原样不要修改** |
| **`Data_Change(int StaNum)`** | `"PRODUCT_ARRIVED"` | 克隆 `mConvDatatemp[PrevFLNum]` 到 `mConvData[StaNum]`，清空上游或从多载具队列出队 |
| **`HandleCurrentStation(int StaNum)`** | `"CURRENT_STATION_PROCESSING"` | 暂停时 `return false` 挂起；到位瞬间承接 SN；置 `"等待装配"`；等 `"装配完成"` 后手动跨段传 SN 并 `return true` |
| **`Start_Send` / `Stop_Send` / `Reduce_Speed`** | `"START_TRANSFER"` 等 | 多工位共用马达合并控制；**安全互锁拦截**（如顶升气缸未降下或 Z 轴在低位时禁止启动电机） |
| **`ReLoadCarrier_载具重载`** | `"CARRIER_RELOAD"` | 复测/重载场景处理完成后回写 `"RELOAD_COMPLETED"` |

---

### 14.3 新增一个工站的 10 步检查清单

1. **定流线**：在 `LineId` 加枚举，在 `Conveyor.xml` 配节点与 `PrevFLNum`/`NextFLNum`。
2. **定步序**：写 `Step` 枚举，从 10 起，按动作簇留空号。
3. **定分支**：写 `分支选择` 枚举与 `AutoRun` 外层 `switch`。
4. **入口重置**：在 `Step.运行前检查` 将 `TaskSelect` 重置为初始分支。
5. **等料握手**：判 `CustStatus == "等待装配"` + 到位信号（空跑用 `OffLine_VirtualRunMode` 豁免）。
6. **数据交接**：使用 `Clone` + `Clear` 交接 `mConvData`，严禁直接引用赋值。
7. **写业务结果**：结果写入 `mConvData[本站]`，不篡改框架侧属性。
8. **收尾放行**：置 `CustStatus = "装配完成"`，`分支切换` 回 `Step.运行前检查`。
9. **落生产数据**：在 `Step.流程结束` 从虚拟流线取出数据，**先落盘再 `Clear()`**。
10. **断点续接**：`Homing` 清标志 → `Ready` 单次判定 → `取分支` 映射 → `断点续接挂起中` 保护。

---

## 15. 断点续接与流线续接工程实战

### 15.1 断点续接的 3 层中断分类

断点续接的工程本质是：**持久化关键里程碑 + 现场传感器交叉核对 + 映射到唯一安全的恢复步序**。根据中断严重程度，分为三层处理：

| 中断层级 | 典型场景 | 现场特征 | 恢复策略 |
| :--- | :--- | :--- | :--- |
| **1. 软暂停（Pause）** | 人工按暂停键 | 内存完好，轴使能正常，停在安全边界 | 复检安全门/气压与关键 IO；**挂起/重置超时计时器并剔除暂停时间对 CT 的污染**；原步继续 |
| **2. 报警 / 急停 / 开门** | 光栅触发、气缸超时 | 轴可能掉使能，人工可能拿走或移动物料 | **Z 轴/执行机构先回安全高度避让**；重新下发绝对定位或退回小工序起点；消化在途流线 |
| **3. 断电 / 软件重启** | 工控机重启、强杀进程 | 内存全部归零，完全依赖磁盘存档 | 读取工站与流线档案，执行**“现场传感器 + 工艺阶段”双核对**；安全断点自动续接，危险中间态直接 `ALARM` |

> [!WARNING]
> **步序颗粒度决定续接上限**：不要把“XY 到位 + Z 下降 + 吸真空 + Z 上升”写成一个大步，否则停在半途恢复时会重新下砸。每个物理动作（移动、等待 IO、开闭气缸、延时）都应拆为独立步号。

---

### 15.2 流线续接的核心目的

在不修改 `CurStnStatus`（仍由 `AutoConv` 底层控制）的前提下，流线续接解决三个核心生产痛点，即 **“不断链、不清线、不错位”**：

1. **保数据**：重启后恢复 `mConvData` / `mConvDatatemp`，避免在线载具变成“无码黑户”或丢失前站 CCD 检测结果。
2. **免清线**：多段封闭流线内部停着多个载具时，无需人工开门逐个掏料重放，直接原地接着往下流。
3. **防错位**：通过传感器交叉核对，防止停机期间人工拿走载具导致软件把上一件的 SN 和结果错贴到下一件头上。

---

### 15.3 不改 `CurStnStatus` 的流线续接 5 步闭环

因为不直接写 `CurStnStatus`，流线续接的核心思路是：**只持久化“业务数据 + 工艺阶段”，恢复时先做物理归位与现场核对，然后让 `AutoConv` 底层按现场传感器自然重新触发状态机，业务层在首轮进站时保护好已恢复的数据**。

```mermaid
flowchart TD
    A["1. 平时关键跃迁点落盘<br/>(工站档案.json + 流线数据.json)"] --> B["2. 重启/复位: Homing 只回零并清恢复标志"]
    B --> C["3. 启动: Ready() 执行启动恢复判断 (仅判一次)"]
    C --> D{"现场传感器 vs 档案阶段<br/>双核对是否一致？"}
    D -- "命中两条红线<br/>(真空泄压悬空 / NG待换料无实物)" --> E["打红字日志 + State = ALARM<br/>中止自动续接，交人工核对"]
    D -- "安全断点核对吻合" --> F["恢复 mConvData + mConvDatatemp<br/>置位 断点续接挂起中 = true<br/>映射 TaskSelect 与 StepIdx"]
    F --> G["4. AutoConv 按传感器自然触发进站<br/>首轮保护数据不被清空，跳过已做工序"]
    G --> H["5. 完成后置 CustStatus = 装配完成<br/>撤销挂起保护，回归正常循环"]
```

#### 关键工程实现细节（以 M22 `Task02` 为例）：

1. **两个档案文件职责分离**：
   * `Recovery\Task02_石墨盘搬运站.json`：存工站私有状态（夹爪状态、补料件结果等）。
   * `Recovery\Task02_流线数据.json`：存 `流线档案`（同时包含 `当前` `mConvData[0..6]` 与 `交接备份` `mConvDatatemp[0..6]`，以及 `换料阶段` 枚举：`未换料`、`搬运中`、`NG已入仓`、`OK已放回`）。
   * **边界保护**：只遍历 `ConvLoad` 实际构造过的槽位（如 `0..6`），`7..24` 号槽恒为 `null`，不可遍历。
2. **仅在 `Ready()` 判定一次，不在 `Homing()` 判定**：
   * `Homing()` 只做物理回零，并显式重置 `已执行启动恢复判断 = false`、`断点续接挂起中 = false`。
   * `Ready()` 中通过 `if (已执行启动恢复判断) return true;` 保证暂停后点继续不会重复触发恢复覆盖当前进度；空跑模式（`OffLine_VirtualRunMode || DryRunMode`）直接跳过恢复判定。
3. **两条红线直接 `ALARM`，不盲目硬续**：
   * **红线一（真空泄压风险）**：无载具但传感器显示有盘或真空到位，或档案处于 `搬运中`（吸嘴半空断电真空泄压，物料可能已掉落）→ 直接 `State = State.ALARM`。
   * **红线二（物料去向不明）**：档案判定为 `NG已入仓` 待补料或待换料，但顶升位现场既无载具也无石墨盘 → 直接 `State = State.ALARM`。
4. **现场优先与分支恢复**：
   * 档案里的夹爪状态仅作参考，与现场不一致时记橙色警告日志并按现场传感器继续；
   * 算出 `恢复步骤` 后，必须同步调用 `TaskSelect = (int)取分支(恢复步骤);` 反查并恢复二级分支，同时置位 `断点续接挂起中 = 恢复步骤 != (int)Step.等待载具到位;`，防止 `Ready()` 或首轮进站把正在加工的 `mConvData[虚拟流线]` 清空。

---

### 15.4 现场实例走查：工位内断电 vs 半路断电

* **场景 A：断在工位内（如 `NG已入仓` 瞬间断电）**
  * 载具 `C001` 在工位 3，NG 盘已放入 NG 仓，正准备去 OK 仓抓新盘时断电。
  * 重启恢复后，软件读取档案看到 `工位 3 = C001，阶段 = NG已入仓`；核对现场传感器：`载具在位 = 亮`、`石墨盘在位 = 灭`，完全吻合。
  * 软件保留 `mConvData` 中的 `C001` 数据，直接将 `TaskSelect` 映射到 `换料`、`StepIdx` 映射到 `Step.取OK料`。启动后跳过前面的取载具、下 CCD 检测与放 NG 盘步骤，直接抓 OK 盘放回并正常放行。
* **场景 B：断在两工位半路上（`mConvDatatemp` 交接盲区）**
  * 载具 `C002` 刚离开工位 2 放行，还没触发工位 3 到位传感器时断电。此时 `mConvData[2]` 已清空，`mConvData[3]` 还是空的，`C002` 的数据躺在 `mConvDatatemp[2]`（`交接备份`）里。
  * 重启恢复时把 `交接备份` 还原回 `mConvDatatemp[2]`。流线启动后 `C002` 往前跑并触发工位 3 到位传感器，`AutoConv` 自动执行 `Data_Change`，从 `mConvDatatemp[2]` 把 `C002` 的数据无缝贴到 `mConvData[3]` 上。

---

### 15.5 工位间多载具在途的 FIFO 队列扩展

如果两工位之间流线较长，同时存在 **2～3 个在途载具**，框架原生的单槽位备份 `mConvDatatemp[PrevFLNum]` 会被第 2 个离开上游的载具直接覆盖。要支持多载具在途断点续接，需按以下 4 点改造：

1. **数据结构升级为 FIFO 队列**：
   将 `流线档案.交接备份` 从单对象 `Dictionary<int, 流线数据快照>` 改为有序列表 `Dictionary<int, List<流线数据快照>>`（头部索引 `0` 为最早出发的载具，尾部为最新出发的载具）。
2. **入队、出队与实时落盘**：
   * **离开上游（入队 + 落盘）**：上游放行时把 `mConvData[上游]` 追加到对应通道队列末尾，清空当前段，立即保存 `流线数据.json`。
   * **到达下游（出队 + 落盘）**：下游传感器稳定防抖到位且确认接收的唯一节点，从队列头部（索引 `0`）取出并移除数据赋给 `mConvData[下游]`，立即落盘（若下游入口前装有扫码枪，按扫出的 SN 精确匹配队列条目更保险）。
3. **恢复时的双重防呆**：
   * **人工数量核对**：若某通道 `在途队列.Count > 0`，恢复时弹窗提示现场操作员确认半路上的实物数量与顺序是否一致。
   * **防空跑超时保护**：恢复后只要 `在途队列.Count > 0`，下游工位必须保持“准备接收”并驱动中间段电机消化尾料；若连续运行超过单段最大传输时间（如 15s）仍未接到料，说明停机期间实物已被人工拿走，必须**立即报警停线**，防止幽灵数据错贴到下一批新料上。

---

## 16. 生产数据落盘与界面控件避坑指南

### 16.1 写入时机与 `Unit_CT` / `Cycle_Time` 计算

* **落盘时机放在 `Step.流程结束`，先存后清**：不要在前面的 `Step.数据保存` 就清空 `mConvData[虚拟流线]`，否则紧随其后的 `开启MES功能` 步骤会读到全空 SN 和默认 0（被判 FAIL）。必须等到 `Step.流程结束` 先调用 `保存产品数据()`，再执行 `Clear()`。
* **区分两个 CT 指标**：
  * `Unit_CT`：单个产品从进站（`Input_Time`）到出站完成的**在机时间**。
  * `Cycle_Time`：当前产品完成时刻与上一件完成时刻的**节拍间隔**。
  * **空跑兜底**：脱机空跑模式下 `Input_Time` 往往来自数分钟前的旧值或默认值，需对 `Unit_CT <= 0 || Unit_CT > 300` 或空跑状态使用 `cycleTime` 兜底，避免表格出现 `825s` 的异常 CT。
* **避开 `CsvServer` 命名冲突（`CS0104`）**：若工程中多个第三方/底层库同时存在同名 `CsvServer`（部分甚至被混淆），直接用 `File.AppendAllText` 配合固定 UTF-8 BOM 表头手写 CSV 最稳妥。

---

### 16.2 `DataLoadRefresh` 与 CSV 契约避坑

在 M22 现场排查中，`DataManager.dll` 内置的 `DataLoadRefresh` 控件曾出现“启动无数据”与“运行一会突然整表清空”两个隐蔽问题，根因与解法如下：

1. **时间戳冒号契约**：`DataManager` 内部 `CustomDateTimeConverter` 强制使用 `"yyyy-MM-dd HH:mm:ss:fff"`（毫秒前为**冒号**而非点号）解析 `Date`。写成 `.fff` 会直接抛出 `FormatException` 导致表格 0 行。
2. **固定标准表头，禁止继承 `old[0]`**：`DataLoadRefresh` 刷新前会先清空 `Columns` 和 `BindingList`，再严格比对 CSV 第一行与配置表头是否完全一致；一旦本地历史 CSV 首行混入脏表头或列数不匹配，会直接跳过读盘导致**整表瞬间清空**。写盘时必须恒定写入标准表头并过滤旧表头。
3. **防并发重入与自写读取**：异步刷新与高速节拍并发容易挂起，且目录混有旧格式文件时控件自读会失败弹窗。建议将 `dataLoadRefresh1.DataSource.FileDirectory` 置空关闭其自读，改为在 `Frm_Engineering` 中加 `_isRefreshing` / `_hasPendingRefresh` 状态机，由项目侧自主读取当天最新 CSV 并**倒序插入**（最新数据置顶）。

---

### 16.3 流线控件错位与实战踩坑对照表

* **流线控件 `Anchor` 四向锚定错位**：WinForms 设计器中若误将 `convStatus` 控件的 `Anchor` 设为 `Top, Bottom, Left, Right`，窗口加载时控件会被强行拉伸并堆叠到容器右下角，遮挡工站标签与调试面板。流线控件的 `Anchor` 必须保持为 `Top, Left`。

#### 实战高频踩坑速查表

| 现象 | 根因 | 标准修法 |
| :--- | :--- | :--- |
| 启动后工站不动、日志不刷 | `TaskSelect = -1`，外层 `switch` 匹配不到 | 在 `Step.运行前检查` 入口显式重置 `TaskSelect` |
| 步序 `0` 的 `case` 永远不进 | `SetStep(0)` 被基类自动归一成 `10` | 删除 `= 0` 枚举，合并到 `运行前检查 = 10` |
| 两件产品落盘同 SN | `承接载具SN` 遇到空值时保留了旧值 | 为空也必须覆盖清空；断链处用上游 `mConvData` 兜底 |
| 流线控件跳过 A 或两段显示同 SN | `PrevFLNum == -1` 处未手动传 SN，或传后未清上游 | 在 `HandleCurrentStation` 手动传递并立即清空上游 `SN` |
| 生产表启动弹窗或运行中突然变空 | 控件自读旧格式文件失败 / 表头不匹配 / `Id` 恒 0 被去重 | 置空 `FileDirectory`、`Id` 自增、固定标准表头、自写倒序读盘 |
| 断点续接误判产品 NG | `Ready()` 阶段清空了在制虚拟流线数据 | 引入 `断点续接挂起中` 标志，真跳入续接步时保护数据 |
| 空跑误报“安全门已打开” | 安全门检测未豁免脱机/空跑模式 | 判断条件增加 `!mGlobal.OffLine_VirtualRunMode && !mGlobal.DryRunMode` |
