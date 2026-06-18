# COMSOL-Codex-MATLAB/Simulink 协同工作流说明

本文记录当前已验证的自动建模与仿真路线。该路线是全局方法论，不只适用于本专利项目；具体项目中应按任务场景选择最小足够路线。

## 1. 三条默认路线

### 路线 A：Codex -> MATLAB/Simulink

适用场景：

- 算法原型、参数辨识、数据清洗、曲线拟合、统计分析；
- 控制策略、系统级模型、Simulink 逻辑、批量脚本仿真；
- 不需要高保真几何/多物理场 PDE 的任务。

执行方式：

1. Codex 通过 MATLAB MCP 运行 MATLAB 代码或测试脚本。
2. MATLAB/Simulink 执行算法、系统模型或数据处理。
3. Codex 检查输出、日志、图表或仿真对象，并整理结论。

可靠性状态：可操作。已确认 MATLAB MCP 能执行 MATLAB 代码；具体任务仍需按模型依赖和运行时间验证。

### 路线 B：Codex -> COMSOL

适用场景：

- COMSOL 高保真物理场建模；
- 几何、材料、边界、物理场、网格、研究步、结果节点的交互式修改；
- 用户需要在 COMSOL GUI 中检查模型变化。

执行方式：

1. 用户启动 COMSOL Server，默认端口 `2036`。
2. 用户通过 COMSOL Client/GUI 连接 server，并在 GUI 中打开目标 `.mph`。
3. Codex 通过 Python/mph 或等价 COMSOL API 连接同一 server。
4. Codex 先列出 server 当前加载模型，读取真实 tag：模型、组件、几何、物理场、研究步、参数、选择集。
5. Codex 通过脚本修改 server 内存中的同一个模型对象。
6. 用户在 GUI 中检查变化；最终保存由 GUI 执行。

可靠性状态：已验证。测试中 Codex/Python 连接 `localhost:2036`，识别 GUI 已打开的 `测试.mph`，读取 `comp1/geom1/cyl1`，添加 `codex_radius` 与 `codex_height`，修改圆柱几何并重建，用户已在 GUI 中看到变化。

### 路线 C：Codex -> MATLAB/Simulink -> COMSOL

适用场景：

- 物理场模型与算法、控制、优化、参数扫描、灵敏度、代理模型、降阶模型等外循环耦合；
- MATLAB/Simulink 负责任务编排或控制策略，COMSOL 负责高保真物理场响应；
- 需要把 COMSOL 结果回传到 MATLAB 进行分析、拟合、优化或系统级决策。

执行方式：

1. COMSOL Server 在 `2036` 运行，GUI 可作为模型检查界面。
2. MATLAB 添加 COMSOL LiveLink 路径：`D:\COMSOL63\Multiphysics\mli`。
3. Codex 通过 MATLAB MCP 执行 MATLAB 脚本。
4. MATLAB 通过 `mphstart('localhost', 2036)` 连接 COMSOL Server。
5. MATLAB 使用 `mphload(<modelTag>)` 接入 server 中已加载模型。
6. MATLAB 修改参数、触发几何/研究步/求解、读取结果。
7. Codex 检查 MATLAB 日志与 COMSOL server 状态，必要时用 Python/mph 交叉验证。
8. GUI 用于人工检查和最终保存。

可靠性状态：已验证最小闭环。测试中 MATLAB LiveLink 成功连接 `localhost:2036`，识别 `Model3 - E:\agentwork_Patent_0521\模型仿真\测试.mph`，将 `codex_radius` 从 `2[mm]` 改为 `3[mm]` 并重建几何；随后 Python/mph 顺序读取同一 server 模型，确认 `codex_radius=3[mm]`，`cyl1_r=codex_radius`。

## 2. 路线选择原则

优先选择最小足够路线：

1. 如果 MATLAB/Simulink 已能完成任务，不强行引入 COMSOL。
2. 如果任务本质是高保真物理场、几何、边界或局部场分布，使用 Codex -> COMSOL。
3. 如果任务需要物理场响应与算法/控制/优化外循环耦合，使用 Codex -> MATLAB/Simulink -> COMSOL。

能力上限是三方协同，但默认不滥用三方协同。

## 3. COMSOL 共享会话操作规则

- 保持一个 GUI client + 一条 Codex 控制链路。
- 不并行启动多个 Python/mph 或 MATLAB LiveLink 客户端同时修改同一 server 模型。
- 结构性修改前必须读取真实 tag，不假设 `comp1`、`geom1`、`cyl1` 等默认标签。
- Python/MATLAB 可修改 server 内存中的模型，但最终保存应由 GUI 执行，除非用户明确授权脚本保存。
- 大批量扫描或长时间求解不应依赖 GUI 交互；应使用 MATLAB、COMSOL batch 或集群流程编排。
- GUI 未立即刷新时，先选中相关节点、重建几何或刷新结果视图。

## 4. 深入研究扩展

COMSOL 深入研究不应停留在建模，后续可纳入：

- 参数化扫描；
- 函数扫描、材料扫描；
- 优化；
- 灵敏度；
- 不确定性量化；
- 降阶模型；
- 代理模型训练；
- 批处理、批处理扫描、集群计算；
- MATLAB/Simulink 外循环控制与数据治理。

这些任务开始前必须先定义：

- 输入变量；
- 输出指标；
- 约束条件；
- 求解器策略；
- 结果导出格式；
- 模型版本与保存策略；
- 验收标准。

## 5. 已发现的操作风险

- MATLAB 默认路径中未自动包含 COMSOL LiveLink `mli` 目录；使用前需要 `addpath('D:\COMSOL63\Multiphysics\mli')`。
- COMSOL server 可被另一个客户端占用；同一时刻不要并发启动多个 bridge 脚本。
- `.mph` 是结构化/二进制模型文件，不按文本编辑。
- 对真实项目，不应在未确认模型标签、边界编号和命名选择的情况下批量改物理场。
- 专利或报告中，仿真结果必须标注为仿真，不得写成实验事实。

## 6. 建议纳入记忆的内容

建议纳入全局记忆：

- 三条全局路线：Codex -> MATLAB/Simulink、Codex -> COMSOL、Codex -> MATLAB/Simulink -> COMSOL。
- 路线选择原则：先判断 MATLAB/Simulink 是否足够，再升级到 COMSOL 或三方协同。
- COMSOL 共享会话默认端口与规则：`2036`、GUI 连接 server 打开模型、Codex 通过 API 修改同一 server 内存模型、GUI 检查和保存。
- MATLAB LiveLink 使用前需添加 `D:\COMSOL63\Multiphysics\mli`。
- 避免多个 bridge 客户端并发修改同一 COMSOL server。

## 7. 建议写入 AGENTS.md 的内容

建议写入简短规则，不把所有细节塞进 AGENTS：

```md
COMSOL、MATLAB/Simulink 与 Codex 协同仿真默认按场景选路：

1. 算法、控制、数据处理、系统级仿真优先走 Codex -> MATLAB/Simulink。
2. 高保真几何、多物理场、边界和局部场分布建模走 Codex -> COMSOL。
3. 需要物理场模型与算法、控制、优化、扫描、降阶或代理模型耦合时，走 Codex -> MATLAB/Simulink -> COMSOL。
4. COMSOL 交互式建模默认采用共享 server 会话：用户用 GUI 连接 `2036` 并打开模型，Codex 通过 Python/mph 或 MATLAB LiveLink 操作同一 server 内存模型，GUI 负责检查和最终保存。
5. 结构性修改前必须读取真实模型标签和选择集；避免多个 bridge 客户端并发修改同一 COMSOL server。
```

