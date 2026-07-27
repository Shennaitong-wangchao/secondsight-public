# SecondSight Public Archive

![SecondSight Logo](assets/brand/secondsight-logo-v1.png)

SecondSight 是面向道路转角、停车场出口、园区路口和校园道路盲区的双侧视觉碰撞
预警项目。系统通过分别观察盲角两侧，在双方互相不可见时判断其是否正在接近共同
冲突区域，并输出可解释的风险状态。

本仓库是 SecondSight 在 AdventureX 2026 黑客松结束后的**公开归档与项目展示**，
不是持续同步的产品源码仓库。项目已进入闭源商业化演进阶段，后续核心算法、固件、
云端服务、设备配置、测试与产品路线图保存在 Private 主仓库中。

## 项目展示

| Operations Console | Expo Mode |
|---|---|
| ![Operations Console](demo-screenshots/01-operations-danger.png) | ![Expo Mode](demo-screenshots/02-expo-danger.png) |

| Incident Timeline | Safety Receipt |
|---|---|
| ![Incident Timeline](demo-screenshots/03-incident-timeline.png) | ![Safety Receipt](demo-screenshots/04-safety-receipt.png) |

## 黑客松原型能力

- 双摄像头分别观察盲角两侧；
- 目标检测、独立跟踪、ROI、运动方向和启发式 ETA；
- `CLEAR → WATCH → WARNING → DANGER` 四级风险状态；
- 屏幕、声音、ESP32-C3 和 OLED 等可降级告警旁路；
- 可回放、可校验的 Safety Receipt；
- 离线优先，网络或可选设备失效不阻塞本地风险判断。

高层架构与产品边界见 [项目概览](docs/PROJECT_OVERVIEW.md)，隐私与现场安全原则见
[隐私与安全](docs/PRIVACY_AND_SAFETY.md)。

## 重要边界

SecondSight 黑客松版本是工程原型，不是经过功能安全、道路交通或公共安全认证的
产品。原型中的 ETA 是图像空间启发式估计，不是经标定的物理 TTC、米制距离或
速度。未经场景化数据评估、标定、全天候验证、隐私治理、冗余设计与专业认证，
不得把本项目作为唯一告警源投入真实道路运营。

## 开源与商业化说明

本公开归档中的原创文档和图片按 [MIT License](LICENSE) 提供。SecondSight 过去
已按 MIT 许可证公开发布的具体版本，其既有授权继续有效；将原主仓库转为 Private
不会撤销已经授予的许可证。

本仓库不代表 SecondSight 后续版本继续开源，也不授予商标权、专利权、未公开
技术、商业秘密或第三方素材的额外权利。后续商业产品、合作、试点和授权请通过
维护者 [@Shennaitong-wangchao](https://github.com/Shennaitong-wangchao) 联系。

## 仓库状态

- 状态：归档式公开展示；
- 源码：不在本仓库持续发布；
- 安全问题：请勿在公开 Issue 中粘贴凭据、设备身份、个人数据或可利用细节；
- 维护策略：仅在必要时更新公开说明、授权材料或安全公告。

