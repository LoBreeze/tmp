# hardware-schematic-review Skill 总览文档

> 物理路径：`mvp_demo/skills/hardware-schematic-review/`
> 角色：Codex 主 agent → Planner；派发出的 subagent → Checker
> 入口：`SKILL.md`（按角色路由到 `harness/planner_prompt.md` 或 `harness/checker_prompt.md`）

---

## 1. 总体流程

### 一图概览

```
User input: 原理图 PDF + 网表 TXT
        │
        ▼
┌───────────────────────── Planner（主 Agent）──────────────────────────┐
│                                                                      │
│  ① init_run.py                                                      │
│      └─ 创建 <cwd>/hardware_review/<YYYY-MM-DD-HH-MM-SS>/            │
│         (inputs.json + checker_reports/ + logs/)                     │
│                                                                      │
│  ② 多轮 check-point 生成                                              │
│      └─ 读 references/router.md + 选定 domain router + 关键 abstract │
│      └─ 每轮 batch JSON ──▶ append_checkpoint.py                     │
│                          ▶ checkpoints.json (atomic append, 去重)    │
│                                                                      │
│  ③ 聚合成 1–6 个 task                                                 │
│      └─ 直接写 <work_dir>/tasks.json                                 │
│      └─ validate_json.py（schema：tasks.schema.json）                │
│                                                                      │
│  ④ 派发 subagent（mandatory，每 task 一个 clean-context Checker）     │
│      └─ bootstrap message：role / task_id / work_dir                 │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
            ┌────────── Checker ×N（并行 / 串行均可）─────────┐
            │                                                │
            │  Step 1：task2checker.py --task-id T-xx         │
            │      └─ stdout = 完整任务 prompt（不落盘）       │
            │                                                │
            │  Step 2：审证（§2.1–§2.6 六个不可跳子步骤）       │
            │      §2.1 evidence tiers                       │
            │      §2.2 主动找 abstract.md                    │
            │      §2.3 expected-BoM sweep + typical-app     │
            │      §2.4 polarity sweep                       │
            │      §2.5 control-signal intent map            │
            │      §2.6 positive_checks 必带反向证据           │
            │                                                │
            │  Step 3：写 checker_reports/T-xx.json           │
            │      └─ validate_json.py（checker_report 校验） │
            │                                                │
            │  Step 4：回 Planner 一段 plain-text 摘要         │
            │                                                │
            └────────────────────────────────────────────────┘
                                 │
                                 ▼
                          回 Planner 汇总
                                 │
                                 ▼
┌────────────────────── Planner（继续）──────────────────────┐
│                                                            │
│  ⑤ aggregate_report.py --work-dir <work_dir>               │
│      └─ schematic_review_report_<ts>.md   (写在 work_dir)  │
│      └─ schematic_review_report_<ts>.json (写在 work_dir)  │
│                                                            │
│  ⑥ 给用户一段简短回复 + 报告路径                              │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 关键约束

- **subagent 派发是强制的**（`SKILL.md` + `planner_prompt.md` §4）。Planner 不许在自己上下文里跑 Checker，环境拒绝就停下报错给用户。
- **work_dir 隔离**：每次运行新建 `<cwd>/hardware_review/<YYYY-MM-DD-HH-MM-SS>/`，所有中间产物 & 最终报告都落在里面，互不污染。
- **per-task prompt 不落盘**：`task2checker.py` 走 stdout（状态 JSON 走 stderr），可重放、可重跑。
- **must-submit 规则**：Checker 必须用结构化 JSON 报告结束，不允许只说自然语言；不确定就 `needs_review` + `unknowns`。
- **5 档证据 tier**：`netlist` > PDF 视觉 > PDF 文本 > skill abstract > inference；image-only 事实在无视觉能力时必须列 unknowns，不能默认不存在。

---

## 2. 文件与目录索引

### 顶层


| 路径            | 类型            | 作用                                                               |
| ------------- | ------------- | ---------------------------------------------------------------- |
| `SKILL.md`    | Skill 入口      | 角色路由表 + work_dir 约定 + 全局 evidence/severity 规则 + domain 索引 + 维护指南 |
| `harness/`    | 工作流脚本和 prompt | Planner / Checker 的"操作系统"                                        |
| `references/` | 领域知识库         | 6 个 domain × 21 份 component datasheet + 各 domain 的 router        |


### `harness/` 内部


| 路径                                   | 类型     | 作用                                                                                                  |
| ------------------------------------ | ------ | --------------------------------------------------------------------------------------------------- |
| `harness/planner_prompt.md`          | Prompt | Planner 全流程指令（reading order / init_run / 多轮 checkpoint / tasks 聚合 / 派 subagent / 收回执 / 汇总报告 / 回复用户） |
| `harness/checker_prompt.md`          | Prompt | Checker 全流程指令，§2 是六步审证（evidence tiers / 找 abstract / BoM sweep / polarity / control intent / 反向证据）  |
| `harness/README.md`                  | 文档     | 给开发者看的简要清单 + 最小命令序列                                                                                 |
| `harness/templates/task_prompt.md`   | 模板     | 被 `task2checker.py` 渲染成每个 Checker 的任务 brief                                                         |
| `harness/templates/final_summary.md` | 模板     | Planner 给用户最终回复的样板                                                                                  |


### `harness/scripts/`（5 个 Python 脚本，外部依赖 0）


| 路径                     | 由谁调用    | 输入                                                       | 输出                                                      |
| ---------------------- | ------- | -------------------------------------------------------- | ------------------------------------------------------- |
| `init_run.py`          | Planner | `--schematic` + `--netlist`                              | 新建 work_dir，写 `inputs.json`，stdout 返回 `work_dir` 路径     |
| `append_checkpoint.py` | Planner | `--work-dir` + `--json-file` 或 `--stdin`（一批 check_point） | append 到 `checkpoints.json`，每条 schema 校验、去重，原子写         |
| `task2checker.py`      | Checker | `--work-dir` + `--task-id`                               | **stdout**：渲染好的任务 prompt；**stderr**：一行 JSON 状态；**不落盘**  |
| `validate_json.py`     | 两边都用    | `--schema` + `--json`                                    | 0/1 退出码 + 错误位置                                          |
| `aggregate_report.py`  | Planner | `--work-dir`                                             | `schematic_review_report_<ts>.md` + `.json` 写进 work_dir |


### `harness/schemas/`（6 份 JSON Schema）


| 文件                           | 形状                       | 用途                                   |
| ---------------------------- | ------------------------ | ------------------------------------ |
| `check_point.schema.json`    | 单个 check_point           | 被 `append_checkpoint.py` 逐条用         |
| `checkpoints.schema.json`    | `[check_point, ...]`     | 顶层 `checkpoints.json` 的形状            |
| `task.schema.json`           | 单个 task                  | 被 `tasks.schema.json` 引用             |
| `tasks.schema.json`          | `{"tasks": [task, ...]}` | 顶层 `tasks.json` 的形状                  |
| `checker_report.schema.json` | 单个 Checker 报告            | 每份 `checker_reports/T-xx.json` 必须满足  |
| `final_report.schema.json`   | 完整聚合                     | `aggregate_report.py` 产出的 `.json` 满足 |


### 运行时产生的 `work_dir/`（每次运行独立）

```
<cwd>/hardware_review/<YYYY-MM-DD-HH-MM-SS>/
  inputs.json                              # 输入元信息
  checkpoints.json                         # Planner 多轮 append
  tasks.json                               # Planner 最终任务列表
  checker_reports/T-xx.json                # 每个 Checker 一份
  schematic_review_report_<ts>.md          # 用户看的报告
  schematic_review_report_<ts>.json        # 机器可读聚合
  logs/                                    # 可选
