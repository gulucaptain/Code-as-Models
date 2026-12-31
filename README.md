<div align="center">

# <img src="assets/logo.svg" height="44" align="top" alt="logo"> Code-as-Models:<br>Weight-Space Programming for Embodied AI

### Robot Networks Built by an LLM, Without Training

Policy distillation　|　Tactile perception　|　Sim-to-real transfer

<p>
<a href="#-status-and-citation"><img src="https://img.shields.io/badge/Technical_Report-coming_soon-3F5BD8?style=flat-square&logo=readthedocs&logoColor=white&labelColor=2D3348" alt="Technical report: coming soon"></a>
<a href="README_zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-3F5BD8?style=flat-square&logo=readme&logoColor=white&labelColor=2D3348" alt="README in Chinese"></a>
<a href="https://github.com/gulucaptain/Code-as-Models/stargazers"><img src="https://img.shields.io/github/stars/gulucaptain/Code-as-Models?style=flat-square&logo=github&label=Stars&color=F0A500&labelColor=2D3348" alt="GitHub stars"></a>
<a href="#-scope"><img src="https://img.shields.io/badge/Evaluated_in-simulation-6E7781?style=flat-square&labelColor=2D3348" alt="Evaluated in simulation"></a>
</p>

<img src="assets/overview.png" width="100%" alt="Overview of Code-as-Model">
<br>
<sub>(a) Parameters are usually fitted to data. (b) Here an LLM derives them from prior information, (c) for one component in each of three problems.<br>Green: parameters; yellow: constructed; gray: used as is. † from prior information only; ‡ values written directly by the LLM under human guidance.<br>Tactile images: DIGIT, by Alessandro De Zen, EPFL CREATE Lab, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>, cropped.</sub>

</div>

<br>

Robot policies and perception modules are almost always trained, even when **much of what they compute is known beforehand**: the weights of a teacher, the way a sensor forms its images, the calibration of a camera.
Training recovers this information from samples. We ask **how much of a robot's networks can be built before the robot ever runs**.

In **Code-as-Model**, a large language model (LLM) turns this prior information into the parameters of a standard neural network, by writing a program that computes them or by writing the values itself. **No gradient descent, no regression, no automated parameter search.**

