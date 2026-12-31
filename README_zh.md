<div align="center">

# <img src="assets/logo.svg" height="44" align="top" alt="logo"> Code-as-Models:<br>Weight-Space Programming for Embodied AI

### 不经训练，由大模型构造机器人网络组件

策略蒸馏　|　触觉感知　|　Sim-to-Real迁移

<p>
<a href="#-状态与引用"><img src="https://img.shields.io/badge/Technical_Report-coming_soon-3F5BD8?style=flat-square&logo=readthedocs&logoColor=white&labelColor=2D3348" alt="技术报告即将发布"></a>
<a href="README.md"><img src="https://img.shields.io/badge/README-English-3F5BD8?style=flat-square&logo=readme&logoColor=white&labelColor=2D3348" alt="README in English"></a>
<a href="https://github.com/gulucaptain/Code-as-Models/stargazers"><img src="https://img.shields.io/github/stars/gulucaptain/Code-as-Models?style=flat-square&logo=github&label=Stars&color=F0A500&labelColor=2D3348" alt="GitHub stars"></a>
<a href="#-适用范围"><img src="https://img.shields.io/badge/Evaluated_in-simulation-6E7781?style=flat-square&labelColor=2D3348" alt="在仿真中评测"></a>
</p>

<img src="assets/overview.png" width="100%" alt="Code-as-Model总览">
<br>
<sub>(a) 通常的做法是用数据拟合参数；(b) 这里由大模型根据先验信息推导参数；(c) 三个问题中各构造一个组件。<br>绿色：参数；黄色：构造出的部分；灰色：原样使用。† 只用先验信息；‡ 数值由大模型在人工指导下直接写出。<br>触觉图像：DIGIT，作者Alessandro De Zen，EPFL CREATE Lab，<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>，经裁剪。</sub>

</div>

<br>

机器人的策略和感知模块几乎都靠训练得到，可**它们要算的东西，很多在训练前就已经知道**：教师网络的权重、传感器的成像方式、相机的标定。
训练是从样本里把这些信息重新学出来。我们想知道：**在机器人运行之前，它的网络有多少可以直接构造出来**。

在**Code-as-Model**中，大模型把这些先验信息变成标准神经网络的参数：或者写一个程序来计算，或者直接写出数值。**不用梯度下降，不做回归，也不做自动参数搜索。**

