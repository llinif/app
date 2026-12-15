# Android 本机姿态与杠铃追踪候选盘点

> 对应票：[#3「盘点 Android 本机姿态与杠铃追踪方案」](https://github.com/llinif/app/issues/3)。调研快照：2026-12-15（Asia/Shanghai）。本文只锁定首版可以进入验证的候选、不可直接迁移的假设与需实测的约束，**不做最终技术选型，不声称已在真机运行或达到任何性能门槛**。

## 1. 结论摘要

- **没有查到一款被审查的现成 Android SDK 直接输出杠铃的度量轨迹、线速度或科学效力。** MediaPipe Pose Landmarker 和 ML Kit Pose Detection 输出的是人体关键点；杠铃/杠片位置需要另接追踪器，或把杠铃端作为独立检测目标。OpenCV 与 ONNX Runtime 是执行/计算机视觉工具，不是已附带的杠铃模型。
- **Android 上证据最完整的现成姿态组件是 MediaPipe Pose Landmarker（SDK 与源码可核，模型资产须逐件核许可）和 ML Kit Pose Detection（在设备端的专有 SDK，不是开源代码）。** 两者都能处理相机帧，也都只解决身体关键点这一段。
- **查到的 5 个开源/可读杠铃追踪仓库均是 Python 桌面实现或库：** 绿色标记、颜色标记、ArUco 标记，以及杠片分割/端点检测或轮廓基线。它们是有来源的算法与数据字段参考，不是已验证的 Android 依赖。
- **首版验证应分成两类候选：**（A）Android 原生姿态 SDK；(B) 独立杠铃/杠片/标记追踪链路，可评估经典 OpenCV 追踪器，或为 ONNX Runtime 找到一个许可、算子与权重都明确的模型。该分组只是验证入口，不是产品排序或拍板。
- **“离线”与“开源”必须拆开核。** ML Kit 输入/输出在本机处理，但官方条款允许其联系服务器并发送使用指标；MediaPipe 官方 issue 的遥测答复只明确针对 Web SDK，不能外推到 Android；ONNX Runtime 的 Android 构建文档明确有可开启的遥测及网络权限。模型资产与第三方依赖也各自有许可条件，不能只看 SDK 仓库根 LICENSE。

### 证据等级与读法

| 等级 | 本笔记的用法 |
|---|---|
| A：实现/法律原文 | 官方仓库实际源码、LICENSE、Maven 元数据、官方 issue 答复。用于字段、API、随附许可和版本事实。仍以此快照为限。 |
| B：官方说明或发布元数据 | 官方 Android 指南、release 标签、仓库许可标识。用于平台支持、模式、声明性能；声明性能不是本团队实测。 |
| C：候选作者自述/演示 | README 描述的能力、示例字段、个人项目路线。证明作者实现了什么，**不证明测量准确、可靠、达到实时或已在 Android 运行**。 |
| U：未知/未验证 | 未读到全文、未找到模型或第三方依赖许可、未实测。不得把未知补成允许或达标。 |

注：GitHub API 的 `pushed_at`、`updated_at` 可含非默认分支或元数据变化；“源码快照”取默认分支最近提交日期，仅描述当时状态，不推断未来维护。

## 2. Android 可用的人体姿态候选

| 候选 | Android 落点 | 输出是否支持杠铃轨迹/速度 | 硬件/运行模式 | 离线与许可 | 本票判断 |
|---|---|---|---|---|---|
| MediaPipe Pose Landmarker | [Android 官方指南](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker/android.md.txt)、`com.google.mediapipe:tasks-vision`，要求 `minSdk = 28` | 只输出 33 个人体点，可含肩、髋、膝、踝等；2D 归一化坐标 + 以髋中点为原点的 3D 米坐标；不含杠。需额外追踪器 | `LIVE_STREAM` 结果异步回调；`VIDEO` 同步；官方任务给出 CPU/GPU delegate，Java 枚举还含 NPU，但特定版本/设备的 Pose NPU 可用性未核 | 模型可存 app assets；源码 Apache-2.0；模型资产单独核，遥测边界未完全确定 | **可进入 Android 姿态验证**；只解决身体关键点，须配独立杠铃追踪与许可清单 |
| ML Kit Pose Detection | [官方 Android 指南](https://developers.google.cn/ml-kit/vision/pose-detection/android.md.txt)，`pose-detection` / `pose-detection-accurate`，要求 Android API 23+ | 33 个人体关键点 + `InFrameLikelihood`；Z 是相对髋部的实验量，不是真 3D；不含杠 | `STREAM_MODE` 默认跟踪最显著单人；CPU/CPU_GPU 偏好，自动回退 CPU；需要人脸以检测姿态 | 静态打包在 app；输入/输出端上处理，但条款允许收更新/指标；专有 ToS，非开源库 | **可进入 Android 姿态验证，但“开源 App”许可目标需单独决策**；同样缺杠铃追踪 |

### 2.1 MediaPipe Pose Landmarker

- **已确认的字段与执行模式。** [Android 官方指南（实际读取官方 `developers.google.cn` 镜像）](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker/android.md.txt) 的 “Create the task / Run the task / Handle and display results” 给出 `detect()`、`detectForVideo()`、`detectAsync()`：实时相机用 `LIVE_STREAM` 并通过 result listener 收结果；视频或实时流必须给输入帧时间戳；`VIDEO` 阻塞调用线程，相机流应放到单独线程、用 `detectAsync` 不阻塞调用线程。[官方输出指南](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker.md.txt) 定义：`landmarks.x/y` 按图像宽高归一化到 0..1，`z` 以髋中点为原点，数值越小越近，量级大致同 `x`；`worldLandmarks` 的 `x/y/z` 是以髋中点为原点的米单位三维点；含 `visibility/presence`，可选分割 mask。这是**人体局部坐标系**，不能当成相机外参、杠铃深度或已验证的杠铃位移。
- **源码交叉核验。** `v1.4.0` 的 [`PoseLandmarkerResult.java`](https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/java/com/google/mediapipe/tasks/vision/poselandmarker/PoseLandmarkerResult.java) 暴露 `landmarks()`、`worldLandmarks()`、`segmentationMasks()`、`timestampMs()`；[`PoseLandmarker.java`](https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/java/com/google/mediapipe/tasks/vision/poselandmarker/PoseLandmarker.java) 有 `detectAsync(MPImage image, long timestampMs)` 且 live stream 启用 flow limiting。可见点/世界点都只含人体点，不存在杠片坐标字段。
- **硬件。** [`Delegate.java`](https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/java/com/google/mediapipe/tasks/core/Delegate.java) 枚举确有 `CPU, GPU, NPU`；[`BaseOptions.java`](https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/java/com/google/mediapipe/tasks/core/BaseOptions.java) 注释默认 `Delegate.CPU`。只证明 API 入点存在，**没有**核到 Pose Landmarker 在所有 Android 芯片上可成功使用 GPU/NPU，也没有吞吐数字。 [`setup_android`](https://developers.google.cn/edge/mediapipe/solutions/setup_android.md.txt) 要求 `minSdk = 28`。官方 Android 示例指向物理设备相机；模拟器只适用于不依赖物理相机/GPU delegate 的任务。
- **模型与离线边界。** Android 指南把 `.task` 模型放进 `src/main/assets` 并 `setModelAssetPath`，说明模型可以随包本地推理；指南的 Gradle 示例是 `latest.release`，不能作为可复现版本钉扎。输出指南列出 lite/full/heavy 的 detector 输入 224×224×3、landmarker 256×256×3、float16；准确率、鲁棒性需另读对应模型卡并真机验证。**未核 Android `tasks-vision` 在无网络时的全部出站行为**。
- **许可分层。** [`google-ai-edge/mediapipe/LICENSE`](https://raw.githubusercontent.com/google-ai-edge/mediapipe/master/LICENSE) 原文是 Apache License 2.0，仓库 API `LICENSE` 标识也一致。官方 [`issue #6306`](https://github.com/google-ai-edge/mediapipe/issues/6306) 中 `schmidt-sebastian` 在 2026-06-10 的回复明确：`pose_landmarker_full/float16/1/pose_landmarker_full.task` 是 Apache 2；同条答复说“当前 Web SDK 不含遥测”，但团队计划收集聚合性能/使用数据且暂不计划 opt-out，可阻断出站请求。该答复是 **Web SDK + 该 Full 模型**的语境，不能推出 Android 全部 `.task`、全部版本或闭源模型的条款相同。其他 lite/heavy/新版资产要逐个锁版本、取模型卡/随附许可并保留 NOTICE。Apache-2.0 的权利义务以原文为准，需保留所需声明；本笔记不是法律意见。
- **维护与版本快照。** GitHub 最新发布 [MediaPipe 1.4.0](https://github.com/google-ai-edge/mediapipe/releases/tag/v1.4.0)，发布日期 `2026-12-11T22:40:42Z`，tag `v1.4.0` 指向 commit `9b967e069fed177599ddf5394df198c59215a155`。[Google Maven `tasks-vision/maven-metadata.xml`](https://dl.google.com/dl/android/maven2/com/google/mediapipe/tasks-vision/maven-metadata.xml) 已列到 `1.4.0`（元数据更新时间戳 `20261215012018`，不等于发布日）；默认分支 master 在快照日有提交 `882724e783b3f00a0616b39bd01dce56c021813d`。活跃只能说明当下有发布，不保证 API 稳定或兼容全部设备。

### 2.2 ML Kit Pose Detection

- **模式和输入。** [Android 官方指南](https://developers.google.cn/ml-kit/vision/pose-detection/android.md.txt) 顶部明确：API 为 beta，无 SLA/弃用政策，更新可能破坏向后兼容。`pose-detection`（base）和 `pose-detection-accurate` 都是静态打包；官方表中 app 体积影响约 **10.1 MB / 13.3 MB**，Pixel 3XL 上约 **30 FPS / 准确版 CPU ~23 FPS、GPU ~30 FPS**。这些是官方发布的机型/配置声明，**非本项目基准，也不代表中端 Android 在功耗限制下的持续表现**。指南建议输入至少 480×360 像素；通过 `InputImage.fromMediaImage(mediaImage, rotationDegrees)` 可接 CameraX `ImageAnalysis.Analyzer`。
- **输出定义。** [官方 Pose detection 总览（实际读取 CN 镜像）](https://developers.google.cn/ml-kit/vision/pose-detection.md.txt) “Key capabilities / Z Coordinate” 说明：33 个全身骨骼点，含脸/手/脚；仅检测一人，多人时选最高置信度者；每点 `InFrameLikelihood` 0..1；**Z 是实验值，单位标作 image pixels，不是真 3D**，轴穿过髋部中心，负值朝相机。人脸必须出现才能检测姿态；全身可见效果最好，未识别的部分点可能落在画面外。固定侧视时头/四肢被架或杠片遮挡、仅露出局部、皮肤与衣物对比度都是待测风险。**不应把 Z 当可靠前后位移或把 InFrameLikelihood 当关节点毫米精度。**
- **Android 硬件配置。** 同 Android 指南 “Hardware config”：配置有 `CPU`、`CPU_GPU`，`setPreferredHardwareConfigs` 选偏好，ML Kit 会按可用性、稳定性、正确性、延迟选择；都不可用时回退 CPU。检查/准备加速非阻塞，所以**第一次运行很可能仍走 CPU**，不能拿冷启动一次当 GPU 成功。官方文档未承诺把 Pose Detection 委托到 NPU；“有 NPU 硬件”不能推出本 SDK 使用它。
- **离线与条款。** [ML Kit Terms & Privacy（官方 CN 镜像，页面标注 Last modified: May 14, 2025）](https://developers.google.cn/ml-kit/terms.md.txt) 说明：ML Kit API 在设备上运行；输入（图像、视频、文字）与输出不在 Google 服务器处理/发送；**但** API 可不时联系 Google 获取 bug 修复、更新模型、硬件加速兼容信息，还发送 API 性能和利用指标，App 有责任按法律向用户告知处理指标。因此“主推理可离线运行”与“完全不出站/默认零遥测”是不同结论；实际首版需做断网与网络观测，产品披露以最新条款复核。该条款不是 Apache/MIT 开源许可，且条款禁止反向工程/提取相关软件（适用法律禁止的除外）。商业使用/再分发限制未在本次读完所有适用条款，不标注为无限制；非开源是已核事实。
- **可核验版本。** Android 指南和官方 quickstart 的依赖写到 `com.google.mlkit:pose-detection(-accurate):18.0.0-beta5`；[Google Maven base 元数据](https://dl.google.com/dl/android/maven2/com/google/mlkit/pose-detection/maven-metadata.xml) 与 [accurate 元数据](https://dl.google.com/dl/android/maven2/com/google/mlkit/pose-detection-accurate/maven-metadata.xml) 的最新版也都是 `18.0.0-beta5`，`lastUpdated` 为 `20240807012204`。这只是当时索引状态；beta 元数据较早不能单独推出项目已停止维护。

## 3. 杠铃/杠片与追踪组件候选

以下仓库用 GitHub API 和原始 README/LICENSE 核对。**未安装/编译，未跑视频；仓库演示图/示例 DataFrame 不构成本项目精度证据。** 版本取默认分支最新 commit 日期（UTC）。

| 候选与证据 | 平台与输入 | 实际输出/追踪机制 | 许可原文结论 | 源码快照 | 能否直接进入 Android 首版 |
|---|---|---|---|---|---|
| [kostecky/VBT-Barbell-Tracker](https://github.com/kostecky/VBT-Barbell-Tracker) A/C | README 要 Python 3.7、webcam 或 RTSP IP camera、亮绿色标记；Webcam/视频/RTSP 脚本，非 Android | 检测涂在杠端的纯色区域，用实测杠端圆直径得 px/mm 标尺；输出次数、向心平均速度、cutoff velocity、位移与判定反馈 | 实际 [LICENSE](https://raw.githubusercontent.com/kostecky/VBT-Barbell-Tracker/master/LICENSE) 为 CC0 1.0 Universal；仅仓库权利层，第三方依赖未核全 | `master` 最近提交 `7c355235b1a5dd5b7c6b8e9e243f7bad3c6fdca8`，2020-03-24 | **否，直接不可用为 Android 库**；可作标记+标尺 POC 参考，需重写/封装并独立验许可与精度 |
| [tlancon/barbellcv](https://github.com/tlancon/barbellcv) A/C | README 要 laptop、webcam、Python `main.pyw`；特别提 Windows 10 解码器 | 用户交互选高对比度杠上标记并跟踪颜色，供 VBT 录入；README 没给足够字段/完整算法细节以证明可直接接杠铃路径 | 默认分支树无 LICENSE/COPYING，[GitHub 元数据](https://api.github.com/repos/tlancon/barbellcv) `license: null`；**未找到授权，视为不明，不重分发** | `master` `7ffcd8853a3dbfb8da2b1993f63d844d3279cd2a`，2021-06-02 | **否**；作者亦声明结果在验证前需保留怀疑 |
| [cluffa/BarTracking](https://github.com/cluffa/BarTracking) A/C | WIP Python 包；树内是约 2–5M 参数 CNN 的 ONNX 权重与 Python，无 Android 代码 | 320×320×3 输入输出分割 mask；拟合最大内外杠片椭圆，平均两侧；假定杠片 450 mm 得米尺度，位置用样条，速度/加速度由样条导数并过滤 | 默认分支树无 LICENSE/COPYING，[GitHub 元数据](https://api.github.com/repos/cluffa/BarTracking) `license: null`；权重来自何模型、训练数据/权重许可未核，**不重分发** | `main` `cd415ca757fbef682943885333b65676ec2ee006`，2022-09-19 | **否**；作者标注模型偏差、主要对竞赛视频有效；仅作 plates→ellipse→path 思路参考 |
| [NeythonLecStreitz/BarbellTrackingCode](https://github.com/NeythonLecStreitz/BarbellTrackingCode) A/C | README 是桌面 Raise The Bar，面向后蹲，Python + PySimpleGUI/Dash/Plotly，预录或 webcam | OpenCV ArUco 标记；丢失时用光流；输出平均向心速度、峰值速度、位移、杠路径；界面在起举/结束按键划定一组 | 默认分支树无 LICENSE/COPYING，[GitHub 元数据](https://api.github.com/repos/NeythonLecStreitz/BarbellTrackingCode) `license: null`；OpenCV/PySimpleGUI 等条款未核，**不重分发** | `main` `dcf717db235354134044fbd32c16867100a05800`，2023-05-11 | **否**；只有思路/演示，桌面 UI 与无 LICENSE 阻断直接复用 |
| [jgs/barpath-ai](https://github.com/jgs/barpath-ai) A/C | README 要 Python 3.10+、Streamlit、OpenCV；处理上传视频；默认 OpenCV 轮廓基线，可选自备 YOLOv8 权重 | 检出→质心跟踪/平滑→次数、位移、速度；README 明示速度仍是 **pixels/s**；米/s 标定、杠片直径标定在未来路线 | 实际 [LICENSE](https://raw.githubusercontent.com/jgs/barpath-ai/main/LICENSE) 为 MIT（版权行 2026 BarPath AI contributors）；[requirements.txt](https://raw.githubusercontent.com/jgs/barpath-ai/main/requirements.txt) 有 `ultralytics>=8.2.0` 等，**第三方与自备权重许可未审，不随 MIT 自动授权** | `main` `717403de343a6102628f09ece3d16d83e10510b5`，2026-05-15 | **否，不能直接装为 Android 库**；MIT 源码可作参考，但仅像素速度、需要桌面重写/标定/独立验依赖 |

### 3.1 对光学杠铃代码的精确读法

- **绿色标记 POC 的能力边界。** [README](https://raw.githubusercontent.com/kostecky/VBT-Barbell-Tracker/master/README.md) 说明作者试过多类跟踪与 CNN，报告训练/部署开销高、CPU 设备太慢，于是选颜色/形状区分；颜色/杠端直径测量是显式前置条件。它报告的 `0.5–0.75 m/s` 与 `20% velocity cutoff` 是该 demo 的业务反馈规则，本票不把它们采为医学、训练处方或质量门槛。CC0 原文豁免版权及相关权利到最大允许范围，但不放弃商标/专利，也不替第三方依赖提供许可；Android 上的帧捕获、渲染、机型速度仍需新建。
- **杠片椭圆候选的假设。** [README](https://raw.githubusercontent.com/cluffa/BarTracking/main/README.md) 明示“Models Are Very Biased / Only Works Well With Competition Videos”，模型输出是像素 mask，不是三维杠位置；450 mm 是此仓库的尺度假设，不能当成所有训练杠片的已验证事实。README 的示例 DataFrame 列包括 `t, x_in, x_out, y_in, y_out, height_in/out, width_in/out, x, y, vx, vy, ax, ay`，可启发**派生字段**，不是 API 与许可。仓库树含 `BarTracking/model_info.json` 和多份 `*.onnx`，但无完整训练证据/权重卡；ONNX 格式不是许可。
- **ArUco 候选的标尺与速度。** [README](https://raw.githubusercontent.com/NeythonLecStreitz/BarbellTrackingCode/main/README.md) 描述 ArUco 定位，丢失时用光流，用标记像素周长/物理周长转换位移，README 自述由标记位移与 FPS 计算 mm/s；属于作者算法自述，不是对任意视频的精度保证。其桌面 UI、记录流程和示例 squat 视频是参考，不是 Android 库或基准。
- **BarPath AI 的输出不能拔高。** [README](https://raw.githubusercontent.com/jgs/barpath-ai/main/README.md) 的 “What It Does / YOLOv8 Weights / Roadmap” 同时说：可估 basic bar velocity in pixels per second；换成自定义 YOLO 需要用户提供/训练权重；米/s 标定、杠片直径标定、CSV 帧级导出在 roadmap。因此它现成只帮助验证“像素轨迹→平滑→显示”的桌面原型，不足以证明米制速度；MIT 只覆盖该作品，不代替依赖/权重审查。
- **未取得授权时的动作。** tlancon/barbellcv、cluffa/BarTracking、NeythonLecStreitz/BarbellTrackingCode 的默认树未找到 LICENSE/COPYING（且 GitHub 许可元数据为空）。公开可读≠获准复制、改作或再分发；本票不选定、不搬运其代码/权重。需要作者明确许可或不复用；kostecky 与 jgs 也要核依赖、模型、数据/肖像来源，不能把仓库根许可外推。

### 3.2 OpenCV：可复用底层追踪工具，不是杠铃模型

- [OpenCV 官方仓库](https://github.com/opencv/opencv) 库代码 [LICENSE](https://raw.githubusercontent.com/opencv/opencv/5.x/LICENSE) 原文为 Apache License 2.0；[最新 release 5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) 发布 `2026-11-06T09:58:19Z`；`5.x` 快照提交 `96c6e045db12e19df5d92cac33de7bee18a17667`（2026-12-14）。源码树 [`platforms/android`](https://api.github.com/repos/opencv/opencv/contents/platforms/android) 有 `README.android`、`build_aar.sh`、`build_java_shared_aar.py` 等 Android 构建入口。故 Android 上使用 OpenCV 有源码依据，不是从 Python wheel 推断。
- 它提供基础算法与原生构建，**不自带本任务的杠铃权重、训练数据、像素到米的相机标定或精度保证**。候选 README 使用 OpenCV 仅支持作者选择；OpenCV 的 Android AAR 具体打包内容、模块、优化后端及随附第三方 NOTICE 要在锁定版本时审查。ML Kit/MediaPipe 的输入预处理与追踪结果若需接经典检测器，中间帧格式/旋转/裁剪和对齐都属真机验证项。

### 3.3 ONNX Runtime Mobile：可执行容器，不是已找到的可用杠铃模型

- [onnxruntime 官方仓库](https://github.com/microsoft/onnxruntime) [LICENSE](https://raw.githubusercontent.com/microsoft/onnxruntime/main/LICENSE) 原文是 MIT（Microsoft Corporation）；[release v1.32.0](https://github.com/microsoft/onnxruntime/releases/tag/v1.32.0) 发布 `2026-11-13T09:36:22Z`；快照 `main` `c6246017710048deef8fa411959b293376ff2af5`（2026-12-15）。
- [`java/README.md` at v1.32.0](https://raw.githubusercontent.com/microsoft/onnxruntime/v1.32.0/java/README.md) 明确 Java API 通过 JNI 调用 native runtime，Android 包是 AAR；其 “Android Telemetry Permissions” 说明启用遥测时 AAR manifest 声明 `INTERNET` 和 `ACCESS_NETWORK_STATE`，manifest merge 会带入消费 App，若不应请求网络需以不启用 telemetry 方式构建。[`java/build-android.gradle` at v1.32.0](https://raw.githubusercontent.com/microsoft/onnxruntime/v1.32.0/java/build-android.gradle) 也显示 `com.android.library`、AAR 与 QNN 变体描述。因此可成立“本机 Android 推理运行时”候选；**不能默认某个预编译 AAR 已零网络，或任意厂商 GPU/NPU 可用**。
- [`OrtProvider.java` at v1.32.0 的枚举原文](https://github.com/microsoft/onnxruntime/blob/v1.32.0/java/src/main/java/ai/onnxruntime/OrtProvider.java) 列有 `CPU`, `NNAPI`, `XNNPACK`, `QNN` 等并有相应注释；这仅是 Java API 暴露的 provider 名，未证明选定 ORT 版本/ABI/AAR 含哪些包、某个算子在某个 EP 上支持或能执行。**GPU** 方面本票未落地一手证据证明所有 Android 可走通用 GPU EP，不能从设备有 GPU 推出；QNN 的具体 SoC/Hexagon 支持与是否包含在普通 AAR 也要设备/包核对。
- NNAPI 的当前维护状态需另核：官方 `developer.android.com/ndk/guides/neuralnetworks/migration-guide` 的搜索索引摘要指出 NNAPI 在 Android 15 被弃用，但本次直接读取该域全文超时；该结论在本票只作**需优先复核的风险线索**，不作为定论。即便 Provider 名存在，也不建议未经设备测试把它视作跨 Android 稳定 NPU 路径。
- **许可链：** MIT 覆盖 ORT 运行时代码，不覆盖我们另行取得的姿态/杠片模型、训练数据或第三方算子/加速库。必须将候选模型文件、预/后处理、模型卡、权重许可、所需算子 EP 与再分发条款一起过审。本票未锁定一款同时满足 Android 离线、可商用、许可清晰的 ONNX 杠铃模型，故只能在有可合法用模型后进入端到端真机验证，**目前不是端到端方案**。

## 4. 从候选信号到可验证的杠铃指标

| 目标字段 | 现成组件能给什么 | 还缺什么（设计含义/待验证） |
|---|---|---|
| 杠铃/杠片像素 `(x,y,t)` | 人体姿态给肩/髋/膝/踝；不能代替杠端坐标。自建/自备检测器或经典标记追踪器才给杠端/杠片像素中心 | 固定侧视、杠片遮挡、快速下沉/上升运动模糊、颜色/CV 曝光、标记需贴杠改变准备流程；跟踪丢失或切换到别的高对比区域时怎样记质量标记 |
| 米制杠铃轨迹 | 若相机标定与杠片/标记几何已知，可由像素换算位移；候选里分别用实涂杠色圆直径、接触印迹/杠片直径、ArUco 周长等示例 | 标尺常数需要实物测量；透视、镜头畸变、杠片中心与杠轴差异、杠片旋转/倾斜造成偏置；MediaPipe `worldLandmarks` 并不能给杠片标尺。3D 前后位移从单目侧视不可直接得 |
| 速度/加速度 | 可由位置时间序列差分/平滑得到；候选有像素/s、样条导数或 mm/s 自述 | 时间戳抖动/丢帧/平滑滞后影响导数；不能把姿态点速度或像素/s直接报 m/s。科学效力不等于显示流畅，需另用可靠参照与实际视频验证；本票不设未经来源的门槛 |
| 动作阶段与重复 | 可从杠位置极值/速度符号划分；作者代码有手动起止或阈值检测 | 起杠/走位、锁定、下沉与向心边界，组末停顿和抖动；哪些点能归入有效向心段、如何标记低置信度/人工修正应另立测量契约 |

**建议的首批验证入口（不是最终选型）：**先把 MediaPipe、ML Kit 作为身体关键点分支；杠铃端并行验证至少一条**需要标记/受控环境**的经典 CV 路径与一条**无特殊标记**的杠片检测路径。后者只有在找到获准使用的 Android 模型与权重后才算可进入实测；否则保留为探索项。不要先把桌面仓库的准确度、帧率、许可证或 UI 当成 Android 现成能力。

## 5. “实时显示曲线”需要的最小可测日志

下面是**待实现/待采集的度量方案**，没有已测得值，也没有猜测的达标阈值。共同要求：用同一次测试的单调时钟与事件 `frame_seq` 关联采集、提交、结果、渲染；保留分布/分位数与最差尾部，不只报平均 FPS；同时记冷启动与稳态、不同加速器、不同设备状态。

| 维度 | 最小字段/度量法 | 证据能说明什么、不能说明什么 | 一手 API/文档依据 |
|---|---|---|---|
| 可复现实验上下文 | 机型/SoC/CPU/GPU/厂商、Android API/ABI、热与省电模式、App build、模型文件名+哈希/版本、delegate/provider、相机分辨率/指定帧率/方向、环境照明、有无充电/其他负载 | 让不同机型不混成一个“实时”；仅记录字段不是性能数字 | MediaPipe `PoseLandmarker`/ML Kit 文档对 delegate/模型/InputImage 的要求；Android 性能门测试应可复现 |
| 输入与结果速率 | 每帧 `t_capture_submit`、processor 入队、`t_result_callback`、状态（成功/空姿态/低置信度/丢帧/取消）；对窗口计算到达采集帧率、实际处理完成率与结果 FPS、处理数、最长间隔；另记丢帧事件与队列积压 | 配置 30fps 不等于推理吞吐或用户看到 30Hz 曲线；只测 callback FPS 会漏掉端到端延迟与无效输出 | [MediaPipe Android 指南](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker/android.md.txt) 用 `SystemClock.uptimeMillis()` 作为 `detectAsync` 时间戳；[ML Kit 总览](https://developers.google.cn/ml-kit/vision/pose-detection.md.txt) 明说两 SDK 精度/速率取舍 |
| 端到端延迟 | 若可在同一时钟安全关联相机帧时间，`T_result - T_capture`；若不可，至少 `T_result_callback - T_submit` 作为**任务延迟**并明确范围。再记 `T_ui_sample_enqueue - T_result`、`T_drawn - T_ui_sample_enqueue`；输出 p50/p95/p99 与最大值、分布/直方图，并标识冷启动/加速器就绪前样本 | 任务延迟低估采集/相机缓冲/队列等待；曲线视觉延迟 ≠ 检测 FPS；界面/数据线程阻塞需单列 | 字段定义是本票方案；官方 [Macrobenchmark `FrameTimingMetric`](https://developer.android.com/reference/androidx/benchmark/macro/FrameTimingMetric) 用帧产出计时（索引摘要列 `frameOverrunMs` 等，直接页全文未落地）；若相机帧用独立硬件时基，先按 Camera2/CameraX 官方文档核到与 `uptimeMillis()` 的映射，不混用时钟。本票未把该映射实测落地 |
| CPU 时间/占用 | 分阶段（预处理、推理、追踪/滤波、UI）记线程 CPU 时间差；用 [`Debug.threadCpuTimeNanos()`](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/Debug.java)（AOSP 镜像实际源码）等单调计数器差值/墙钟区间；若用进程累计 CPU 时间，[`Process.getElapsedCpuTime()`](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/Process.java) 返回毫秒；说明多核累计与归一方式 | 累计线程 CPU 时间不包含 GPU/NPU 工作，也不自动等于整机 CPU％或功耗；CPU 时间高/低不直接判科学准确 | AOSP 镜像源码，字段/语义；[ORT Java README](https://raw.githubusercontent.com/microsoft/onnxruntime/v1.32.0/java/README.md) 的 acceleration 分层：GPU/NPU 执行不完全呈现在 CPU 上 |
| 内存/分配压力 | 记录初始化前、模型加载后、连续组间会话与停止后内存；至少用 [`Debug.MemoryInfo.getTotalPss()`](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/Debug.java) 取总 PSS（源码注释：kB，由 dalvik/native/other/swapped-out 汇总）；可选记录 native/model buffer 变化与 GC/分配日志。离散采样的峰值与斜率 | PSS kB 是 App 进程内存视角，不是 GPU 纹理/NPU 固件/整机内存的全部；仅看 Java heap 会漏 native 模型/帧缓冲 | AOSP 镜像 `Debug.java` 的 `MemoryInfo.getTotalPss()`；没有自定 MB 阈值或哪台机器足够 |
| 热稳定性 | 时间轴上周期采样 [`PowerManager.getCurrentThermalStatus()`](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/PowerManager.java)；源码常量从 `THERMAL_STATUS_NONE` 到 `LIGHT/MODERATE/SEVERE/CRITICAL/EMERGENCY/SHUTDOWN`；需要更细可同时读 `getThermalHeadroom()`；与输入 FPS、尾部延迟、CPU 时间一起看随时间趋势 | 热状态是平台聚合，不是芯片温度计；没有进入严重状态不能推出性能不降。持续性能稳定性应通过多组/长时程重复压力下的吞吐和延迟漂移判断，具体时长/下降幅度需实测与产品另定 | AOSP 镜像 `PowerManager.java` 实际源码；厂商热策略差异待真机测 |
| 曲线有效性与算法质量标记 | 每结果：tracker/模型版本、是否找到目标、关键点或检测置信度、丢失/重获/身份冲突、平滑窗口、采样间隔；另记 reps 误检/漏检、标记遮挡、阶段边界；派生指标默认只落数值与质量标记，不默认保存原视频/原始帧 | 高帧率但误把架/衣物当杠端，曲线仍流畅却不可用；这是验证曲线测量有效性的最低观测，不是仅性能 | ML Kit `InFrameLikelihood`/partial points、MediaPipe `visibility/presence`；tracker 作者自述丢失时用光流等回退，不能把回退视为恢复真实轨迹的保证；隐私默认来自用户约束 |

以下**度量定义是本笔记提出的工程方案，不是官方 Android 规定或性能通过线**。

- **最小事件记录（仅测试构建/用户同意导出的数字日志）：** `test_id, device_id_hash, epoch_mono, frame_seq, t_camera_submit, t_infer_submit, t_result, t_ui_received, t_drawn, delegate_or_provider, input_w, input_h, requested_camera_fps, result_state, confidence_or_validity, marker_lost_count, frame_cpu_time_delta_ns, pss_total_kb, thermal_status`。温/内存等慢变量按低频心跳采样并带时间戳，不必每帧存满；正式日志应去掉帧像素/可识别人体数据。演示曲线要求不同 UI 实现，日志字段是否可获得要在原型中实测；无可靠相机时间戳时诚实地只报任务延迟与 UI 延迟，别假装捕获到结果的全延迟。
- **测试设计（待执行）：**在每个目标机型的冷启动与热启动、CPU/可用 GPU 或 NPU、断网与联网、充电/电量限制分别跑预热后连续多组后蹲；测试时长跨过短组与较长训练段，重复足够多观察热漂移和异常尾部；同时用同一片段离线回放核对结果一致性和丢帧/时序。端点选择、统计样本数、持续时长、允许阈值应依据后续真实功耗/表现与产品精度契约定，不在这里编数字。

## 6. 后续真机测试风险与未知清单

1. **组件价值与工作量：** MediaPipe/ML Kit 不会替我们生成杠铃轨迹；即使身体关键点实时，杠片/杠端检测失败时仍无可报告速度。必须把姿态、杠铃、同步/标定三层分开验收，不能只测 PoC FPS。
2. **遮挡与视角：** 固定侧视、杠片遮住身体、深蹲底部折叠、黑衣人/深色片与复杂健身房背景、其他人入镜（ML Kit 只选最高置信度单人）。ML Kit 的人脸要求与实验室外貌/故意遮挡的适用性要真机查；关键点与杠片可见性不必相关。
3. **时序与测量有效性：** 输入帧率、端到端延迟、曲线显示延迟分别测；时间戳漂移、掉帧、自动曝光改变、运动模糊、去畸变/标尺/杠片尺寸假设、不同重量/杠片颜色/Side 视角都会影响轨迹与速度。官方 Pixel 3XL FPS 或作者 demo 都不是本研究设备上的实际吞吐/准确性证据，不能充当已验 benchmark。
4. **硬件/后端：** 测试 GPU delegate 真实启用、首次 fallback CPU、内存峰值、着色器/纹理格式与模型算子兼容；NPU 不可从 enum 或厂商宣称推断；ML Kit 官方文档未承诺 Pose NPU；ONNX 的 NNAPI/QNN/XNNPACK 适配要逐机型与算子验证。热节流与省电策略可能使持续曲线掉帧或时间戳不准。
5. **许可与合规：** MediaPipe Full 的官方回复只覆盖 Web 场景提到的具体 Full float16/1；Android SDK/模型库及其他 bundle、OpenCV Android AAR 第三方声明、ORT AAR 所需通知、算子/模型权重、候选依赖（含 BarPath AI requirements）仍需逐项核。三个桌面追踪仓库无 LICENSE；不能为了快把其代码/ONNX 权重粘入 APK。ML Kit 是专有服务条款，若项目保留“全部开源”硬约束，把它候选取舍交回决策者而不是默默接受。
6. **离线与隐私：** “本机推理”不自动“网络零请求”：ML Kit 官方条款有遥测/更新请求，ORT 可构建带遥测 AAR 的网络权限，MediaPipe Android 遥测边界未明确完成核验。需要在原型用空网/抓包/系统网络统计与最新条款确认；默认不留原视频、测试日志默认不带像素/生物特征应是产品约束，质量测试所需带视频数据要单列同意/删除流程。
7. **科学未知：** 本次没有验证任何候选对杠铃速度/路径的准确度、重复动作边界或跨人群泛化。软件可实时显示一条曲线不等于该曲线可支持训练决定。后续应另立验证协议与可靠参照测量（例如经验证的测量设备或受控标定流程），定义误差、丢点容忍、有效段和复现实验；本票不替它写阈值。
8. **本次访问缺口：** Google 开发者主域的若干页面直接读取超时/反爬，已用官方 `developers.google.cn` 镜像读取 Android/ML Kit/MediaPipe 指南与条款原文；官方 `developer.android.com` 的 Macrobenchmark/NNAPI 文档索引可用但全文未落地，对 NNAPI 状态只保留待核。GitHub HTTPS fetch 连接超时，改用已认证 `gh api` 读取远端 `main` SHA、仓库内容与 Git Data API 写入；本票不是穷尽所有模型/服务的市场普查，无真机/训练/APK benchmark。

## 7. 主要来源索引

- 票：[#3 原始问题](https://github.com/llinif/app/issues/3)。
- MediaPipe：[Android 指南](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker/android.md.txt)、[总览/输出/模型](https://developers.google.cn/edge/mediapipe/solutions/vision/pose_landmarker.md.txt)、[Android 配置要求](https://developers.google.cn/edge/mediapipe/solutions/setup_android.md.txt)、[LICENSE](https://raw.githubusercontent.com/google-ai-edge/mediapipe/master/LICENSE)、[v1.4.0 源码](https://github.com/google-ai-edge/mediapipe/tree/v1.4.0/mediapipe/tasks/java/com/google/mediapipe/tasks)、[release](https://github.com/google-ai-edge/mediapipe/releases/tag/v1.4.0)、[模型许可与 Web 遥测答复 #6306](https://github.com/google-ai-edge/mediapipe/issues/6306)。
- ML Kit：[Android 指南](https://developers.google.cn/ml-kit/vision/pose-detection/android.md.txt)、[姿态输出与 Z](https://developers.google.cn/ml-kit/vision/pose-detection.md.txt)、[Terms & Privacy（2025-05-14）](https://developers.google.cn/ml-kit/terms.md.txt)、[Google APIs Terms of Service（2021-11-09）](https://developers.google.cn/terms.md.txt)、[base Maven](https://dl.google.com/dl/android/maven2/com/google/mlkit/pose-detection/maven-metadata.xml)、[accurate Maven](https://dl.google.com/dl/android/maven2/com/google/mlkit/pose-detection-accurate/maven-metadata.xml)。
- 杠铃候选：[VBT-Barbell-Tracker README](https://raw.githubusercontent.com/kostecky/VBT-Barbell-Tracker/master/README.md) / [CC0 LICENSE](https://raw.githubusercontent.com/kostecky/VBT-Barbell-Tracker/master/LICENSE)；[barbellcv README](https://raw.githubusercontent.com/tlancon/barbellcv/master/README.md)；[BarTracking README](https://raw.githubusercontent.com/cluffa/BarTracking/main/README.md)；[Raise The Bar README](https://raw.githubusercontent.com/NeythonLecStreitz/BarbellTrackingCode/main/README.md)；[BarPath AI README](https://raw.githubusercontent.com/jgs/barpath-ai/main/README.md) / [MIT LICENSE](https://raw.githubusercontent.com/jgs/barpath-ai/main/LICENSE) / [requirements](https://raw.githubusercontent.com/jgs/barpath-ai/main/requirements.txt)。后端：[OpenCV LICENSE](https://raw.githubusercontent.com/opencv/opencv/5.x/LICENSE) / [Android 目录](https://github.com/opencv/opencv/tree/5.x/platforms/android) / [release 5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0)；[ONNX Runtime LICENSE](https://raw.githubusercontent.com/microsoft/onnxruntime/main/LICENSE) / [Java v1.32.0 README](https://raw.githubusercontent.com/microsoft/onnxruntime/v1.32.0/java/README.md) / [Android gradle](https://raw.githubusercontent.com/microsoft/onnxruntime/v1.32.0/java/build-android.gradle) / [OrtProvider](https://github.com/microsoft/onnxruntime/blob/v1.32.0/java/src/main/java/ai/onnxruntime/OrtProvider.java) / [release v1.32.0](https://github.com/microsoft/onnxruntime/releases/tag/v1.32.0)。
- Android 度量 API：[AOSP 镜像 PowerManager.java](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/PowerManager.java)、[Process.java](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/Process.java)、[Debug.java](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/master/core/java/android/os/Debug.java)；[Macrobenchmark FrameTimingMetric 官方页（仅索引，全文待复核）](https://developer.android.com/reference/androidx/benchmark/macro/FrameTimingMetric)、[NNAPI 官方迁移指南（仅索引，全文待复核）](https://developer.android.com/ndk/guides/neuralnetworks/migration-guide)。
