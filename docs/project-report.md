# 项目报告（统稿模板）

- 统稿：成员7 林诗涵
- 状态：7/8/9/10 节已由成员7 起草，其余章节等待对应成员填充
- 使用方式：每人只改自己负责的章节，由成员7 林诗涵统一术语、图表编号和格式。

## 章节与分工

| 章节 | 内容 | 主写 | 状态 |
|---|---|---|---|
| 摘要 | 问题、方案、结果、局限 | 成员1 | 待填 |
| 1 背景与问题 | 食堂找座位痛点、目标用户 | 成员1 | 待填 |
| 2 需求与“空位”定义 | 功能/非功能需求、占座规则 | 成员1 | 待填 |
| 3 系统架构 | 采集→检测→跟踪→映射→防抖→API→前端 | 成员1 | 已有 `docs/architecture.md` |
| 4 视觉算法 | 检测、跟踪、座位映射、状态机 | 成员2/3 | 待填 |
| 5 数据与标定 | 数据集、标注、座位布局 | 成员4 | 模板待成员4 填（`docs/data-card.md`） |
| 6 后端与前端 | 数据契约、SSE、座位图、大屏 | 成员5/6 | 待填 |
| 7 测试与评估 | 测试方法、用例、结果、指标 | 成员7 林诗涵 | 已起草（见下文 + `docs/test-report.md`） |
| 8 部署与运维 | 三种模式、环境、故障处理 | 成员7 林诗涵 | 已起草（见下文 + `docs/deployment.md`） |
| 9 隐私与合规 | 数据流、最小化、审批 | 成员7 林诗涵 | 已起草（见下文 + `docs/compliance.md`） |
| 10 局限与改进 | 真实精度、遮挡、多摄像头 | 成员7 林诗涵 + 全员 | 已起草（真实精度待全员补） |
| 11 分工与总结 | 7 人分工、协作规则 | 成员1 | 见 `docs/team-roles.md` |
| 附录 | API、测试用例、演示脚本 | 成员1/成员7 林诗涵 | 已有 `docs/api.md` |

## 7 测试与评估

> 完整数据与复现命令见 `docs/test-report.md`；本节保留报告正文需要的结论。

### 7.1 测试目标

验证三件事：接口契约在成员2/3/5 合并后仍然一致；mock / file / vision 三种数据源与异常降级可用；从安装、启动到答辩前检查可复现。

### 7.2 环境与版本

- 操作系统：Linux（本地/CI）；Windows 已由评审人工验证安装与 mock 启动，preflight 的 SSE 误报已在 Linux 回归测试中覆盖。
- Python 3.14.8；fastapi 0.141.1、starlette 1.3.1、uvicorn 0.44.0、httpx 0.28.1、pytest 9.1.1、numpy 2.5.3。
- 数据源：mock、file、临时 uvicorn；硬件为 CPU，无 GPU。

### 7.3 测试方法

| 层次 | 内容 | 入口 |
|---|---|---|
| 单元测试 | 座位映射、状态机、跟踪器、快照、数据源、脱敏与数据校验 | `pytest tests/unit` |
| 集成测试 | API 契约、`/api/source`、`/api/history`、`/api/metrics`、SSE 补发/限流/并发、坏文件容错、preflight | `pytest tests/integration` |
| 成员回归 | 成员2 跟踪、成员3 座位映射与状态机 | `pytest tests/` |
| 后端测试 | 成员5 后端服务与 SSE | `pytest backend/tests` |
| 冒烟 | 真实 uvicorn 启动、三模式基础链路 | `python tests/smoke.py` |
| 稳定性 | 30 分钟 mock 长跑、内存/版本/SSE 抽检 | `python scripts/test/stability_probe.py --seconds 1800` |
| 答辩前检查 | 服务、接口、SSE、首页 | `scripts/demo/preflight_check.sh` |

### 7.4 结果

截至 `main` `2b3150c`（PR #4 合并后）：

| 范围 | 数量 | 结果 |
|---|---:|---|
| `tests/unit` | 50 | 全部通过 |
| `tests/integration` | 21 | 全部通过 |
| `tests/test_member2_tracking.py` | 3 | 全部通过 |
| `tests/` 根目录成员3 回归 | 42 | 全部通过 |
| `backend/tests` | 96 | 全部通过 |
| **合计** | **212** | **0 失败** |

