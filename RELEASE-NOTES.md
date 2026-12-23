# ROV Compass v1.3.0 · 模型导入与工程易用性

[在线工作台](https://havxiaobing.github.io/rov-compass-demo/) · [用户指南](https://github.com/havxiaobing/rov-compass-demo/blob/v1.3.0/USER-GUIDE.md) · [下载离线 HTML](https://github.com/havxiaobing/rov-compass-demo/releases/download/v1.3.0/ROV-COMPASS.html)

## 从 SolidWorks 装配到受力分析

导出包含几何的 STEP / STP，拖入工作台，选择曲面精度。先用已知长度和三个标记点核对方向及原点。确认后输入质量、重心、排水体积和浮心，再选择推进器，观察高度变化怎样改变关于重心的纵摇矩。顶部五步引导可随时关闭。

- **模型导入**　新增二进制和 ASCII STL、glTF + BIN、OBJ + MTL、STEP / STP、3MF 和 PLY，保留 GLB。支持拖放、阶段进度、取消、重试和原场景恢复。SLDPRT、SLDASM 需先导出交换格式。
- **装配管理**　预览长宽高、文件单位、±90° 旋转、缩放和对齐点。可切换装配分组及零件显隐、不透明度、原始精度、均衡或性能优先。替换时默认保留现有布局及物理参数。
- **工程反馈**　显示推力作用线、力臂、单台与全部推进器的三向力和关于 CG 的力矩。复用 v1.2.3 的计算核心、坐标约定、示例参数和固定步 RK4。导入外观不会自动决定质量、惯量、重心、排水、浮心或全浸没判据。示例供趋势分析，未进行实艇标定。

## 性能与限制

在 i5-13500H、Iris Xe 集显、约 19.5 GiB 内存、Edge 159、1366 × 768 的离线测试中，五档合成二进制 STL 均可导入。约 100 / 200 / 300 MiB 的首个可交互预览分别用时 1.79 / 3.66 / 6.04 秒。约 100 MiB GLB、103 MiB OBJ 和 3.38 MiB 的 523 件合成 STEP 装配分别为 1.63、7.35 和 8.86 秒。均衡模式下，8 个样本各连续旋转约 3.2 秒，平均约 60 FPS。每档单次测试，未覆盖真实大型 ROV 装配或 12–16 GiB 真机。大模型确认和上传到显卡时仍可能短暂停顿。

一次最多 384 MiB 文件、800 万三角面和 1 万个网格。STEP 预检上限 96 MiB，3MF 包与展开 XML 各限 128 MiB，PLY 限 300 MiB。拓扑、文件结构、内存和浏览器存储配额都会影响能否导入。大装配建议先去掉不必要的螺纹和紧固件，按子装配导出。

## 迁移与隐私

程序在本机处理模型。小型几何可随工程和运行记录导出，分享前请核对内容。**大网格只保存在当前浏览器的工程附件中。** 请把原模型、配套文件和 STEP 精度与导出 JSON 一起留存。迁移后重新选择同一模型即可尝试恢复对齐。旧版工程可导入。若需回退，请保留旧备份，或在副本中恢复内置几何后另行导出。

## 离线版与第三方库

直接下载 `ROV-COMPASS.html`，用桌面 WebGL 2 浏览器打开。用 `SHA256SUMS.txt` 核对下载。HTML 的 SHA-256 为 `f2d8f0330f07aeac4e4e61221d1eb3577c2cfe135f598366dfd2ea99254a80cd`。

STEP 解析使用 Open CASCADE Technology 7.6.1（LGPL 2.1，含 OCCT 例外）和 occt-import-js 0.0.23（LGPL 2.1）。[第三方声明与替换方法](https://havxiaobing.github.io/rov-compass-demo/THIRD-PARTY-NOTICES.txt)和两份对应库源包随版本提供。普通使用只需 HTML。
