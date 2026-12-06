# ROV Compass v1.2.1 Beta

**[打开网页 / Open the web app](https://havxiaobing.github.io/rov-compass-demo/)** · [反馈 / Feedback](https://github.com/havxiaobing/ROV-COMPASS-demo/issues)

## 简体中文

ROV Compass 将机体建模、静态配平、推进器布局和六自由度运动仿真放在同一个浏览器工作台中。首轮 Beta 可从四推、六推、八推合成示例开始。

- 工程／运行 JSON 与视觉 GLB 分开导入。支持 50 MiB 以内自含静态三角网格。几何窗口可移动和缩放，并可预览 CAD 参考原点。
- 机体建模区分模型最高点距水面与重心的世界 Z。可直接编辑 CG／CB 坐标，查看无推力平衡和主动正浮配平。
- 推进器布局支持 CAD 平面对称、全局推力界限和推进器显示比例。恒定与阶跃工况能逐台核对目标保持推力。
- 时间历程支持回放、对比、CSV 与运行 JSON 导出。

从 Assets 下载 `ROV-COMPASS.html`，在支持 WebGL 2 的桌面浏览器中打开。核对 `SHA256SUMS.txt` 时，Windows 可用 `Get-FileHash .\ROV-COMPASS.html -Algorithm SHA256`，Linux 可用 `sha256sum -c SHA256SUMS.txt`。

界面为简体中文。内置动力学参数是合成值，实艇幅值需以测量标定。出水后仍沿用全浸没方程。尾流、系缆、碰撞与活动机械臂均在本版建模范围之外。

## English

This beta combines vehicle setup, hydrostatic trim, thruster layout and six-degree-of-freedom simulation in one browser workbench. Try the built-in four-, six- or eight-thruster examples.

- Separate project/run JSON and visual GLB imports. Preview the CAD datum and load self-contained static meshes up to 50 MiB.
- Compare vehicle-top clearance and CG elevation. Adjust CG and CB, inspect passive equilibrium and check powered level trim.
- Mirror thrusters across CAD planes and edit common force limits. Inspect per-thruster targets, replay runs and export CSV or run JSON.

Download `ROV-COMPASS.html` from Assets and open it in a desktop WebGL 2 browser. Compare its SHA-256 with `SHA256SUMS.txt` from the same release. The interface is in Simplified Chinese. The examples use synthetic parameters. After a surface breach warning, the solver continues with its fully submerged model.
