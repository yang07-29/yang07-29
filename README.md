# Yang · 语言模型与语音算法

中山大学电子信息硕士在读，本科就读于福州大学电子信息工程专业。现在主要做**大模型后训练、中文纠错和语音识别**。

[模型笔记](https://github.com/yang07-29/d2l-review-notes)　·　[语音试听室](https://yang07-29.github.io/gtcrn-portfolio/)　·　[音频学习站](https://yang07-29.github.io/yang-audio/)

## 我在研究什么

> “请写出圆的面积**公示**。”
>
> “请留意录取**公示**。”

第一句要改成“公式”，第二句要保留。对校对模型来说，知道哪个词更常见还不够，它得知道什么时候该停手。

**大模型后训练**　给模型两个完整答案，它能选对。拿走选项，让它自己写，为什么反而会错？我用监督微调和偏好优化做对照，沿着每个词元的概率，找出生成第一次偏离的位置。

**中文纠错**　我让模型先提出局部改法，再结合整句话复核，原文也参与比较。遇到失败案例，先分清正确改法有没有进入候选，再看模型为什么选错。

**语音算法**　我从语音增强和流式识别做起。现在更关心声音变清楚后，识别结果有没有一起变好，以及热词提示什么时候会把原本正确的词改坏。

## 可以动手试试

| 入口 | 打开后可以做什么 |
| --- | --- |
| [拆开 Transformer](https://github.com/yang07-29/d2l-review-notes/blob/main/docs/models/transformer.md) | 从张量形状读自注意力，追踪一个词怎样用到上下文。 |
| [训练一个小型 BERT](https://github.com/yang07-29/d2l-review-notes/blob/main/code/ch15/mini_bert_finetuning.py) | 用合成文本做掩码预训练，再把同一套编码器用于句对分类。 |
| [听同一段话的两种版本](https://yang07-29.github.io/gtcrn-portfolio/) | 在同一时刻切换原声和降噪结果，听噪声变小后，轻声和尾音还在不在。 |
| [跟一条转写看热词解码](https://github.com/yang07-29/yang-audio/blob/main/tutorial/projects/zipformer/lesson.md) | 对照两遍识别，判断热词补回了漏词，还是引入了误识别。 |

<details>
<summary><strong>更多实践 · 双人语音分离与三维视觉</strong></summary>

- [双人语音分离](https://github.com/yang07-29/yang-audio/blob/main/tutorial/projects/convtasnet/lesson.md)　跟着混音和两条输出理解排列不变训练，看看为什么说话人的通道顺序会互换。
- [RGB-D 里程计与点云配准](https://github.com/yang07-29/RGB-D)　从深度图重建点云，用 ICP 对齐相邻帧，再检查局部误差如何累积成轨迹漂移。

</details>
