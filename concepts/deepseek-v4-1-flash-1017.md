# DeepSeek-V4.1-Flash-1017

[概念索引](./index.md)

**DeepSeek-V4.1-Flash-1017** 是 DeepSeek-V4.1-Flash 的一个公开权重版本。它是接收图像和文字的预训练稀疏混合专家模型，采用因果编码器与解码器结构。技术报告列出 5520 亿骨干参数，另计 1960 亿 Engram 条件记忆参数。 [官方模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) · [技术报告](https://arxiv.org/html/2609.19969v1#S2)

在机器人系统中使用它作视觉语言骨干时，可以读取图像和指令的中间特征，再由动作头生成控制指令。引用这一用法时，注明读出位置、骨干是否冻结，以及完整权重和实际推理路径的参数口径。 [编码特征用于动作生成的实例](https://arxiv.org/html/2611.21607v1#S3.SS1)