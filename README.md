# Code as Models: Weight-Space Programming for Embodied AI

**How much of a robot's neural networks can be built before the robot ever runs, without training?**

In Code-as-Model, a large language model (LLM) turns what is already known about a component into the parameters of a standard neural network. The known part can be a pretrained teacher, the way a sensor forms its images, or a camera calibration. No parameter is set by gradient descent, regression or an automated parameter search.

![Overview of Code-as-Model](assets/overview.png)

<sub>(a) Parameters are usually fitted to data. (b) Here an LLM derives them from prior information, (c) for one component in each of three problems. Green: parameters; yellow: constructed; gray: used as is. † from prior information only; ‡ values written directly by the LLM under human guidance. Tactile images: DIGIT, by Alessandro De Zen, EPFL CREATE Lab, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>, cropped.</sub>

## How it works

The LLM works in one of two ways:

- **Program:** it writes a program that computes the parameters from the prior information.
- **Direct:** it writes the parameter values itself.

The result is an ordinary network that runs inside an otherwise unchanged robot system. Closed-form statistics of a teacher, such as averaged activations and derivatives, are allowed. The LLM may also revise a construction after watching it run, and we report those results separately.

| Problem | Prior information | What the LLM constructs | Form |
|---|---|---|---|
| Policy distillation | Weights of the teacher, a public [SuperMimicLite](https://github.com/han-xudong/SuperMimicLite) policy for the Unitree G1 humanoid | A motion encoder with at most 5,000 free parameters, built from averaged teacher derivatives and temporal pooling | Program |
| Tactile perception | How a GelSight sensor forms its images | A tactile encoder that gives contact positions to a frozen LLM | Direct |
| Sim-to-real transfer | Calibrated color response of the new camera | A rewritten visual input layer for [ACT](https://tonyzhaozh.github.io/aloha/) and [SmolVLA](https://arxiv.org/abs/2506.01844) policies | Program |

## Results

| Problem | Measure | Reference | Without our component | Code-as-Model | Analytical baseline |
|---|---|---|---|---|---|
| Policy distillation | Tracking score on 160 held-out motions ↑ | 0.800 (teacher) | – | 0.671 after revision, 0.574 before | 0.653 |
| Tactile perception | Contact-reasoning accuracy on 740 questions ↑ | 96.5% (supervised encoder) | 49.3% (no tactile input) | 87.8% | 92.8% |
| Sim-to-real transfer | Episodes with a changed outcome, of 54 ↓ | 0 (source camera) | 14 (no adaptation) | 0 | 1 |

How to read these numbers:

- **Policy distillation.** The encoder has over 850 times fewer free parameters than the teacher's encoder and runs with the teacher's original decoder. Scores are means over the seven valid runs of eight; counting the invalid run as zero gives 0.587 after revision. The revision used six development motions.
- **Tactile perception.** All questions come from one sensor scan and were used during development, so 87.8% is not a held-out estimate.
- **Sim-to-real transfer.** This was tested from one simulated camera to another, with known color shifts that do not saturate the image.

## What we learned

1. **Prior information can be enough when a component does not influence its own inputs.** A motion encoder reads a recorded reference, and a tactile encoder reads a given contact. A camera correction can even be an exact identity, up to rounding and saturation.
2. **The LLM seems to contribute structure more than numbers.** Simple analytical baselines do as well or better in distillation from prior information alone and in tactile perception, and practically the same under camera shifts. When a suitable formula is known, use it. The LLM helps when it is not yet clear which formula applies.
3. **Components that act on the consequences of their own outputs are the open problem.** Our constructed humanoid decoders beat compression of similar size by 0.128 to 0.300 in tracking score on 120 held-out motions, but they miss the reliability criterion we had fixed in advance. Small feedback controllers worked only in some runs. We built no tactile memory without training, and training-free construction for contact dynamics is untested.

## Scope

- All closed-loop results come from simulation. Nothing here has been validated on a physical robot.
- The humanoid scores are comparable with each other but not with published ones, because contacts, joint limits and friction in our simulation are softer than in the official setup.
- We have not compared against an encoder of the same size trained by gradient descent, so we do not claim that construction matches training.

## Status

This repository currently contains this overview. The technical report and its citation entry will be added here when the report is released.

## Related work

[Weight-space programming](https://rikiyat.github.io/blog/weight-space-programming/) (Takehi et al.) showed that LLMs can read and write network weights directly. Jiayi Weng's [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) and [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) replace trained networks with programs written by LLMs. In Code-as-Model, what runs on the robot is still a standard neural network, and the LLM constructs its parameters. The humanoid teacher comes from an open implementation of [SuperMimic](https://supermimic.github.io).
