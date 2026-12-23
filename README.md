<h1 align="center">AutoRSI</h1>
<h3 align="center">Recursive Self-Improvement for End-to-End Autonomous Driving</h3>

<p align="center">
  Jiwei&nbsp;Yang<sup>*</sup> &nbsp;·&nbsp; Zhengxian&nbsp;Chen<sup>*,†</sup> &nbsp;·&nbsp; Pengyi&nbsp;Xiao &nbsp;·&nbsp; Chaosheng&nbsp;Huang &nbsp;·&nbsp; Jun&nbsp;Li<br>
  School of Vehicle and Mobility, Tsinghua University<br>
  <sub><sup>*</sup> Equal contribution &nbsp;&nbsp; <sup>†</sup> Corresponding author</sub>
</p>

<p align="center">
  <strong>Code</strong> · Coming soon &nbsp; | &nbsp; <strong>Weights</strong> · Coming soon
</p>

**Can a driving planner improve without collecting new driving logs?** AutoRSI revisits the same 85,109 training scenes. Each round uncovers better trajectories to try in similar situations and new scoring errors to learn from. After four rounds, all three tested planners exceed 96 PDMS on NAVTEST.

<p align="center">
  <img src="assets/overview.png" width="100%" alt="Three past turns from Singapore and Boston guide a new turn in Boston. Each training round adds verified paths to memory and trains a new score corrector.">
</p>

## Results on NAVTEST

AutoRSI averages **96.32 PDMS** with ChainFlow-VLA across all 12,146 [NAVSIM v1](https://github.com/autonomousvision/navsim/tree/v1.1) test scenes and three search seeds (42, 43, 44). Higher scores are better.

<div align="center">

| Planner | Base | π₀ | π₄ | Gain |
|:--|--:|--:|--:|--:|
| DrivoR-Scale | 94.59 | 96.15 | 96.28 | +1.69 |
| ChainFlow-VLA | 94.85 | 96.24 | **96.32** | +1.47 |
| DriveSTA-Scale S2 | 95.55 | 96.08 | 96.17 | +0.62 |

</div>

**π₀** starts with the initial memory and one score corrector. **π₄** uses the updated memory and five correctors after four rounds. Gain compares π₄ with the original planner using unrounded scores.

<details>
<summary><strong>Retrieval ablation and NAVSIM v2 results</strong></summary>

**Retrieval.** With DrivoR-Scale and 576 trajectory samples per scene, the Future Motion Encoder improved PDMS from 94.99 with random retrieval to **95.41** before joint rescoring. Both methods drew from the same 32,332 training scenes under the same selection rules.

**NAVSIM v2.** A separate ChainFlow-VLA variant reached **92.4 EPDMS** on NAVTEST. It reused the fourth-round memory without further recursive training or score correctors. ChainFlow and DrivoR Nav2 scored the candidates. The planner blended the original ChainFlow trajectory (38%) with the search result (62%) and optimized the speed profile. Earlier NAVTEST evaluations informed this variant.

</details>

## How AutoRSI learns

In **30.7%** of the training scenes, DriveSTA proposed at least one trajectory that scored higher in simulation than the one it chose. AutoRSI uses these missed opportunities to improve both the trajectories a planner explores and the way it ranks them.

1. **Retrieve relevant experience.** The Future Motion Encoder (FME) learns to group scenes where human drivers followed similar paths at similar speeds. Given recent camera frames and the current ego state, the planner retrieves three scenes from different logs.
2. **Search and select.** Verified trajectories from those scenes guide the search around the initial plan. The Recursive Score Corrector (RSC) uses the same motion representation to adjust the scores of the final 64 candidates.
3. **Learn from the decision.** After the planner selects a trajectory, the simulator evaluates the alternatives. Better paths from the full search pool enter memory. When the planner misses a better option among the final 64, that scene receives twice the weight in training the next corrector.

<p align="center">
  <img src="assets/architecture.png" width="100%" alt="AutoRSI uses a shared future motion representation for retrieval and score correction. During training, simulation feedback updates memory and trains the next corrector.">
</p>

The updated memory and corrector guide the next pass through the training logs. The base planner and scorers stay frozen throughout. **At test time**, AutoRSI selects one four-second trajectory without future observations, simulator feedback, or memory updates.

## Planning examples

<p align="center">
  <img src="assets/trajectories.jpg" width="680" alt="Six NAVTEST scenes comparing dashed DrivoR-Scale paths with solid orange AutoRSI paths. Dots mark the predicted position after four seconds.">
</p>

Orange shows AutoRSI (π₄, seed 42). The dashed line shows DrivoR-Scale. In simulation, AutoRSI avoids an at-fault collision on the right turn (top left) and stays on the drivable surface when pulling away beside the bus (middle left). In both scenes, PDMS rises from 0 to 100 across all three seeds.
