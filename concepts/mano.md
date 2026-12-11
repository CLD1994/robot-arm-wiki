# MANO

[概念索引](./index.md)

**MANO** 是根据真实人手三维扫描学习得到的参数化手模型。给定手腕朝向、手指关节旋转和形状参数，模型生成可变形的人手网格。它提供统一的网格拓扑，便于从图像回归人手形状、比较帧间动作和抽取指尖位置。WiLoR 的代码从右手模板重建，以镜像处理左手，再补选五个指尖，输出 21 个关键点与 778 个网格顶点。 [MANO 官方项目](https://mano.is.tue.mpg.de/) · [WiLoR 的 MANO 封装](https://github.com/rolpotamias/WiLoR/blob/fcb911312a38fa8badd30d9656a167485d61b8f9/wilor/models/mano_wrapper.py)

人手参数可作为机器人动作重定向的观测。实际机器手或双指夹爪的关节、可达性和接触约束需按目标本体建模。官方模型文件需注册并同意单独的许可后取得。 [MANO 许可](https://mano.is.tue.mpg.de/license.html)