# SimReady

[概念索引](./index.md)

**SimReady** 是 NVIDIA 用于准备、打包和验证 OpenUSD 仿真资产的规范与工具体系。OpenUSD 负责描述场景确切由哪些层和文件组成。SimReady 的 profile 针对机器人本体、可操作道具、传感器或其他仿真用途，规定需要的几何、物理、元数据、依赖和验证证据。引用 profile 时记版本，运行结果另记仿真器与物理引擎。 [NVIDIA 术语说明](https://www.nvidia.com/en-us/glossary/simready/) · [SimReady Foundation](https://github.com/NVIDIA/simready-foundation)

**SimReady Central** 是寻找和取得这类资产的目录与服务。**SimReady Foundation** 定义 profile、规则、工具和示例。**Isaac Sim** 是运行资产、场景、传感器和控制的仿真器。资产目录中的预览、规范校验和运行测试各有不同的证据范围。 [Central 文档](https://docs.omniverse.nvidia.com/simready/latest/simready-central.html) · [Robot-Body profile 示例](https://nvidia.github.io/simready-foundation/latest/profiles/robot-body.html)