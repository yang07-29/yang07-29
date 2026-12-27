<img src="studio-cards/language-speech.svg" width="100%" alt="Yang · 语言大模型与语音算法">

我在**中山大学**攻读电子信息硕士，本科就读于**福州大学**电子信息工程专业。现在主要学习语言大模型后训练，也做中文文本纠错和语音算法实验。

## 什么情况下，模型应该保持原文？

**“我以经到站了”** 里的“以”应改成“已”。换到 **“以经济学为例”**，同样的“以经”就该保留。

我喜欢从这样的反例出发，先看模型在哪一步出了错，再改训练方法或解码策略。最近在关注几个相互关联的问题。

| 方向 | 我在追问什么 |
| --- | --- |
| **语言大模型后训练** | 模型能从候选中选对答案，为什么自己生成时还会写错？ |
| **中文语言算法** | 读音相近的词怎样结合上下文判断？不确定时，怎样少改坏原本正确的句子？ |
| **语音识别与增强** | 人耳听起来更清楚的语音，识别模型也更容易听懂吗？ |

## 可以直接打开的作品

**[语音增强试听室 ↗](https://yang07-29.github.io/gtcrn-portfolio/)**<br>
在同一段录音的同一位置切换原声和增强结果，对着波形和频谱听人声细节。也可以看看哪些场景下保留原声更合适。

**[中文流式语音识别 ↗](https://github.com/yang07-29/yang-audio/blob/main/tutorial/projects/zipformer/lesson.md)**<br>
跟着一条转写看热词如何进入解码，追踪一次修正是补回了漏词，还是把别的词误加进来。

**[双人语音分离 ↗](https://github.com/yang07-29/yang-audio/blob/main/tutorial/projects/convtasnet/lesson.md)**<br>
从混音听到分离后的两条语音，观察输出通道互换，理解“分得开”和“认得出是谁”之间的区别。

## 学习笔记与其他实践

- [PyTorch 与《动手学深度学习》](https://github.com/yang07-29/d2l-review-notes) · 用张量形状、代码和手算理解注意力、Transformer 与 BERT。
- [音频与语音算法学习站](https://yang07-29.github.io/yang-audio/) · 从采样与频谱到语音增强、分离和识别，配有中文视频和交互练习。
- [RGB-D 里程计与点云配准](https://github.com/yang07-29/RGB-D) · 从深度图重建点云，再用 ICP 对齐相邻帧，观察误差如何累积。

<sub>语音作品基于 GTCRN、Zipformer 和 Conv-TasNet 等已有架构，侧重复现、对照实验与工程实现。</sub>