> [!TIP]
> **Main result**: for a [SuperMimic](https://supermimic.github.io) humanoid tracking policy, LLM-written programs build a motion encoder with **over 850 times fewer free parameters** that keeps **84% of the teacher's tracking score** (0.671 against 0.800) on 160 held-out motions. This is the mean of the seven valid runs of eight, after a revision based on six development motions, with the teacher's decoder kept.

## ✨ What we built and what we found

<table>
<tr>
<td width="33%" valign="top">

### 🏃 Policy distillation
A motion encoder with at most 5,000 free parameters, computed from averaged derivatives of the teacher and pooled over time. It drives a Unitree G1 humanoid through the teacher's decoder.

</td>
<td width="33%" valign="top">

### 🖐️ Tactile perception
A GelSight encoder whose values the LLM wrote directly, under human guidance. A frozen LLM uses its output to reason about contacts: accuracy rises from 49% to 88%.

</td>
<td width="33%" valign="top">

### 📷 Sim-to-real transfer
A closed-form rewrite of the visual input layer for a calibrated camera shift. One program covers [ACT](https://tonyzhaozh.github.io/aloha/) and [SmolVLA](https://arxiv.org/abs/2506.01844), and all 54 episode outcomes are preserved in sim-to-sim tests.

</td>
</tr>
<tr>
<td valign="top">

### 🔍 When it works
Prior information can be enough when a component does not influence its own inputs, or when the correction is an exact identity.

</td>
<td valign="top">

### 🧩 What the LLM adds
Structure more than numbers, as far as we can tell. Analytical baselines with a known formula do about as well or better; the LLM helps when it is not yet clear which formula applies.

</td>
<td valign="top">

### 🚧 What stays open
Components that act on the consequences of their own outputs: balance control, tactile memory, contact dynamics.

</td>
</tr>
</table>

## 🧠 How it works

<p align="center"><img src="assets/workflow_en.svg" width="100%" alt="Workflow: prior information, derive, write, network, optional revision, run"></p>

Principles that run through every construction:

- **Training-free.** No parameter comes from gradient descent, regression or an automated search. Closed-form statistics of a teacher, such as averaged activations and derivatives, are allowed.
- **Still a standard network.** What runs on the robot is an ordinary neural network inside an otherwise unchanged system.
- **Before and after are reported separately.** Results from prior information alone are kept apart from results after the LLM has watched the system run.

| Problem | Prior information | What the LLM constructs | Form |
|---|---|---|---|
| 🏃 **Policy distillation** | weights and input statistics of the teacher, a public [SuperMimicLite](https://github.com/han-xudong/SuperMimicLite) policy | motion encoder | program |
| 🖐️ **Tactile perception** | how the sensor forms its images | tactile encoder | values written directly |
| 📷 **Sim-to-real transfer** | calibrated color response of the new camera, policy code and weights | visual input layer | program |

## 📊 Results

| Problem | Measure | Reference | Without our component | Code-as-Model | Analytical baseline |
|---|---|---|---|---|---|
| 🏃 **Policy distillation** | tracking score, 160 held-out motions ↑ | 0.800 (teacher) | n/a | 0.671 after revision, 0.574 before | 0.653 |
| 🖐️ **Tactile perception** | contact-reasoning accuracy, 740 questions ↑ | 96.5% (supervised encoder) | 49.3% (no tactile input) | 87.8% | 92.8% |
| 📷 **Sim-to-real transfer** | changed episode outcomes, of 54 ↓ | 0 (source camera) | 14 (no adaptation) | 0 | 1 |

> [!NOTE]
> **Distillation**: counting the invalid run as zero gives 0.587 after revision. **Tactile**: all questions come from one sensor scan and were used during development, so 87.8% is not a held-out estimate. **Transfer**: tested between simulated cameras, with known color shifts that do not saturate the image.

**Where it gets hard.** We also built the humanoid's feedback decoder. It beats compression of similar size by 0.128 to 0.300 in tracking score on 120 held-out motions, but misses the reliability criterion we had fixed in advance. Small feedback controllers worked only in some runs. We built no tactile memory without training, and training-free construction for contact dynamics is untested.

## 🔭 Scope

- All closed-loop results come from simulation; nothing here has been validated on a physical robot.
- Humanoid scores are comparable with each other but not with published ones, because contacts, joint limits and friction in our simulation are softer than in the official setup.
- We have not compared against an encoder of the same size trained by gradient descent, so we do not claim that construction matches training.

## ❓ FAQ

<details>
<summary><b>How is this different from an LLM writing the policy as code?</b></summary>

There, the program itself runs on the robot. Here, the program runs once and computes weights; the robot runs a standard neural network.
</details>

<details>
<summary><b>Is averaging a teacher's derivatives not a form of regression?</b></summary>

An average evaluates the teacher on stated inputs, while a regression minimizes an error. For Gaussian inputs the two give the same linear map, a relation the report derives. For the motion encoder, the inputs are not Gaussian, and the averages are taken over inputs that the program constructs, not over recorded motions.
</details>

<details>
<summary><b>Which LLMs were used?</b></summary>

GPT-6.3 Astra built the motion encoders, the tactile encoders and the camera rewrite. Claude Opus 5.6 built the humanoid decoders and most of the small feedback controllers, and Claude Fable 5.2 the rest of the main runs. We do not compare the models.
</details>

<details>
<summary><b>Should I use this instead of a formula I already know?</b></summary>

No. When a suitable closed-form solution is known, it performed about as well or better in our comparisons and is easier to verify.
</details>

<details>
<summary><b>Can I run the code?</b></summary>

Not yet. This repository currently contains the project overview only.
</details>

## 🧩 Related work

- **[Weight-space programming](https://rikiyat.github.io/blog/weight-space-programming/)** (Takehi et al.) showed that LLMs can read and write network weights directly.
- **[Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/)** and **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)** (Jiayi Weng) replace trained networks with programs written by LLMs.

## 📖 Status and citation

The technical report, *Code as Models: Weight-Space Programming for Embodied AI*, will be linked here when it is released. Until then, please cite the repository:

```bibtex
@misc{codeasmodels2026,
  title        = {Code as Models: Weight-Space Programming for Embodied AI},
  author       = {{Code-as-Models contributors}},
  year         = {2026},
  howpublished = {\url{https://github.com/gulucaptain/Code-as-Models}}
}
```

## 🤝 Contributing

Questions and ideas are welcome in the issues. If you find the project interesting, a ⭐ star helps others find it.
