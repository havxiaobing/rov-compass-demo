# ROV Compass 用户指南

## 从六推示例开始

| 工作模式 | 操作 | 看什么 |
|---|---|---|
| 1 机体建模 | 打开「工程库」，选择六推模板。设置质量、排水、惯量、水动力与初始水深。用「几何资源」预览外观和 CAD 参考原点。 | 模型最高点距水面，以及重心的世界 Z。 |
| 2 静态配平 | 编辑重心 CG 与浮心 CB，比较无推力平衡姿态。按需试算推进器正浮配平。 | 净浮力、平衡分支、所需推力和可行性。 |
| 3 推进器布局 | 复制布局，调整推进器中心、方向与双向推力界限。用「布局对比」保持目标 `Fx = 20 N`。 | 关于 CG 的纵摇矩、分配残差、饱和、垂向与侧向控制余量。 |
| 4 运动仿真 | 选恒定、阶跃或目标速度／加速度正浮保持工况。运行、暂停或单步，然后打开「时间历程」。 | 位姿、深度、各推进器推力、出水与数值诊断。A/B 对比用同一工况。 |

在视口选中推进器后，用「移动」或「旋转」编辑，也可直接修改属性值。复制布局便于回到基准。推力用 N 或 kgf 显示，几何长度可用 mm 或 m 显示。

## 文件和保存

- `*.rov.json` 保存可编辑工程。通过顶栏「导入」和「导出」交换工程。
- `*.run.json` 保存冻结工程及指令记录。由顶栏导入以复算，在「时间历程」导出。CSV 适用于外部绘图，列名给出坐标和单位。
- 几何入口接受 50 MiB 以内的自含静态三角网格 GLB。内嵌纹理与相机在导入时剥离，物理参数在工作台单独输入。工程／运行 JSON 限额为 80 MiB，两种文件都可能携带导入的几何。
- 「保存」写入当前浏览器来源的 IndexedDB。迁移浏览器、切换站点和离线文件或清除数据前，导出工程 JSON。公开反馈请用内置合成示例。

## 计算口径和范围

工程用 SI。机体 FLU 为前、左、上，世界 ENU 为东、北、上。Hamilton 四元数按 `xyzw` 存储，将机体向量旋到世界。推进器中心相对 CAD 原点，合力矩与运动状态参考 CG。正纵摇矩为低头，水面参考高度为世界 `Z = 0`。

模型采用全浸没刚体、均匀定常来流、重浮力、对角附加质量以及线性与二次阻尼。Worker 用固定步 RK4 积分，默认步长 0.01 s。出现出水提示时，计算继续使用全浸没假设。尾流、系缆、碰撞、电机功耗、执行器瞬态及机械臂运动不在本版模型内。实际艇的定量对比需要同构型的质量、排水、惯量、推力曲线和水动力标定数据。

## English quick start

Open the project library (工程库), select the six-thruster example (六推进器开放式 ROV), and choose thruster layout (推进器布局). Compare layouts A and B at 20 N forward force. The pitching moment about the CG is about −1.00 N·m for A and 0.00 N·m for B. Negative pitch moment is nose-up in body FLU.

Switch to motion simulation (运动仿真), run a constant or step input, then open the time history (时间历程). Export a project for editing, a run JSON for replay, or CSV for plots. Save writes to the current browser’s IndexedDB. For offline use, download and open the standalone HTML in a desktop WebGL 2 browser. The rigid-body model assumes full submersion and a uniform steady current, with diagonal added mass and damping. The built-in parameters are synthetic. [Report feedback](https://github.com/havxiaobing/ROV-COMPASS-demo/issues)
