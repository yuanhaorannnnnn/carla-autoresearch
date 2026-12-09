<div align="center">

<img src="assets/branding/hero.png" alt="CARLA Agent" width="760">

**从有界仿真操作，到可追溯的 LiDAR 参数实验。**  
*Atomic skills and bounded Auto Research for CARLA.*

[系统分层](#系统分层) · [快速开始](#快速开始) · [Auto Research 实验层](#auto-research-实验层) · [技能覆盖](#技能覆盖) · [验证证据与边界](#验证证据与已知边界)

</div>

**CARLA Agent**（仓库名 `carla-autoresearch`）把 CARLA 仿真操作、传感器工作流与有界 **Auto Research** 参数实验控制器组织为一个 coding-agent 插件。它把领域知识（`107` 项技能 + `2` 项旧名兼容入口）、`17` 项已封装原子操作与冻结计划的实验闭环显式分层，使每一次只读观测、传感器采集与 RayCast LiDAR 参数 `tradeoff` 对比都可复查、可归因。

> **Development preview（`sprint42` 参考基线）。** CARLA / Unreal Engine 与匹配的 `carla` PythonAPI 均为外部依赖，本仓库不包含仿真器。标准上游 CARLA 的可用子集须按实际服务端 API 核对。

---

## 系统分层

```text
  任务意图与解释（Coding Agent）
                 │
    ┌────────────┴──────────────────────────────────────┐
    ▼                                                   ▼
  领域技能层（107 + 2 兼容入口）                 Auto Research 实验层
  · 运行时、地图、车辆与交通 / OSI（44）          · 冻结研究计划（research validate）
  · 传感器：9 相机 / 5 LiDAR / 3 雷达等（25）     · 固定负载采集与测量（capture / benchmark）
  · 工程构建、资产与地图制作（30）                · 离线只读判定（research compare）
  · 采集、入门与研究工作流（8）                   · 有限参数搜索（预算 · 确认 · 恢复）
    │                                                   │
    └────────────┬──────────────────────────────────────┘
                 ▼
  控制器与隔离 CARLA Worker（17 项基础原子操作 · 独占 Session 租约）
  · 控制器无第三方运行时依赖（Python 3.10+）
  · Worker 使用 profile 指定的 Python 3.8+ 与匹配 carla wheel
```

1. **只读发现与领域路由**：无需启动 CARLA 即可离线检索技能说明与操作 Schema；涉及世界/Actor 变更的任务必须通过独占 session 与版本核对。
2. **有界传感器采集（`capture run`）**：支持 RGB 与 RayCast LiDAR 配方，落盘原始文件与 frame/timestamp 元数据，并在结束时清理自有 Actor。
3. **可追溯参数实验（`research validate` / `compare`）**：在同一 CARLA 构建内执行有限参数 `tradeoff`，严格分离**执行、有效性底线检查与改进判定**，保留失败轮次。

---

## 快速开始

### 1. 离线探索技能与契约（无需启动 CARLA）

要求 Python `3.10+`（以下为开发 checkout 试用路径，非正式插件安装步骤）：

```bash
git clone https://github.com/yuanhaorannnnnn/carla-autoresearch.git
cd carla-autoresearch
export PYTHONPATH="$PWD/src"

python3 -m carla_agent skills list --category sensors
python3 -m carla_agent skills show carla-lidar-mems
python3 -m carla_agent schema vehicle.control
```

### 2. 连接本地 CARLA 实例

复制 [profiles/examples/local.json](profiles/examples/local.json)，填入本机 CARLA Python 解释器与输出目录，先运行只读诊断：

```bash
python3 -m carla_agent connection doctor --profile /absolute/path/local.json
python3 -m carla_agent world inspect --profile /absolute/path/local.json
```

只读连接检查、采集前置条件与能力边界见 [docs/getting-started.md](docs/getting-started.md)。

---

## Auto Research 实验层

实验层直接复用控制器与采集契约（契约规范见 [references/carla-research.md](references/carla-research.md) 与 [program.md](program.md)）：

```bash
# 运行前校验冻结计划（允许变化的参数、有效性底线、阈值与预算）
python3 -m carla_agent research validate --plan plan.json

# 对已完成 trial 产物做离线只读比较（不重启仿真）
python3 -m carla_agent research compare --run /absolute/path/to/completed-run
```

- **当前支持范围**：同一 CARLA 构建内的 RayCast LiDAR 有限参数 `tradeoff`——比较客户端 `tick → callback` 延迟，同时核验声明的点数与有限坐标底线。
- **明确边界（非当前能力）**：不是 GPU 内核计时，不证明几何等价或物理传感器精度；源码自动修改与跨构建优化尚未接入。

---

## 技能覆盖

| 能力域 | 数量 | 代表入口 |
|---|---:|---|
| 运行时、地图、车辆与交通 | 44 | Session、时钟、OpenDRIVE、外部动力学、TM、[交通信号](skills/carla-traffic-signals/SKILL.md)、天气、真值与 OSI |
| 传感器 | 25 | [双目相机](skills/carla-camera-stereo/SKILL.md)、[MEMS LiDAR](skills/carla-lidar-mems/SKILL.md)、3 种雷达、IMU、GNSS、DVS、RSS |
| 工程与资产 | 30 | 环境构建、资产导入、地图制作、NavMesh、扩展开发与协议 |
| 采集、教学与研究 | 8 | Sensor Rig、Capture、Dataset、Onboarding、[实验比较](skills/carla-compare/SKILL.md) |

> 技能数量表示已整理的领域指引（分别标注 `native-api`、`conditional` 或 `workflow`），**不表示 107 项都已封装为 CLI 或完成实机验收**。当前已封装 **17 项基础原子操作**；USD、原生 ROS2 与部分 Editor 地图制作路径存在明确依赖或实现缺口，详见 [docs/skill-catalog-sprint42.md](docs/skill-catalog-sprint42.md)。

---

## 验证证据与已知边界

无需 CARLA 二进制即可在开发环境复现的离线验证：

```bash
python3 -m venv .venv
.venv/bin/python -m pip install '.[test]'
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -v
.venv/bin/python scripts/update_skill_catalog.py --check
```

| 已有证据 | 覆盖范围 | 不能推导的结论 |
|---|---|---|
| 109 份技能结构、引用与索引检查 | 路径、元数据与命令引用一致 | 不能证明自然语言必然路由正确或服务端支持 |
| 85 项本地测试（50 worker/protocol + 30 研究 + 5 CLI） | fake/synthetic 输入下的契约、所有权、预算与防篡改 | 不代表真实物理运行或真实性能收益 |
| 6 项独立只读技能边界演练 | DVS、MEMS、单灯冻结、USD、所有权、跨 episode 配对 | 不是 107 项工作流的端到端覆盖 |
| 既有 `0.10.0` 二进制上的短采集记录 | Town05 RGB 3 帧、RayCast 6 帧与自有资源清理 | 源码 commit 未核实，不能归因到 `sprint42` 构建 |

完整状态与后续计划见 [docs/status.md](docs/status.md)、[docs/architecture.md](docs/architecture.md) 与 [docs/installation-demo.md](docs/installation-demo.md)。

---

## 仓库目录与历史来源

- `src/carla_agent/` — 控制器、Schema、采集与研究 CLI
- `skills/` · `references/` — 109 份技能定义、执行契约（[program.md](program.md)）与[共享规则](references/carla-agent-shared.md)
- `docs/` — [架构边界](docs/architecture.md)、[17 项原子操作契约](docs/implementation-contract.md)、[迁移说明](docs/migration.md)
- `legacy/` — 保留迁移前实现以供追溯（[legacy/carla-v0](legacy/carla-v0) 旧 CARLA 实验循环；[legacy/training](legacy/training) 源自 [karpathy/autoresearch](https://github.com/karpathy/autoresearch)），不随新工具安装

参与贡献与问题反馈见 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [Issues](https://github.com/yuanhaorannnnnn/carla-autoresearch/issues)。CARLA Agent 为独立社区项目。
