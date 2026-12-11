[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextVision

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
独立、可复用的图像和视频处理基础设施，既不是农场专用子系统，也不重复 NextView。

## 子模块与范围
增强（RetinexTapetum）、检测、分割、分类、跟踪、视频分析（Tapetum Sentinel）、OCR、数据集与训练、评估和版本化推理 API。

## 讨论与研究问题
- 低照度增强能否提高下游检测和跟踪能力，而不仅改善观感？
- 如何在实验室、温室、校园、季节光照及无人机图像之间实现泛化又防止数据泄露？
- 边缘与集中推理在准确性、延迟、算力、隐私和误报上各有什么取舍？

## 边界与职责
负责视觉任务、模型与流水线版本及空间输出。NextAI 经 API 提供供应方和模型接入，NextIoT 负责摄像头与设备元数据及接入，NextStorage 存储获授权媒体，NextGeo 负责地理配准，使用方负责业务解释。保留 Tapetum 项目的独立身份、历史和许可证，仅复用经过审核的适配器。禁止生物识别监控及未经审查的健康或疾病诊断。

## 拟定的首个里程碑
构建可复现的合成或获许可图像任务，对比原始与增强图像，开展目标检测，并按需跟踪；通过 API 提供任务状态、模型与阈值元数据、复核标签及可目测的输出。先批处理，后续考虑视频和边缘。

## 拟定的评估与验收
基准与增强使用同一留出测试集；有真值时计算 PSNR/SSIM/LPIPS，适用时记录 mAP、精确率和召回率、误报、跟踪 IDF1、p95 延迟及每张图像的资源消耗。禁止跨租户访问媒体。报告置信度和失败案例，未测量不得声称有提升。

## 设计依赖（并非运行时集成）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextEthics](https://github.com/human-centered-computing/nextethics) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextNotify](https://github.com/human-centered-computing/nextnotify)

**预期使用方:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## 相关工作与参考资料
- 独立产品仓库: [NextVision](https://github.com/human-centered-computing/nextvision)
- 规范分析: [NVISION-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextVision/ANALYSIS.md)
- 研究讨论: [NextAgora / NextVision](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-vision)
- 框架规范: [NextVision](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextVision)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [RetinexTapetum / tapetum-framework](https://github.com/human-centered-computing/tapetum-framework)
- [Tapetum Sentinel](https://github.com/human-centered-computing/tapetum-sentinel)
- [OpenCV](https://opencv.org/about/)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。