> [!TIP]
> **主要结果**：针对[SuperMimic](https://supermimic.github.io)人形机器人跟踪策略，大模型写的程序构造出一个运动编码器，**自由参数减少到原来的1/850以下**，在160段留出动作上保留了教师**84%的跟踪得分**（0.671对0.800）。这是8次运行中7次有效运行的平均，经过基于6段开发动作的修正，并沿用教师的解码器。

## ✨ 我们做了什么，发现了什么

<table>
<tr>
<td width="33%" valign="top">

### 🏃 策略蒸馏
自由参数不超过5,000个的运动编码器，由教师导数的平均值计算得到，并在时间上做池化。它通过教师的解码器驱动Unitree G1人形机器人。

</td>
<td width="33%" valign="top">

### 🖐️ 触觉感知
GelSight触觉编码器，数值由大模型在人工指导下直接写出。冻结的大模型用它的输出做接触推理，准确率从49%提高到88%。

</td>
<td width="33%" valign="top">

### 📷 Sim-to-Real迁移
针对已标定的相机变化，用闭式公式改写视觉输入层。同一个程序适用于[ACT](https://tonyzhaozh.github.io/aloha/)和[SmolVLA](https://arxiv.org/abs/2506.01844)，在仿真到仿真的测试中，54个回合的结果全部保持不变。

</td>
</tr>
<tr>
<td valign="top">

### 🔍 什么时候可行
组件的输出不会影响自己的输入，或者所需的修正是精确恒等变换时，只凭先验信息就可能足够。

</td>
<td valign="top">

### 🧩 大模型贡献了什么
就目前的证据看，主要是结构，而不是数值。已有公式的解析基线效果相当或更好；还不清楚该用哪个公式时，大模型才更有用。

</td>
<td valign="top">

### 🚧 还没解决什么
输入受自身输出影响的组件：平衡控制、触觉记忆、接触动力学。

</td>
</tr>
</table>

## 🧠 工作原理

<p align="center"><img src="assets/workflow_zh.svg" width="100%" alt="流程：先验信息、推导、写出、网络、可选修正、运行"></p>

每个构造都遵循的原则：

- **免训练。** 没有任何参数来自梯度下降、回归或自动搜索。允许使用教师的闭式统计量，例如激活值和导数的平均。
- **仍是标准网络。** 机器人上运行的是普通神经网络，系统的其余部分不变。
- **修正前后分开报告。** 只凭先验信息得到的结果，和大模型看过系统运行之后的结果，分开列出。

| 问题 | 先验信息 | 大模型构造的组件 | 形式 |
|---|---|---|---|
| 🏃 **策略蒸馏** | 教师的权重和输入统计量，教师是公开的[SuperMimicLite](https://github.com/han-xudong/SuperMimicLite)策略 | 运动编码器 | 程序 |
| 🖐️ **触觉感知** | 传感器的成像方式 | 触觉编码器 | 直接写出数值 |
| 📷 **Sim-to-Real迁移** | 新相机标定后的颜色响应、策略的代码和权重 | 视觉输入层 | 程序 |

## 📊 结果

| 问题 | 指标 | 参照 | 不用我们的组件 | Code-as-Model | 解析基线 |
|---|---|---|---|---|---|
| 🏃 **策略蒸馏** | 跟踪得分，160段留出动作 ↑ | 0.800（教师） | 不适用 | 修正后0.671，修正前0.574 | 0.653 |
| 🖐️ **触觉感知** | 接触推理准确率，740道题 ↑ | 96.5%（有监督编码器） | 49.3%（无触觉输入） | 87.8% | 92.8% |
| 📷 **Sim-to-Real迁移** | 结果改变的回合数，共54个 ↓ | 0（源相机） | 14（不做适配） | 0 | 1 |

> [!NOTE]
> **蒸馏**：把无效的一次运行计为0分时，修正后的得分为0.587。**触觉**：所有题目来自同一次传感器扫描，并在开发中使用过，因此87.8%不是留出集上的估计。**迁移**：在仿真相机之间测试，颜色变化已知，且不使图像饱和。

**难点在哪里。** 我们也构造了人形机器人的反馈解码器。在120段留出动作上，它的跟踪得分比同等规模的压缩方法高0.128到0.300，但没有达到我们事先定下的可靠性标准。小型反馈控制器只在部分运行中成功。我们没有做出免训练的触觉记忆，针对接触动力学的免训练构造也还没有测试。

## 🔭 适用范围

- 所有闭环结果都来自仿真，尚未在真实机器人上验证。
- 人形机器人的得分可以互相比较，但不能与已发表的数字比较，因为我们仿真中的接触、关节限位和摩擦比官方设置偏软。
- 我们没有与梯度下降训练的同等大小编码器比较，因此不主张构造能达到训练的水平。

## ❓ 常见问题

<details>
<summary><b>这和让大模型直接写策略代码有什么不同？</b></summary>

那种做法里，在机器人上运行的是程序本身。这里的程序只运行一次，用来计算权重；机器人上运行的是标准神经网络。
</details>

<details>
<summary><b>对教师的导数求平均，难道不是一种回归吗？</b></summary>

求平均是在给定输入上计算教师的值，回归则是最小化误差。输入服从高斯分布时，两者得到同一个线性映射，报告中推导了这一关系。运动编码器所用的输入不是高斯分布，而且求平均用的是程序自己构造的输入，不是录制的动作。
</details>

<details>
<summary><b>用了哪些大模型？</b></summary>

GPT-6.3 Astra构造了运动编码器、触觉编码器和相机输入层的改写。Claude Opus 5.6构造了人形机器人的解码器和大部分小型反馈控制器，其余主要运行由Claude Fable 5.2完成。我们不对模型做比较。
</details>

<details>
<summary><b>已经有现成公式时，还需要用它吗？</b></summary>

不需要。已知合适的闭式解时，它在我们的比较中效果相当或更好，也更容易验证。
</details>

<details>
<summary><b>现在能运行代码吗？</b></summary>

还不能。这个仓库目前只包含项目介绍。
</details>

## 🧩 相关工作

- **[Weight-space programming](https://rikiyat.github.io/blog/weight-space-programming/)**（Takehi等）表明大模型可以直接读写网络权重。
- **[Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/)** 和 **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)**（翁家翌）用大模型写的程序替代训练得到的网络。

## 📖 状态与引用

技术报告*Code as Models: Weight-Space Programming for Embodied AI*发布后会在这里给出链接。在此之前，请引用本仓库：

```bibtex
@misc{codeasmodels2026,
  title        = {Code as Models: Weight-Space Programming for Embodied AI},
  author       = {{Code-as-Models contributors}},
  year         = {2026},
  howpublished = {\url{https://github.com/gulucaptain/Code-as-Models}}
}
```

## 🤝 参与

欢迎在issue里提问和讨论。如果你觉得这个项目有意思，点一个⭐能让更多人看到它。
