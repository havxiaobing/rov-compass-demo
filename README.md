# ROV Compass v1.2.1 Beta

ROV Compass 是浏览器端的水下机器人设计工作台，用于比较推进器布局、分析静态配平和运行六自由度仿真。项目提供四推、六推、八推合成示例，界面为简体中文。目标用户包括 ROV 机械、控制与教学团队。

**[打开网页](https://havxiaobing.github.io/rov-compass-demo/)** · **[下载离线版](https://github.com/havxiaobing/ROV-COMPASS-demo/releases/tag/v1.2.1-beta)** · [用户指南](USER-GUIDE.md) · [版本说明](RELEASE-NOTES.md)

## 第一次试用

1. 在「工程库」选「六推进器开放式 ROV」，打开「3 推进器布局」。
2. 在「布局对比」使用 `Fx = 20 N`。A 布局的裸推纵摇矩约为 **−1.00 N·m**，B 布局将水平推力线抬到重心高度，约为 **0.00 N·m**。力矩参考 CG，按机体 FLU 的约定负值表示抬头。
3. 选「4 运动仿真」，运行恒定推力场景，在「时间历程」查看轨迹、推力和姿态。用「保存」将工程留在当前浏览器，用顶栏「导出」建立文件备份。

建议使用支持 WebGL 2 的桌面 Edge 或 Chromium 浏览器。离线版下载后直接打开 `ROV-COMPASS.html`。示例动力学参数为合成值，实艇响应需用测量数据标定。测算范围和文件格式见用户指南。

## Feedback / 反馈

使用内置示例复现，注明版本、浏览器和操作步骤。上传前检查附件是否含自有工程、CAD 或个人数据。[报告 Bug](https://github.com/havxiaobing/ROV-COMPASS-demo/issues/new?template=bug_report.yml) · [提交功能建议](https://github.com/havxiaobing/ROV-COMPASS-demo/issues/new?template=feature_request.yml)

ROV Compass is a browser workbench for ROV thruster layout, hydrostatic trim and six-degree-of-freedom simulation. Start with a built-in four-, six- or eight-thruster example. Use the web app or download the standalone HTML and open it in a desktop WebGL 2 browser. [English quick start](USER-GUIDE.md#english-quick-start)

[发布维护流程](PUBLISHING.md) · [第三方声明](THIRD-PARTY-NOTICES.txt)
