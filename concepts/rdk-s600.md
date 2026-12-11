# RDK S600

[概念索引](./index.md)

**RDK S600** 是地瓜机器人的端侧机器人计算平台。旭日 S600 芯片把 ARM CPU、GPU 和四核 Nash BPU 集成在一起。BPU 是模型推理加速单元，通常用 OpenExplorer 把模型导出、校准、编译为板端运行的模型。CPU 与 GPU 可同时承担视觉预处理、控制和渲染等其他工作。厂商的 560 TOPS 规格按 INT8 标注，具体模型的速度还取决于精度、算子分配、并发和 CPU 后处理。 [官方硬件说明](https://cn.d-robotics.cc/rdks600) · [官方工具链文档](https://developer.d-robotics.cc/rdk_s_doc/en/Advanced_development/toolchain_development/algorithm_toolchain/overview)