```

---

## 3. 领域知识 & 引用的 PDF

`references/router.md` 是顶层目录，下设 **6 个 domain**，共 **21 份 datasheet**。每个组件文件夹里有：

- `abstract.md` —— 结构化摘要（pinout / 推荐外围 BoM / typical application / deterministic review rules）
- `<Component>.pdf` —— 原始 datasheet

### 3.1 Power regulation and switching `power_regulation_and_switching_review/`

> LDO / boost / load switch / MOSFET / 电感 / EN-FB-SW-VOUT-VIN / 电流/热/去耦


| 组件文件夹                    | PDF                         | 用途                     |
| ------------------------ | --------------------------- | ---------------------- |
| `U5_DS8303_50D4/`        | `U5_DS8303_50D4.pdf`        | LDO 稳压器                |
| `U7_Boost_SY5951/`       | `U7_Boost_SY5951.pdf`       | 同步 boost（典型用于 VLED 5V） |
| `U10_LoadSwitch_SY5701/` | `U10_LoadSwitch_SY5701.pdf` | 负载开关                   |
| `Q2_MOSFET_TPM2008P3/`   | `Q2_MOSFET_TPM2008P3.pdf`   | MOSFET                 |
| `L_LQW15DN100/`          | `L_LQW15DN100.pdf`          | 小电感（高频信号侧）             |
| `L_PLEA67BBA2R2M/`       | `L_PLEA67BBA2R2M.pdf`       | 2.2μH 功率电感（boost）      |


### 3.2 Battery and protection `battery_and_protection_review/`

> 单节锂电池保护、shipping mode、Schottky 保护/整流、反接、过充/过放/短路


| 组件文件夹             | PDF                  | 用途                         |
| ----------------- | -------------------- | -------------------------- |
| `U6_CM1126B_WAC/` | `U6_CM1126B_WAC.pdf` | 锂电保护 IC（CNT shipping mode） |
| `D_BAT30F4_ST/`   | `D_BAT30F4_ST.pdf`   | Schottky（ST 厂）             |
| `D_BAT30F4_Alt/`  | `D_BAT30F4_Alt.pdf`  | Schottky（替代厂家）             |
| `DS6101ADD4/`     | `DS6101ADD4.pdf`     | DS6101A 系列保护元件             |


### 3.3 MCU and digital interfaces `mcu_digital_interface_review/`

> 主 MCU、I2C/SPI/SWD/ADC/GPIO、传感器总线、加速度计、温度传感器、地址冲突 / 上拉 / 中断


| 组件文件夹                        | PDF                             | 用途     |
| ---------------------------- | ------------------------------- | ------ |
| `U1_Main_MCU_BCL603S2P/`     | `U1_Main_MCU_BCL603S2P.pdf`     | 主控 MCU |
| `U3_Accelerometer_QMA6100P/` | `U3_Accelerometer_QMA6100P.pdf` | 加速度计   |
| `U8_U9_TempSensor_GXT310/`   | `U8_U9_TempSensor_GXT310.pdf`   | 双温度传感器 |


### 3.4 PPG AFE and optical frontend `ppg_afe_optical_frontend_review/`

> GH3026 PPG AFE、绿/红/IR LED、光电二极管、VLED boost、LED/PD 映射、HR/SpO2 光学子系统


| 组件文件夹                     | PDF                          | 用途                        |
| ------------------------- | ---------------------------- | ------------------------- |
| `U14_PPG_Sensor_GH3026/`  | `U14_PPG_Sensor_GH3026.pdf`  | Goodix GH3026 PPG AFE 主芯片 |
| `LED_JF_EA2008/`          | `LED_JF_EA2008.pdf`          | 国产 LED（GH3026 LED sink 端） |
| `LED_OSRAM_CT_DELSS1_12/` | `LED_OSRAM_CT_DELSS1_12.pdf` | OSRAM LED（备选）             |
| `PD_JF_RA3220P94N02/`     | `PD_JF_RA3220P94N02.pdf`     | 光电二极管 PD                  |


### 3.5 Capacitive touch electrode `capacitive_touch_electrode_review/`

> IQS7211E touch / trackpad / proximity controller、电极、TX/RX、VREG 电容、RDY/MCLR、Overlay/Layout 约束


| 组件文件夹                | PDF                     | 用途      |
| -------------------- | ----------------------- | ------- |
| `U2_Touch_IQS7211E/` | `U2_Touch_IQS7211E.pdf` | 电容触摸控制器 |


### 3.6 RF / NFC / antenna / interconnect `rf_nfc_antenna_interconnect_review/`

> 天线弹片、NFC tag/线圈、AC0/AC1、板对板连接器、接触电阻、机械 / PCB 类 unknowns


| 组件文件夹                           | PDF                                | 用途             |
| ------------------------------- | ---------------------------------- | -------------- |
| `U4_NFC_ST25DV04KC/`            | `U4_NFC_ST25DV04KC.pdf`            | ST25DV NFC tag |
| `ANT_Antenna_Spring_818014563/` | `ANT_Antenna_Spring_818014563.pdf` | 天线弹片           |
| `J1_P1_BTB_Connector_BM29B0/`   | `J1_P1_BTB_Connector_BM29B0.pdf`   | 板对板连接器         |


### 3.7 PDF 一览（21 份，按 domain 汇总）


| Domain                                  | PDF 数  |
| --------------------------------------- | ------ |
| `power_regulation_and_switching_review` | 6      |
| `battery_and_protection_review`         | 4      |
| `mcu_digital_interface_review`          | 3      |
| `ppg_afe_optical_frontend_review`       | 4      |
| `capacitive_touch_electrode_review`     | 1      |
| `rf_nfc_antenna_interconnect_review`    | 3      |
| **合计**                                  | **21** |


---

## 4. 维护指南（来自 SKILL.md）

新增 datasheet 时按这个顺序做，能保持索引一致：

1. 把 PDF 放到对应 domain 文件夹下的新组件子目录里。
2. 在该组件目录写 `abstract.md`（**关键**：要包含 `Required local capacitors and pins` / `Supply architecture recommendations` / `Typical application` / `Deterministic review rules` 等可被 Checker §2.3 BoM sweep 消费的段落）。
3. 更新该 domain 的 `router.md`：阅读顺序、触发关键词、跨域引用。
4. 只有当新增 domain 或 routing 逻辑变化时，才更新 `references/router.md`。
5. `SKILL.md` 保持简短，domain 细节放进 `references/`。