补充结果：

- 冒烟：ALL PASS；答辩前检查：6/6 PASS。
- 短时延迟（mock、本机回环、`PUSH_INTERVAL=0.2`）：端到端 p50 0.4 ms / p95 0.6 ms，服务端发布延迟 p95 0.244 ms。
- 30 分钟长跑（mock、`PUSH_INTERVAL=0.5`，基线 `5b92335`）：RSS 51.1 → 57.3 MB，后 18 分钟仅 +0.6 MB；版本单调、0 degraded、SSE 与断线重连抽检 30/30 通过。

### 7.5 未覆盖

- 真实食堂画面下的检测精度、YOLO mAP / MOTA、遮挡场景。
- 真实 4 路 vision 并发的 CPU/GPU/延迟。
- Windows 自动化测试（目前仅人工实跑）。
- 前端页面视觉与交互（由成员6 人工走查）。

### 7.6 结论

自动化测试覆盖了契约、三种数据源、异常降级、SSE 与部署检查，系统链路可复现；真实视觉精度与多路并发需在答辩机器和真实数据上补测，报告中不得把 mock 结果写成真实准确率。

## 8 部署与运维

> 完整环境变量、命令与 FAQ 见 `docs/deployment.md`。

### 8.1 三种运行模式

| 模式 | 用途 | 关键配置 |
|---|---|---|
| mock | 答辩兜底、无摄像头演示 | `SEAT_SOURCE=mock` |
| file | 读取视觉进程写出的 `state.json` | `SEAT_SOURCE=file`、`STATE_FILE` |
| vision | 进程内采集 + 检测 + 跟踪 | `SEAT_SOURCE=vision`、`VIDEO_SOURCE` |

### 8.2 启动方式

- Linux/macOS：`scripts/setup.sh` → `scripts/run.sh`。
- Windows：`scripts/setup.ps1` → `scripts/run.ps1`，支持 `-Source` 与 `VENV_DIR`。
- 启动后访问 `http://127.0.0.1:8000/`；接口文档 `/docs`，健康检查 `/api/health`。

### 8.3 部署验证

1. 运行 `scripts/check_env.py` 检查 Python、依赖与关键环境变量（RTSP 凭据已脱敏）。
2. 运行 `scripts/demo/preflight_check.sh`，确认服务、接口、SSE 与首页 6 项全 PASS。
3. 无真实摄像头时用 `scripts/replay/start_fake_rtsp.sh` 或 `SEAT_SOURCE=mock` 演练。

### 8.4 故障与降级

- 数据源不可用：`/api/health` 返回 `degraded=true`，`/api/source` 给出原因；前端继续显示上一帧或模拟数据。
- vision 初始化失败：按 `ALLOW_MOCK_FALLBACK` 回退 mock，并在 `/api/source.detail.fallbackReason` 暴露原因。
- SSE 断线：浏览器按 `retry` 重连，带 `Last-Event-ID` 补发；连接超限返回 503 + `Retry-After: 5`。
- 常见问题：座位布局缺失先跑 `tools/gen_seats.py`；端口占用改 `PORT`；YOLO 权重缺失改用 mock。

### 8.5 安全边界

当前服务无鉴权、CORS 为 `*`，只适合本机或受控内网演示；不要直接暴露到公网。

## 9 隐私与合规

> 完整数据流、审批模板与许可证见 `docs/compliance.md`。

### 9.1 数据流与最小化

摄像头画面只在后端进程内存中解码与推理，输出“某座位是否有人”的布尔状态与统计；不保存原始视频、不提取人脸特征、不做身份识别。`personId` 仅用于调试跟踪，不作为身份标识。

### 9.2 数据清单

| 数据 | 是否落盘 | 说明 |
|---|---|---|
| 原始视频帧 | 否 | `backend/app/capture.py` 只在内存取帧，不编码、不写文件 |
| 座位状态快照 | 内存环形缓冲 | `HISTORY_SIZE` 控制，重启即清空 |
| 视觉状态文件 | 是（file/vision 模式） | `data/state.json`，由视觉进程写出；字段与 `/api/state` 一致，不含原始画面 |
| 运行日志 | 否（默认控制台） | RTSP 凭据统一脱敏为 `rtsp://***@host/path`；重定向到文件由部署方负责 |
| 离线演示视频 | 是（仅本机） | `demo_tracking.py` 生成，含原始画面，需授权、脱敏、用完删除 |

