# ROV Compass v1.3.0

将已有 ROV 装配放入三维视口，核对重心与浮心，比较推进器布局并观察运动趋势。界面为简体中文，支持浏览器在线使用和断网打开单个 HTML。

**[打开工作台](https://havxiaobing.github.io/rov-compass-demo/)** · **[下载离线版](https://github.com/havxiaobing/rov-compass-demo/releases/download/v1.3.0/ROV-COMPASS.html)** · [操作手册](USER-GUIDE.md) · [本版说明和实测](RELEASE-NOTES.md)

## 先试一次

1. 在「工程库」选六推进器示例。「推进器布局 → 布局对比」保持前向力 20 N。将水平推力线从重心下方 50 mm 移到重心高度，可让这部分纵摇矩从 −1.00 N·m 变为 0。
2. 通过「导入 → 导入三维模型 / STEP」或拖入文件。可选 STEP / STP、STL、GLB、glTF + BIN、OBJ + MTL、3MF 或 PLY。SolidWorks 原生文件请先另存。预览时核对单位、轴向和基准。确认导入默认保留原有物理参数。
3. 按同一构型填写质量、重浮心、排水、惯量和推进器安装位置。查看推力作用线、力臂及关于重心的力矩，再到「运动仿真」单步和运行。内置输入是演示值，定量预测需要实艇标定。

## 本机文件和反馈

模型由浏览器本地处理。大网格存为浏览器工程附件，换机时请一起保管原模型和工程 JSON。小型网格可能内嵌在 JSON 或运行记录中。建议桌面 Edge 或 Chromium 并启用 WebGL 2。

反馈请用合成工程复现，注明浏览器、版本、工作模式、单位及参考点。请勿公开含未发布 CAD 或个人信息的附件。[报告错误](https://github.com/havxiaobing/rov-compass-demo/issues/new?template=bug_report.yml) · [功能建议](https://github.com/havxiaobing/rov-compass-demo/issues/new?template=feature_request.yml)

STEP 功能使用 Open CASCADE Technology 7.6.1 和 occt-import-js 0.0.23。[第三方声明](THIRD-PARTY-NOTICES.txt) · [离线文件、校验值及第三方库源包](https://github.com/havxiaobing/rov-compass-demo/releases/tag/v1.3.0)

ROV Compass is a browser workbench for CAD alignment, thruster layout, hydrostatic trim and low-order six-degree-of-freedom simulation. [English quick start](USER-GUIDE.md#english-quick-start) · [Releases](https://github.com/havxiaobing/rov-compass-demo/releases)