### 9.3 合规措施

- 在线服务不接真实食堂监控时，答辩使用 mock 或录播，并在报告中注明。
- 离线演示视频只在本机使用，展示前脱敏，展示后删除。
- 若接入真实摄像头：先取得食堂/学校审批与告知，明确点位、保留期限和访问权限；公开数据集需附许可证与引用。

### 9.4 风险与应对

| 风险 | 应对 |
|---|---|
| 原始画面泄露 | 在线服务不落盘；离线视频脱敏并即时删除 |
| RTSP 凭据进入日志 | `backend/app/redact.py` 与 `scripts/redact.py` 统一打码 |
| 被误认为人脸识别 | 文档与演示中明确只输出座位占用状态，不做身份识别 |

## 10 局限与改进

### 10.1 当前局限

1. 真实精度未测：目前只有系统联调与 mock/file 验证，没有真实食堂画面的 mAP / MOTA。
2. 遮挡与坐姿：高峰期人群遮挡会导致漏检，站姿/弯腰也会影响脚点定位。
3. 域差异：公开数据集与真实食堂在光照、机位、桌椅布局上存在差异。
4. 单摄像头、单机：当前以单路视频和本机部署为主，未验证多摄像头拼接与跨机扩展。
5. 长跑范围有限：30 分钟长跑在 mock + 本机回环完成，未覆盖真实 YOLO/OpenCV 长时间内存。
6. 工程边界：无鉴权、CORS 为 `*`；Windows 目前只有人工验证，没有自动化测试。
7. 前端视觉：页面视觉与交互由成员6 人工走查，自动化只覆盖静态资源可访问。

### 10.2 改进方向

- 精度：补充真实食堂标注数据，按场景分层评估；引入头肩检测或人体关键点，降低遮挡影响。
- 多路：增加多摄像头标定与区域合并，评估边缘设备部署与推理加速。
- 稳定性：在答辩机器上做真实 vision 长跑与 4 路并发，记录 CPU/GPU/延迟与内存曲线。
- 工程化：增加鉴权、CORS 白名单、结构化日志与指标告警；补 Windows 自动化测试。
- 数据闭环：用误检/漏检样本做主动学习，持续更新数据集与座位布局。

## 附录 A 最终验收清单（答辩前）

### A.1 代码与主线

- [ ] `main` 已包含 PR #4、#8 与成员4 数据 PR，工作树干净
- [ ] `bash scripts/test/run_all.sh`：`tests/` + `backend/tests/` 全通过，smoke ALL PASS
- [ ] `BASE=http://127.0.0.1:8000 bash scripts/demo/preflight_check.sh`：6/6 PASS
- [ ] `docs/test-report.md`、`docs/changelog.md` 的提交号与测试计数已更新

### A.2 演示环境

- [ ] `SEAT_SOURCE=mock` 可启动，断网/无摄像头时可切换
- [ ] 真实摄像头或假 RTSP 至少有一种可用，`/api/source` 显示 `simulated=false`
- [ ] 浏览器打开首页正常，座位图随 SSE 刷新；手机同网段可访问
- [ ] 大屏全屏（F）、分辨率与字体已确认

### A.3 材料

- [ ] `docs/project-report.md` 各章节已由对应成员填充并统稿
- [ ] `docs/data-card.md` 真实信息、审批与许可证已填
- [ ] `docs/compliance.md` 第 9 节真实接入材料已补（如实际部署）
- [ ] 演示脚本、PPT、录屏备份已就绪

### A.4 现场兜底

- [ ] 准备录屏备份，避免现场网络/摄像头故障
- [ ] 准备 mock 启动命令与备用端口
- [ ] 记录现场实际提交号、测试计数与演示时间

## 格式约定

- 图表编号：图 1、图 2；表 1、表 2。
- 术语统一：座位（seat）、区域（zone）、空位（free seat）、占用（occupied）。
- 代码/命令用等宽字体，附运行目录。
- 所有指标注明数据来源（mock / file / 真实视频）。
