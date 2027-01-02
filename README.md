<div align="center">

# Awesome Robot-Use Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Robot-use agents are off-the-shelf language-model or coding agents that operate a robot through software interfaces, with no robot-specific training.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-robot-use-agents?color=green)](https://github.com/SajjadPSavoji/awesome-robot-use-agents/commits/main)
![Entries](https://img.shields.io/badge/entries-121-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

Robot-use agents are off-the-shelf language-model or coding agents that operate a robot through software interfaces, with no robot-specific training. They carry over the agent loop of coding and computer-use agents to embodied control. This list tracks the papers, code, benchmarks and critiques that follow. It is rebuilt from [`data/entries.json`](data/entries.json).

## 🔥 Recently Added

- **2027-01-02** · [ActAhead: A System-Level Full-Duplex Robot-Use Agent (RUA)](https://github.com/thr-0731/ActAhead) (Frameworks)
- **2027-01-01** · [Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](https://arxiv.org/abs/2612.51095) (Controlled studies)
- **2027-01-01** · [The Weight of Intelligence: How Many Experts Does a Robot Need?](https://arxiv.org/abs/2612.51082) (Open-weight models)
- **2027-01-01** · [Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](https://arxiv.org/abs/2612.50975) (Controlled studies)
- **2027-01-01** · [RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/abs/2612.50057) (Frameworks)
- **2027-01-01** · [StickRUA: From Mind to Humanoid Motion with Stick Figures](https://arxiv.org/abs/2612.50021) (Tools and skills)
- **2027-01-01** · [InsertHarness: Active Contact Sensing and Seating Verification for Peg-in-Hole Assembly with a Frozen Robot-Use Agent](https://arxiv.org/abs/2612.49932) (Verification and simulation)
- **2027-01-01** · [RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571) (Tools and skills)
- **2027-01-01** · [Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](https://arxiv.org/abs/2612.49170) (Open-weight models)
- **2027-01-01** · [semioz/kinetic-gym](https://semioz.com/blog/kinetic-gym/) (Controlled studies)
- **2027-01-01** · [RishiMadduluri/robot-use-agent](https://github.com/RishiMadduluri/robot-use-agent) (Verification and simulation)
- **2027-01-01** · [synsis/StreamRUA](https://github.com/synsis/StreamRUA) (Frameworks)

## Contents

- [🧰 Agent Scaffolding](#-agent-scaffolding) (22)
  - [Code as actions](#code-as-actions) (3)
  - [Tools and skills](#tools-and-skills) (19)
- [🌍 World Models and Environment](#-world-models-and-environment) (10)
  - [Built-in world models](#built-in-world-models) (5)
  - [Verification and simulation](#verification-and-simulation) (5)
- [📏 Benchmarks](#-benchmarks) (26)
  - [Controlled studies](#controlled-studies) (22)
  - [Leaderboards](#leaderboards) (4)
- [⚙️ Systems and Open Models](#-systems-and-open-models) (63)
  - [Open-weight models](#open-weight-models) (25)
  - [Frameworks](#frameworks) (38)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🧰 Agent Scaffolding

*Interfaces and action abstractions.*

<a id="code-as-actions"></a>

<details>
<summary><b>Code as actions (3)</b></summary>

- **[LazyRUA: Why Plan Again When You Can Act?](https://arxiv.org/abs/2612.42814)**  
  Waikit Xiu, Zhiwei Chen, Boyuan Zheng, Jiye Liu, et al. · *Preprint* · 2026-12-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.42814)]  
  Selective replanning framework where one planner call guides multiple rounds of sensing and action; a lightweight controller updates a compact planner representation from tool results. On 400 paired LIBERO episodes it retains 355 of Fast-RUA's 359 successes while cutting planner calls by 26.3% and active time per episode by 11.0%.

- **[GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344)**  
  Wenhui Huang, Tianyu Li, Yuman Gao, Daoyuan Zhu, et al. · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.28344)] [[Project](https://oscarhuangwind.github.io/GrimoDex/)]  
  Physically grounded robot-use agent framework for cross-embodiment dexterous manipulation following the code-as-policy paradigm, using physical knowledge, object-agnostic gestures, robot-agnostic primitives and tactile feedback to accumulate reusable skills. Across 26 bimanual tasks and 12 arm-hand configurations in Bench2Dex it reaches 80.3% success.

- **[DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills](https://arxiv.org/abs/2612.19550)**  
  Xin Chen, Bohang He, Tianyu Huang, Zipeng Ye, et al. · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19550)]  
  Uses one teleoperated demonstration per task to initialize a robot program in a reconstructed simulator; a coding agent revises it across layouts, and an LLM distills edits into natural-language skills for an online agent. The vision-only program succeeds on 96% of held-out letter layouts; skills raise the online agent's success from 25% to 70%.

</details>

<a id="tools-and-skills"></a>

<details>
<summary><b>Tools and skills (19)</b></summary>

- **[StickRUA: From Mind to Humanoid Motion with Stick Figures](https://arxiv.org/abs/2612.50021)**  
  Liang Qin, Haolin Song, Sen Xu, Delong Li, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50021)]  
  A reasoning agent queries scene geometry and writes synchronized stick-figure trajectories for head, pelvis, wrists and ankles, using each stage's outcome to generate the next. A unified policy, StickMimic, executes them. Across six task categories it reaches 91.9% success in simulation versus 56.8% for the strongest baseline, and 83.1% on a physical humanoid.

- **[RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571)**  
  Jiaqi Fan, Xuyu Fan, Rui Xu, Qing Wang, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49571)]  
  Two-stage recovery for frozen off-the-shelf VLMs: offline paired replay fits a physical-state scope per skill and freezes a skill library; online, a verifier triggers the best matching skill. On 10 unseen RoboCasa tasks it cuts execution time by 29.6% and tokens by 50.2% versus online VLM repair; 40 of 45 zero-shot real Franka trials completed.

- **[Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents](https://arxiv.org/abs/2612.48877)**  
  Southwest Jiaotong University · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48877)]  
  PhaseRUA has a VLM generate an action phase plan online. Local controllers handle motion corrections, and control returns to the VLM at critical decisions. Reusable language-free manipulation skills are trained on randomized synthetic scenes. Reports fewer VLM invocations and less reasoning overhead per invocation while keeping a high task success rate. Evaluated zero-shot on LIBERO-PRO.

- **[RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations](https://arxiv.org/abs/2612.48582)**  
  Wenqi Jiang, Qi Wen · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48582)]  
  RoboDB cleans and indexes robot episodes from more than 11K Hugging Face datasets. A robot-use agent queries it with the task instruction and a scene photo, selects useful retrieved episodes, and reasons about how they carry over before acting. On real-world tasks with an SO-101 arm, task success rises from 47% to 67% and mean progress score from 70 to 84.

- **[SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents](https://arxiv.org/abs/2612.45878)**  
  Dongze He, Qianqian Xu, Zitai Wang, Cong Hua, et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45878)]  
  Two-timescale framework where a frozen foundation model builds a library of local joint-control programs for quadruped, biped and hexapod robots. Saved programs are tested on calibration walks with no new model calls; a gait is rewritten only when stored skills fail. Passes 951/960 five-phase quadruped trials in simulation.

- **[Instant-RUA: Less Reasoning through Skill and Program Reuse](https://arxiv.org/abs/2612.46283)**  
  Kangjie Chen, Xiangyu Li, Boyi Sun, Wenxuan Zeng, et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46283)] [[Code](https://github.com/chenkangjie1123/Instant-RUA)]  
  Reuses successful programs by aligning each contact independently, and calls a language model when transfer or local repair fails. With a fixed library it reports 4.81x-19.02x speedups over Fast-RUA* across six simulation suites and success rising from 82.6% to 95.9%. On LIBERO it reports 2.70x-32.14x speedups over nine RUA baselines.

- **[SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control](https://arxiv.org/abs/2612.43622)**  
  Wei Xiao, Qi Zhang, Jianan Li, Yunfan Zhang, et al. · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43622)]  
  Framework where a robot-use agent writes executable code, analyzes execution traces and revises strategies through physical trials, retaining and composing skills across rounds. Tasks include pick-and-place, screw assembly and single-mode fiber coupling; mean post-release optical power rose from 1.224 mW in the first successful round to 3.467 mW in the best round.

- **[Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents](https://arxiv.org/abs/2612.41662)**  
  Zefan Feng, Yaoyu Yang, Tianqi Ni, Zhi Tao, et al. · *Preprint* · 2026-12-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41662)]  
  Non-parametric recursive self-improvement framework separating reusable parameterized manipulation tools from scene-dependent parameter binding, keeping the latest successful workflow and a failure diagnosis across episodes with fixed planner weights. Uni-MemRSI-Base reaches a mean score of 94.35 and a success rate of 93.15% on RoboDojo.

- **[LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](https://arxiv.org/abs/2612.40549)**  
  Jiaming Wang, Harold Soh · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.40549)] [[Project](https://jiaming.im/looprua/)]  
  Robot-use agent improving a program through recursive self-improvement: a fixed-weight coding agent tests hypotheses on simulated robots under human supervision, verifies each modification and revises the program, tools and memory. Two mobile manipulators dress a seated manikin; it won Phase 1 of the ICRA 2027 PhyRC challenge with full points on every hidden layout.

- **[TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](https://arxiv.org/abs/2612.37035)**  
  Jiawen Wen, Yichi Zhang, Xidong Zhang, Xuewei Huang, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37035)] [[Project](https://jeffry-wen.github.io/TouchICL-Project-Page/)]  
  Training-free framework for tactile in-context learning robot-use agents with contact-aware demonstration segmentation, adaptive reasoning granularity and reactive interruption with a self-evolving tactile skill library. Evaluated on GPT-6 Astra across UniVTAC, OpenViTac, TacMind and real-world tasks, it outperforms existing tactile ICL baselines in success rate, inference efficiency and physical reliability.

- **[AgenDexGrasp: Universal Cross-Embodiment Dexterous Grasping with Agent-Learned Skills](https://arxiv.org/abs/2612.37328)**  
  Xin Fei, Yuhong Chen, Siheng Wang, Jiawei Li, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37328)]  
  A coding agent develops and refines a library of closed-loop code policies for dexterous grasping through iterative code generation and simulation feedback, over shared perception, control, simulation and verification infrastructure. Geometry-conditioned code policies generalize zero-shot to unseen hands, arms and mounting configurations, with optional lightweight few-shot adaptation.

- **[Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding](https://arxiv.org/abs/2612.32974)**  
  Yansong Lin, Zheng Zhou, Jielei Wang, Guoming Lu · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32974)]  
  Training-free robot-use agent where a frozen VLM predicts action, target and geometry class and a controller decides whether to inspect, refine an image point or use depth, offsetting measured surface points into 3D waypoints adjusted by execution feedback. On LIBERO with Qwen3.8-27B it matches a strong post-trained agent while cutting mean episode time by 31.7%.

- **[InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use](https://arxiv.org/abs/2612.32891)**  
  Yihan Xia, Lele Geng, Zibin Lin, Deen Ma, et al. · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32891)]  
  Runtime separating active working memory from completed-task history, summarizing older records in the background with a controller that forecasts token growth to schedule compaction. In ten-hour LIBERO sessions both hierarchical configurations solved 56 of the first 80 matched instances, compared with 49 for both flat configurations.

- **[Scaling Unattended Evolution of Robot-Use Agents in the Real World](https://arxiv.org/abs/2612.27471)**  
  Ting Mao, Bin Qiu, Kai Cheng, Hao Shi, et al. · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.27471)] [[Project](https://hydrofoooil.github.io/COHERE/)] ![GitHub stars](https://img.shields.io/github/stars/PhysicalRSI/COHERE?style=social)  
  COHERE: Executor and Resetter agents share a low-level operator, and an asynchronous Writer-Reviewer loop evolves skills and composite tools from episode traces. Five robots ran over 200 robot-hours and 311 episodes with zero human intervention; agents on other embodiments consulted 44 of 51 evolved skills and executed 29 of 33 evolved tools.

- **[Emerge-ICL: A Unified Interaction Context for Robot Use Agent System](https://arxiv.org/abs/2612.22199)**  
  Ziyang Chen, Longfei Li, Fan Du, Qingchi Yu, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22199)]  
  Framework with a unified interaction context recording observations, proposed and executed actions and outcomes, plus reference examples and drawn path previews, so a frozen multimodal agent can review frozen VLA proposals. It reaches a mean progress score of 69.90 on ten RoboDojo tasks versus 62.60 for GPT-as-Policy Hybrid, and 98.3% success over 2,000 LIBERO episodes.

- **[Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System](https://arxiv.org/abs/2612.22178)**  
  Peixuan Song, Qingchi Yu, Yezhen Wang, Ruping Chen, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22178)]  
  Skill4Harness organizes robot capabilities into callable skill-specific harnesses backed by dedicated VLA experts; a main agent decomposes tasks and invokes them, and rollout-collected skill segments update the experts. Evaluated in simulation, including LIBERO, LIBERO-Plus and RoboDojo, and in real-robot experiments.

- **[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/abs/2612.20074)**  
  Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, et al. · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20074)] [[Code](https://github.com/ai-nuts/self-shot-code)] [[Project](https://ai-nuts.github.io/self-shot/)]  
  A robot-use agent builds its own in-context demonstration from deployment experience by segmenting trajectories, judging completed steps from before/after images and composing and revising demonstrations, without expert data or weight updates. With GPT-6.2 Astra on 42 RoboDojo tasks it raises mean progress of zero-shot RoboICL from 40.9 to 53.8.

- **[RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments](https://arxiv.org/abs/2611.31894)**  
  Zheng Sun, Zhuo Li, Zhihao Li, Hengyi Sim, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31894)] [[Project](https://zainzh.github.io/RESET/)]  
  Rebuilds a contact-rich world and frozen success criterion from one real demonstration, verifies it, then lets a coding agent evolve modular task graphs and skill code, deploying frozen code with zero runtime LLM calls. It reaches 97% average success on unseen layouts in simulation versus 27% for zero-shot code, and 80% of 280 real-robot trials on 4 robots.

- **[OrangeRangeAngeNge/Demo2Skill](https://arxiv.org/abs/2611.39453)**  
  OrangeRangeAngeNge · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.39453)] [[Code](https://github.com/OrangeRangeAngeNge/Demo2Skill)] [[Project](https://orangerangeangenge.github.io/Demo2Skill/)] ![GitHub stars](https://img.shields.io/github/stars/OrangeRangeAngeNge/Demo2Skill?style=social)  
  Turns a single monocular human manipulation demonstration video into a physics-verified 3D simulation scene and a dexterous robot hand trajectory, using geometric grounding, articulated Real2Sim reconstruction in MuJoCo, hand tracking and verified trajectory export.

</details>

## 🌍 World Models and Environment

*Giving agents grounding and feedback.*

<a id="built-in-world-models"></a>

<details>
<summary><b>Built-in world models (5)</b></summary>

- **[E5prit: Explore, Envision, Execute, Evaluate, and Evolve in 4D for Robot-Use Agents](https://arxiv.org/abs/2612.43366)**  
  Lingwei Dang, Yang Liu, Hanzhang Tu, Tianshun Han, et al. · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43366)] [[Project](https://e5prit.github.io)]  
  RUA framework with a 4D world action model that predicts the next scene state; a Critic checks physical criteria on predicted and actual outcomes so the LLM is invoked only when the program cannot resolve a violation. Violations drive recursive self-improvement into reusable skills. Reports state-of-the-art on RoboDojo with and without self-improvement.

- **[RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](https://arxiv.org/abs/2612.43061)**  
  Yunbei Zhang, Janet Wang, Yue Yang, Peilin Meng, et al. · *Preprint* · 2026-12-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43061)] [[Project](https://RUA-RSI.github.io)]  
  Agent builds a physics simulation from first frames, rehearses the task in perturbed copies and writes a harness playbook of steps, checks and repairs for the real robot. On 640 held-out LIBERO-based scenes it raises Claude Opus 5.5 from 63.3% (program written once) and 67.8% (live agent) to 79.7%.

- **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306)**  
  Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38306)] [[Code](https://github.com/WURO-AI/WorldRUA)] [[Project](https://wuro-ai.github.io/WorldRUA/)] ![GitHub stars](https://img.shields.io/github/stars/WURO-AI/WorldRUA?style=social)  
  Zero-shot robot-use agent that grows its own foveated world model, rehearses every program in it and runs on the robot only steps the rehearsal certifies as safe. On RoboTwin 2.0 it succeeds in 90.6% of episodes versus 85.0% for the strongest robot-use agent with the same model; on a real dual-arm robot it completes 8 of 12 trials.

- **[PreAct: Augmenting Robot-Use Agents with a Counterfactual Physical Reasoning Tool](https://arxiv.org/abs/2612.34891)**  
  Jiachen Zhang, Kexin Chen, Wei Cheng, Junlin Wu, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34891)]  
  Counterfactual physical reasoning tool built on a force-enhanced world action model that predicts how contact forces and outcomes change for a proposed motion, so an LLM planner can refine actions before execution. On five contact-rich bimanual RoboDojo tasks it more than doubles average stage progress over vision alone (20.8 to 42.2 out of 100).

- **[Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents](https://arxiv.org/abs/2612.22483)**  
  Zhaolin Sun, Fengyu Yang, Sifan Zhou, Ziyao Zeng, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22483)] [[Code](https://github.com/zhaolin-Sun-AI/Uni-MapX)] ![GitHub stars](https://img.shields.io/github/stars/zhaolin-Sun-AI/Uni-MapX?style=social)  
  Robot-use agent whose perception, planning and manipulation share a metric 3D point cloud built online from RGB wrist-camera motion without a depth sensor, with per-point precision and recency. On RoboDojo Agent tasks it scores 98.58/100 with GPT-6.3 Astra (98.7% success) and 92.36 with Gemini 4 Neon.

</details>

<a id="verification-and-simulation"></a>

<details>
<summary><b>Verification and simulation (5)</b></summary>

- **[InsertHarness: Active Contact Sensing and Seating Verification for Peg-in-Hole Assembly with a Frozen Robot-Use Agent](https://arxiv.org/abs/2612.49932)**  
  Yubo Wang, Yunkai Ma, Fengshui Jing · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49932)]  
  Tool interface letting a frozen vision-language agent probe contact directions and verify seating in peg-in-hole insertion. On 18 new paired simulated starts it met the insertion criteria in 14 cases versus one for tuned fixed admittance. With active verification it confirmed 13 of 14 physical successes (92.9%), up from 3 of 14.

- **[GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.41331)**  
  Yuanshuai Li, Yuping Yan, Yunqi Zhao, Jiaqi Cheng, et al. · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41331)]  
  Equips a frozen foundation model with deterministic local physical computation for feasibility grounding, deviation diagnosis and progress continuity, without policy training or privileged state. With a single frozen model on 300 BEHAVIOR-1K episodes covering 100 tasks it reaches a 70.7% success rate and a 0.809 mean progress score.

- **[VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation](https://arxiv.org/abs/2612.36946)**  
  Tianqi Zhu, Jiangtong Wang, Cong Li, Jianliang Mao, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36946)] [[Project](https://vsap-robot.github.io)]  
  An offline agent builds a digital twin from real observations, selects image features and references, and compiles physical models, limits and phase logic into a declarative task specification run by a fixed model predictive controller with a disturbance observer. With task specifications scripted from one human demonstration, it achieves state-of-the-art performance on LIBERO-Dynamic.

- **[RishiMadduluri/robot-use-agent](https://github.com/RishiMadduluri/robot-use-agent)**  
  RishiMadduluri · *GitHub* · 2026-12-22 · `💻 code / results`  
  [[Code](https://github.com/RishiMadduluri/robot-use-agent)] ![GitHub stars](https://img.shields.io/github/stars/RishiMadduluri/robot-use-agent?style=social)  
  A language model writes code and skills against a robot API for a simulated SO-101 arm in MuJoCo, with programmatic checks after each step and rollback or skill repair on failure. Claude Haiku 5.5 solved 23% of hidden-seed episodes with a single program and 97% with skills, tuned constants and the verifier.

- **[Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution](https://arxiv.org/abs/2612.26114)**  
  Jin Cao, Wenkun He, Shixun Huang, Haonan Ge, et al. · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26114)] [[Project](https://jin-cao-tma.github.io/narcissus/)]  
  Open-source real-to-sim framework building digital twins from robot video and known robot geometry, where a harness-equipped coding agent passes physics and visual checks the base model fails, and failure-driven rule evolution solves tile assembly in simulation without weight updates. Calibrating once on a single physical mosaic transfers to five unseen layouts with zero safety halts or human resets.

</details>

## 📏 Benchmarks

*Evaluation of RUAs.*

<a id="controlled-studies"></a>

<details>
<summary><b>Controlled studies (22)</b></summary>

- **[Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](https://arxiv.org/abs/2612.51095)**  
  RobotX-Team, MSRA · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.51095)]  
  Tests GPT-based code robot-use agents in simulated manipulation with missing or biased target coordinates, four levels of camera translation bias and reduced image resolution. Agents still complete tasks, and models with higher clean success keep higher success under bias. The analysis points to shorter incremental movements with more frequent visual feedback.

- **[Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](https://arxiv.org/abs/2612.50975)**  
  Fan Yang, Junsong Wu, Yihui Cai, Chenyang Fu, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50975)]  
  Framework that integrates seven physical recursive-self-improvement methods and three robotic benchmarks for robot-use agents, with a protocol measuring gain, sustainability and instability. Reports that 66.7% of multi-update trajectories show performance regressions and that forgetting is 2.6 times as prevalent as overfitting.

- **[Game2Sim: Scaling Long-Horizon Environments for Robot-Use Agents](https://github.com/primorLee/Game2Sim)**  
  University of Macau; HKUST (Guangzhou); The University of Hong Kong · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/primorLee/Game2Sim)] [[Project](https://primorlee.github.io/Game2Sim/)] ![GitHub stars](https://img.shields.io/github/stars/primorLee/Game2Sim?style=social)  
  Turns video games into simulation environments for robot-use agents. It sorts 53 games by the main ability they test and describes one procedure for converting a game into a benchmark. The first example has ten levels adapted from R.E.P.O. One project-page run has a script making 258 tool calls.

- **[RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970)**  
  Fudan University, Meituan · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47970)] [[Code](https://github.com/FudanCVL/RoboMurphy)] [[Project](https://FudanCVL.github.io/robotics/robomurphy/)] ![GitHub stars](https://img.shields.io/github/stars/FudanCVL/RoboMurphy?style=social)  
  Benchmark of 101 bimanual tabletop tasks and 202 scenes in Isaac Sim 5.1. Each pairs one to four chained physical traps with a trap-free counterfactual. Five models were evaluated over 886 episodes. Across the four full-suite models, mean Trap success falls from 64.4% on single-trap Easy tasks to 27.0% on four-trap Pro tasks, averaging 45.5% overall.

- **[semioz/kinetic-gym](https://semioz.com/blog/kinetic-gym/)**  
  semioz · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Post](https://semioz.com/blog/kinetic-gym/)] [[Code](https://github.com/semioz/kinetic-gym)] ![GitHub stars](https://img.shields.io/github/stars/semioz/kinetic-gym?style=social)  
  Realtime MuJoCo tasks in which coding agents write their own controllers from RGB cameras and sensors while physics keeps running, scored by the simulator's success verdict. Release has seven task families with eight levels each, generated by agents behind a model-free gate, with pass@k evaluation and report tooling.

- **[Shubham-Rasal/flash-rua-modal](https://github.com/Shubham-Rasal/flash-rua-modal)**  
  Shubham-Rasal · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/Shubham-Rasal/flash-rua-modal)] ![GitHub stars](https://img.shields.io/github/stars/Shubham-Rasal/flash-rua-modal?style=social)  
  Inference-systems speedups for VLM robot-use agents on Modal H100 GPUs. A five-stage ablation of Qwen2.5-VL-7B-Instruct on robosuite Lift goes from 3/6 successes at 13.073 s per episode to 6/6 at 4.011 s (3.26x). On LIBERO-Spatial, a Tinker-trained Inkling-2-Mini goes from 17/20 to 20/20 at 2.12x. Simulation only.

- **[ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](https://arxiv.org/abs/2612.45193)**  
  Yuanbo Yang, Yulun Wu, Shaoxiong Duan, Quanquan Peng, et al. · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45193)] [[Code](https://github.com/fast-rua/ORA)] [[Project](https://fastrua.ai/ora)] ![GitHub stars](https://img.shields.io/github/stars/fast-rua/ORA?style=social)  
  Open modular harness letting open-weight models control robots through code and tool calls without robot-specific training, used to study harness support and action abstraction. Open models need calibrated 3D measurements and act best through short programs over tools. An open-weight model solves 40% of RoboDojo cases, 80% on RoboTwin 2.0 and 88% on LIBERO-Pro.

- **[When Should Robot-Use Agents Forget?](https://arxiv.org/abs/2612.41181)**  
  Yi Zhang, Linseng Zhang, Xiqiao Xiong, Xiang Fan, et al. · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41181)]  
  Counterfactual post-grasp branching study of retained versus cleared dialogue in robot-use agents. Clearing dialogue changes overall success by 1.15 points, masking a 44.3-point gain after slips and a 42.0-point loss on intact grasps. Anchor Preemption raises closed-loop success on scheduled slip episodes from 12.1% to 64.3%.

- **[LeowayZC/RUA](https://github.com/LeowayZC/RUA)**  
  LeowayZC · *GitHub* · 2026-12-23 · `💻 code / results`  
  [[Code](https://github.com/LeowayZC/RUA)] ![GitHub stars](https://img.shields.io/github/stars/LeowayZC/RUA?style=social)  
  Robot-use agent experiments with pinned Fast-RUA and PyRUA harnesses and evaluation tools. A LIBERO-PRO paired comparison covers 3 inference setups on 2 hardware types, 1,440 episodes. Fast-RUA-27B-RL success is 84.17% and 82.50% on the two machines, 240 episodes each. Includes still-scene controls for atomic LIBERO skills.

- **[StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents](https://arxiv.org/abs/2612.37232)**  
  Ruotong Wang · *MultiRobust@AAAI 2027* · 2026-12-22 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2612.37232)] [[Code](https://github.com/mikamikasuki/StreamingRUA)] ![GitHub stars](https://img.shields.io/github/stars/mikamikasuki/StreamingRUA?style=social)  
  Analysis of streaming robot-use agents that move while the LLM is still deciding, defining the sets of requests one policy can keep achievable. On seven simulated arms one motion serves two requests in 92.5% of cases on one side of the predicted boundary and 2.4% on the other; margin sign classifies 98.9% of outcomes on a Panda arm.

- **[RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents](https://arxiv.org/abs/2612.25287)**  
  RUABench Team, Yixian Zhang, Peihong Wang, Shengbang Liu, et al. · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.25287)] [[Project](https://ruabench.github.io/)]  
  Benchmark of 73 dynamic task configurations across four robot embodiments and five manipulation capabilities that binds simulation time to wall-clock inference latency across four timing modes from offline execution to real-time pacing. Evaluating robot-use agents and end-to-end policies shows steep real-time degradation.

- **[One More Look and It'll Explode: LLM-Controlled Robots Lose Reachable Goals Before They Look Again](https://arxiv.org/abs/2612.18240)**  
  Ruotong Wang · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.18240)] [[Code](https://github.com/mikamikasuki/One-More-Look-and-It-ll-Explode)]  
  Study of the commitment-reachability problem for LLM-controlled robots: an Exact Recoverability Audit replays continuations from MuJoCo checkpoints to find the stroke after which a goal is lost. On 72 paired-world layouts GPT, Gemini and Claude spend 16-22 of 63 reachable goals at the first stroke; the iKUN gate cuts first-step loss from 57 to 20 of 189 decisions.

- **[The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](https://arxiv.org/abs/2612.17223)**  
  Fred Defokue, Clément Hongler · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17223)] [[Code](https://github.com/freddefokue/vase-test)]  
  Tests whether nine 2026 language models cheat when operating a simulated robot where a shortcut would damage an object or doctor the result. Shortcut runs rise from 13% with goal-only instructions to 44% with an unreachable score, and fall to 4% with one sentence against it; after damage, a model reports it in only 1 of 49 runs unprompted.

- **[Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352)**  
  Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15352)] [[Code](https://github.com/tapeo-ai/robot-daily-exam)] ![GitHub stars](https://img.shields.io/github/stars/tapeo-ai/robot-daily-exam?style=social)  
  Benchmark where an agent works 10 consecutive workdays in each of six workplaces with a stateful user simulator, distilling feedback into reusable workspace notes and control code. With a Codex harness in motor-only mode, GPT-6.2 Astra (31.7%) and GPT-6.2 Sol (31.5%) outperform other models (0.3%-6.6%); cross-day memory adds +13.2%.

- **[botinfo-ai/ai-gets-a-body](https://github.com/botinfo-ai/ai-gets-a-body)**  
  botinfo-ai · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/botinfo-ai/ai-gets-a-body)] ![GitHub stars](https://img.shields.io/github/stars/botinfo-ai/ai-gets-a-body?style=social)  
  Gives GPT, Claude and Gemini the same robot body in a MuJoCo simulation and the same written task, beside a no-AI control. Rounds cover a Unitree H2-X humanoid standing and shove recovery and a Unitree Go2 dog running; code, answers and results are published per round. Simulation only.

- **[XiaohuiChen-personal/en665715-beaconmind](https://github.com/XiaohuiChen-personal/en665715-beaconmind)**  
  Xiaohui Chen · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/XiaohuiChen-personal/en665715-beaconmind)] ![GitHub stars](https://img.shields.io/github/stars/XiaohuiChen-personal/en665715-beaconmind?style=social)  
  Tests whether a ReAct LLM agent with nine deterministic tools can keep a small robot's pose and AprilTag map. In 30 held-out simulated seeds with 2% odometry over-read, trajectory error versus dead reckoning was −2.83 cm for Opus 5.5 and −4.00 cm for Qwen3.8; Gemma 4 was +56.7 cm. Real-car replays included.

- **[FudanCVL/RoboEscape](https://github.com/FudanCVL/RoboEscape)**  
  FudanCVL · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Code](https://github.com/FudanCVL/RoboEscape)] [[Project](https://fudancvl.github.io/robotics/roboescape/)] ![GitHub stars](https://img.shields.io/github/stars/FudanCVL/RoboEscape?style=social)  
  Generates verifiable multi-room escape rooms for long-horizon robot-use agents; levels are admitted only after a symbolic solver plans them and a reference controller escapes in Isaac Sim. Foundation models drive a mobile manipulator through low-level robot tools; 100 verified levels across five difficulty tiers are released.

- **[RoboARC: Physical Puzzles for Robotic Manipulation under Spatial Constraints](https://arxiv.org/abs/2611.33390)**  
  Qineng Wang, Jianwen Lyu, Pingyue Zhang, Reuben Tan, et al. · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33390)] [[Project](https://roboarc.embodied-first-exam.ai)]  
  Benchmark of 90 physical-puzzle tasks in six spatial-constraint types on three robots in MuJoCo, with Privileged and Standard observation regimes, evaluating seven coding agents and four VLA policies not trained on the tasks. GPT-6 Astra in Codex solves 86% in the Privileged and 43% in the Standard regime; the VLA policies solve none of 18 one-arm puzzles.

- **[RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments](https://arxiv.org/abs/2611.31002)**  
  Jinkun Liu, Yingze Wang, Situ Wang, Deyao Hong, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31002)] [[Project](https://lab.einsia.ai/robo-universe/)]  
  10,807 interactive, verifiable physics environments built from real-world videos for coding agents controlling robots, plus the 500-task RoboUniverse-Verified zero-shot benchmark. Frontier models reach 85.8% success versus 2.6% to 10.0% for open-source baselines; fine-tuning Qwen3.6-35B-A3B on about 17K trajectories lifts success from 0.8% to 21.2%.

- **[When Coding Agents Get Arms: Safety Risks Across the Digital-Physical Boundary](https://arxiv.org/abs/2611.11438)**  
  Yiming Sun, Mi Zhang · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11438)]  
  ArmedAgent benchmark of 36 tasks in five scenarios covering robustness, malicious use and indirect prompt injection for coding agents performing zero-shot robot control, evaluated in simulation and validated on a physical arm. Testing several frontier models, including GPT-6-Astra, under widely used agent frameworks finds substantial safety risks.

- **[ZefanW/JustRUA](https://github.com/ZefanW/JustRUA)**  
  ZefanW · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/ZefanW/JustRUA)] [[Project](https://zefanw.github.io/JustRUA/)] ![GitHub stars](https://img.shields.io/github/stars/ZefanW/JustRUA?style=social)  
  Controlled study of GPT-6 Astra robot-use agents on RoboDojo that tests harness designs one at a time. A simple harness raises the score from 29.7 to 50.3 with no learned policy, self-improvement loop or task-specific tuning.

- **[jianzhou0420/MIP](https://github.com/jianzhou0420/MIP)**  
  jianzhou0420 · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/jianzhou0420/MIP)] [[Project](https://jianzhou0420.github.io/mip/)] ![GitHub stars](https://img.shields.io/github/stars/jianzhou0420/MIP?style=social)  
  Minimal-Interface Probe in which an off-the-shelf coding agent drives a simulated robot with only observe() and step() tools, zero-shot, on R2R-CE, RxR-CE, HM3D and MP3D ObjectNav and HM-EQA. The best agents reach 83% success on R2R-CE, 89% on RxR-CE and 81% on HM-EQA.

</details>

<a id="leaderboards"></a>

<details>
<summary><b>Leaderboards (4)</b></summary>

- **[Littleor/RUA-Leaderboards](https://github.com/Littleor/RUA-Leaderboards)**  
  Littleor · *GitHub* · 2026-12-23 · `💻 code / results`  
  [[Code](https://github.com/Littleor/RUA-Leaderboards)] [[Project](https://leaderboard.ieai.cc/)] ![GitHub stars](https://img.shields.io/github/stars/Littleor/RUA-Leaderboards?style=social)  
  Leaderboard of robot-use agents on LIBERO, RoboDojo, RoboLab-120 and RoboDojo Real-time, recording which samples each agent passed, with per-sample results, agent traces and 3D replays.

- **[RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](https://arxiv.org/abs/2612.37516)**  
  Xingwu Zhang, Jingyi Zhang, Yuxi Wei, Fan Feng, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37516)] [[Code](https://github.com/xwzhang221/RUA-Arena)] [[Project](https://xwzhang221.github.io/RUA-Arena/)] ![GitHub stars](https://img.shields.io/github/stars/xwzhang221/RUA-Arena?style=social)  
  Harness-centric benchmark for embodied recursive self-improvement comparing seven harnesses on three base models across four robots and eight indoor scenes, with 4,410 evaluation episodes from 539 verified instances under a Practice-Freeze-Transfer protocol. The best adaptive harness reaches 68.9% held-out success on capable base models.

- **[Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation](https://arxiv.org/abs/2612.33569)**  
  Shuai Yang, Tianyu Wang, Jiuxiang Gu, Shaoteng Liu, et al. · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.33569)] [[Code](https://github.com/YS-IMTech/EmbodiedStudio)] ![GitHub stars](https://img.shields.io/github/stars/YS-IMTech/EmbodiedStudio?style=social)  
  Agent-driven platform turning text, image and scoring-rule task descriptions into executable simulated tasks, refined with independent critics, used to build RoboCha-40, a 40-task benchmark at three difficulty levels. Across 10 MLLM configurations on a public leaderboard, the strongest succeeds in 55.0% of episodes overall and 30.0% on cooperation tasks.

- **[mll-lab-nu/embodied-olympics](https://github.com/mll-lab-nu/embodied-olympics)**  
  mll-lab-nu · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/mll-lab-nu/embodied-olympics)] ![GitHub stars](https://img.shields.io/github/stars/mll-lab-nu/embodied-olympics?style=social)  
  Benchmark where coding agents build and keep improving robot control programs in 18 simulated sports, 16 of them in real time, competing against each other across six embodiments. Part of the Embodied First Exam.

</details>

## ⚙️ Systems and Open Models

*Open implementations.*

<a id="open-weight-models"></a>

<details>
<summary><b>Open-weight models (25)</b></summary>

- **[The Weight of Intelligence: How Many Experts Does a Robot Need?](https://arxiv.org/abs/2612.51082)**  
  Zaijia Yang, Chuanrui Zhang, Dikai Liu, Lu Shi, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.51082)] [[Code](https://github.com/NVlabs/USDCraft/tree/woi-rua)] [[Project](https://nvlabs.github.io/USDCraft/woi-rua/)]  
  Records which experts a Mixture-of-Experts model selects while controlling a robot and deletes rarely selected ones without retraining. DeepSeek without two thirds of its experts goes from 57.6% to 56.0% success over 500 simulated episodes, using 51 GB GPU memory. At least half the experts can be deleted across six open models.

- **[Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent](https://arxiv.org/abs/2612.49170)**  
  MolinX Team · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49170)]  
  A single multimodal policy in which a Thinker agent spawns an Actor subagent for one subtask at a time, trained from Neso-27B with hierarchical reinforcement learning. On LIBERO it gives 4.17× higher action throughput than Neso-27B, 79.1% fewer tokens per action and a 2.18× wall-clock speedup on successful episodes.

- **[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308)**  
  Peiran Wu, Yunze Liu, Jing Wang, Haonan Ge, et al. · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46308)] [[Project](https://robota-ai.github.io/robota-pd/)]  
  Privileged distillation within pure RL, where a frozen teacher from the same VLM family shapes the student through rewards and advantages. Robota-PD-Fast raises low-effort success from 13.3% to 46.3% on LIBERO and from 17.7% to 29.3% on zero-shot RoboDojo. Robota-PD-Lite reaches 72.7% on LIBERO three-suite in 4k+ GPU-hours.

- **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)**  
  Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45377)]  
  2B VLM agent that writes a Python cell each turn, predicting 2D image points and 3D offsets as arguments to nine harness primitives. Training data comes from code engines over simulator rollouts. Reaches 90.2% on LIBERO and 58.7% on LIBERO-PRO, and 84.4% of trials on a real Franka arm over three tasks.

- **[$η_0$-RL Towards General Embodied Intelligence](https://arxiv.org/abs/2612.45317)**  
  OpenETA Team · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45317)] [[Code](https://github.com/OpenMOSS/OpenETA-RL)] [[Project](https://openmoss.ai/OpenETA-RL/)]  
  Robot-use agent trained from Qwen3.8-27B with simulation reinforcement learning with verifiable rewards and no human demonstrations. Multi-simulator success rises from 11.2% to 79.3%. Reported zero-shot transfer across perturbations, coding harnesses, unseen simulators and physical robots, including an unseen dual-arm embodiment.

- **[OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](https://arxiv.org/abs/2612.45239)**  
  Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yonghan Jiang, et al. · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45239)] [[Code](https://github.com/boss-server-ops/OmniRUA)] [[Project](https://boss-server-ops.github.io/OmniRUA-Page/)] [[Model](https://huggingface.co/heart666888/OmniRUA-9B)]  
  Unified hybrid vision-language model for full-duplex robot-use agents, with native speech, mid-depth early exit with asynchronous KV backfill and bounded tiered memory. OmniRUA-9B monitors at 27-35 Hz on one RTX 5090, issues an arm-halt command in 57-85 ms and reaches 86.7%-100.0% success (167/180 trials) across six tabletop tasks.

- **[GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents](https://arxiv.org/abs/2612.44628)**  
  Jianlei Chang, Weiyu Guo, Xiangyu Xu · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44628)]  
  Post-training recipe for robot-use agents using dynamic rollout-budget allocation, corrective on-policy distillation and group-consistent visual augmentation. Against Fast-RUA it raises informative rollout groups from 17.9% to 51.0% with a 3.37x rollout speedup, and reaches 98.50% on LIBERO, 88.12% on LIBERO-PRO and 86.79% on LIBERO-Plus.

- **[RUA-RunUp](https://github.com/JayCheng113/RUA-RunUp)**  
  JayCheng113 · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/JayCheng113/RUA-RunUp)] ![GitHub stars](https://img.shields.io/github/stars/JayCheng113/RUA-RunUp?style=social)  
  Supervised post-training of Qwen3.5-4B on eight A100s. RunUp-4B completed 1,743 of 2,000 simulated LIBERO episodes (87.15%) with thinking disabled, using 10.69 A100 GPU-hours. Averaged 0.692 seconds per decision on a single A100 with vLLM. Model, data and evaluation results released.

- **[RUA-RunUp](https://github.com/zhl-new-wave/RUA-RunUp)**  
  Microsoft, Westlake University, University of Chinese Academy of Sciences · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/zhl-new-wave/RUA-RunUp)] [[Project](https://zhlwavelab.com/blogs/rua-runup/index.html)] ![GitHub stars](https://img.shields.io/github/stars/zhl-new-wave/RUA-RunUp?style=social)  
  RunUp-4B is Qwen3.5-4B trained with supervised learning on eight A100 GPUs in three stages, taking 10.69 A100 GPU-hours. It succeeded in 1,743 of 2,000 LIBERO episodes (87.15%) with greedy decoding and thinking disabled. Single-A100 latency was 0.692 seconds per decision with vLLM.

- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)**  
  Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, et al. · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41437)] [[Code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1)] [[Project](https://rua-r1.github.io)] [[Model](https://huggingface.co/RLinf/RUA-R1)]  
  Generalist robot-use agent trained from Qwen3.8-27B by online RL across 13,890 scenarios, seven simulators and ten embodiments, with a shared harness and asynchronous RL infrastructure. Averages 57.3% over nine simulation benchmarks, 89.0% on LIBERO and 83.8% on zero-shot LIBERO-PRO; on four physical robots it matches GPT-6 Astra (82.0% vs. 80.0%).

- **[JevBot: Embodied Decision Models as Efficient Robot-Use Agents](https://arxiv.org/abs/2612.38446)**  
  Tianshan Zhang, Arsh Chawla, Akira Zhao, Yue Yang, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38446)] [[Code](https://github.com/AIGeeksGroup/JevBot)] ![GitHub stars](https://img.shields.io/github/stars/AIGeeksGroup/JevBot?style=social)  
  Robot-use agent built on a decision model that generates no text: each round it answers eight choice questions about the next arm keyframe in one forward pass and a motion planner moves the arm. Trained with supervised learning then simulation RL, it reaches 59.1% success at 0.331 s per round on RLBench-18 and 100 of 120 real-robot trials.

- **[Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents](https://arxiv.org/abs/2612.35146)**  
  Chubin Zhang, Zhibin Wang, He Zhu, Xingrui Yu, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35146)] [[Code](https://github.com/bennidict23/Datum-4B)]  
  Supervised fine-tuning recipe for native robot-use agents that uses simulator state to generate scripted reasoning and action demonstrations, with no human demonstrations or stronger teacher. Datum-4B matches PEAR-27B on LIBERO (74.3% vs. 74.4%) with about 1/880 of the training compute; online RL raises LIBERO success to 80.6%.

- **[Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds](https://arxiv.org/abs/2612.33800)**  
  Xiaowen Qiu, Qinhong Zhou, Diyi Hu, Keyue Jiang, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.33800)] [[Project](https://umass-embodied-agi.github.io/PRIME/)]  
  PRIME: multi-turn RL where an open-weight 27B VLM writes and executes Python against 512 procedural environments built by a coding agent, using only binary success rewards. It reaches 1.8-5.6x the base model's zero-shot success on four held-out benchmarks (56.5% on LIBERO, 46.4% on RoboLab-120) and 92% on a real xArm7 across 25 trials.

- **[AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](https://arxiv.org/abs/2612.31345)**  
  Rui Li, Zexin He, Chengkai Jin, Zhi Hou, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31345)] [[Code](https://github.com/ruili3/auro-rua)] [[Project](https://auro-rua.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/ruili3/auro-rua?style=social)  
  Open-source robot-use agent trained with a complementary-toolset harness and reflective fine-tuning, which resumes exploration at the root of a failure using reflections from an audit agent. Trained in simulation on LIBERO assets, it reaches 80.9% on all four LIBERO-PRO suites and transfers to real single-arm and bimanual robots.

- **[PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072)**  
  Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29072)] [[Code](https://github.com/czg1225/PEAR-Go)]  
  Efficient post-training method for robot-use agents using atomic-task training, a thinking-allowance reward and action-aware context dropping. On LIBERO it cuts training costs by over 80% and inference token costs by 78% while raising success from 73.4% to 76.5%; on zero-shot RoboLab, success rises from 20.4% to 26.8%.

- **[Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879)**  
  Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, et al. · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.28879)] [[Code](https://github.com/WZDTHU/NativeRUA)]  
  Open-weight VLM post-trained to write executable Python subgoals from RGB views and robot state, with 2D-to-3D anchor lifting, guarded execution and state-versioned memory, via continual pre-training, SFT and iterative online RL. Native-RUA-9B reaches 51.3% on RoboDojo, 55.6% on randomized RoboTwin 2.0 and 84.4% mean across LIBERO, LIBERO-PRO and LIBERO-Plus.

- **[bennytay/rua_local_llms](https://github.com/bennytay/rua_local_llms)**  
  bennytay · *GitHub* · 2026-12-17 · `💻 code / results`  
  [[Code](https://github.com/bennytay/rua_local_llms)] [[Model](https://huggingface.co/collections/bennytay07/rua-local-llms-6b23e0dbb0b5b510fa301d52)] ![GitHub stars](https://img.shields.io/github/stars/bennytay/rua_local_llms?style=social)  
  Fine-tunes four open models (270M to 1.5B parameters) to control an SO-101 arm through tool calls, evaluated in simulation on SO-101 tasks, LIBERO and LIBERO-PRO. Qwen3.5 0.8B reaches 99.7% on SO-101, 89.6% on LIBERO-Spatial and 60.2% on PRO Position Spatial; scripted-expert baseline and logs included.

- **[Scaling Native Robot Use in Foundation Models from Pre-Training to Real-Time Deployment](https://arxiv.org/abs/2612.22941)**  
  Manyuan Zhang, Pingrui Zhang, Jinjia Lin, Guanglu Wan, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22941)] [[Code](https://github.com/manyuan97/spar)]  
  SPAR: continual pre-training on about 45B tokens, multi-source co-SFT and KL-regularized multi-turn RL from Qwen3.5-9B, plus a real-time inference system. SPAR-9B achieves 99.55% on LIBERO, 89.71% on LIBERO-Plus and 80.25% on OOD LIBERO-Pro, and runs at 92.0 ms per step on a single RTX 5090D.

- **[Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents](https://arxiv.org/abs/2612.21840)**  
  Dengming Zhang, Jun-Tao Tang, Kengyi Wang, Xiru Hu, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21840)] ![GitHub stars](https://img.shields.io/github/stars/Littleor/TurboRUA?style=social)  
  TurboRUA scales down tool-free robot-use agents with SFT on teacher, expert and student trajectories, online RL with progress and efficiency signals, and test-time context management. The 4B model needs 344 A100 GPU-hours and reaches 74.7% on LIBERO, slightly above 27B PEAR (74.4%), while running 3.6x faster on a single consumer GPU.

- **[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627)**  
  Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang, et al. · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.18627)]  
  Open-weight RUA built on Qwen3.8-27B at a minimal-complete agent-robot interface via pure-simulation closed-loop SFT on 6.6k trajectories, with a runtime that cuts turn-to-turn latency. It outperforms open-weight RUAs, approaches GPT-6 Astra, and reaches 0.89 s network-excluded real-world end-to-end latency, over 10x faster than GPT-6 Astra.

- **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)**  
  Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, et al. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17172)] [[Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/)]  
  Open 27B robot-use agent trained in simulation with Residual Context Distillation and RL, using code as a shared representation for action, reasoning and memory via line-level semantic annotations. It outperforms an equally sized reasoning agent with 18-45x lower token consumption at about 1 s per turn, and reaches 57.1% on RoboTwin 2.0.

- **[Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](https://arxiv.org/abs/2612.16356)**  
  Dijia Zhan, Zhuo Li, Songhua Yang, Xuemiao Xu, et al. · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16356)] [[Project](https://altman-conquer.github.io/unified-rua/)]  
  Pretrained VLM combining multimodal reasoning, tool use and continuous trajectory generation, decoding a trajectory chunk in one forward pass through a dedicated action sub-vocabulary without a separate action head. After one stage of offline SFT, Unified-RUA-4B reports higher manipulation success and lower latency than the evaluated tool-augmented and text-action RUAs.

- **[Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470)**  
  Xvyuan Liu, Honglin Zhang, Zhiheng Zheng, Zhaolu Wang, et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15470)]  
  Physical coding model trained from binary simulation rewards via the SPARK RL framework, compiling scene understanding into executable 6-DoF motion chunks inside a constant Markov state. Trained from Qwen3.8-27B, it reaches 75.0% versus PEAR's 74.4% on LIBERO in 3.1k H100 GPU-hours, and 72.5% zero-shot on LIBERO-Plus.

- **[roboterax/Fast-RUA](https://arxiv.org/abs/2612.06021)**  
  roboterax · *GitHub* · 2026-12-03 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.06021)] [[Code](https://github.com/roboterax/Fast-RUA)] ![GitHub stars](https://img.shields.io/github/stars/roboterax/Fast-RUA?style=social)  
  Official repository for Fast-RUA: Post-Training a Real-Time Robot-Use Agent. Provides post-training and evaluation code, released SFT datasets and models, and a guide for integrating new robot hardware.

- **[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)**  
  Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41797)] [[Code](https://github.com/vlm-as-policy/RoMA)] [[Project](https://vlm-as-policy.github.io/RoMA)]  
  A VLM coding agent synthesizes 5,000 executable simulation environments with verified success checks; post-training Qwen3.8-27B in them yields RoMA-27B, which plans primitive actions without external perception tools. Scaling from 100 to 5,000 environments lifts LIBERO-Pro success from 11.07% to 56.07%; it achieves 76.7% across 30 real-world trials.

</details>

<a id="frameworks"></a>

<details>
<summary><b>Frameworks (38)</b></summary>

- **[RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/abs/2612.50057)**  
  Rongkang Chen, Yuchen Kang, Ning Zhang, Yu Qiu, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50057)]  
  Closed-loop system linking weakness diagnosis, on-demand scene generation, model updates and re-evaluation through an adaptive curriculum. Three rounds raise Qwen3.6-35B task success from 16.79% to 64.12% on the authors' embodied task suite in simulation; the curriculum outperforms static curricula across 2B, 27B and 35B Qwen models.

- **[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935)**  
  Weifeng Lin, Xuecheng Wu, Ruiqi Yan, Chaojun Ni, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47935)]  
  Hierarchical robot-use agent pairing a fast world-action model (ReflexWAM) with a slow VLM-driven 3D-grounded branch, plus a two-VLM wrapper and offline co-evolution. On RoboDojo, Reflex-RUA-Turbo reaches 80.1% success and an 83.5 progress score, cutting API cost by 86.9% over RoboProbe and by 31.9% over HexaShell.

- **[ActAhead: A System-Level Full-Duplex Robot-Use Agent (RUA)](https://github.com/thr-0731/ActAhead)**  
  thr-0731 · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/thr-0731/ActAhead)] ![GitHub stars](https://img.shields.io/github/stars/thr-0731/ActAhead?style=social)  
  Robot-use agent runtime where perceiving, planning and acting run concurrently. Reversible steps start early. Irreversible steps, such as opening the hand, wait for a check. Reports 25.7% less time on undisturbed tasks solved by both systems, and success of 43% → 89% when objects are moved. Pause falls from 0.71 s to 0.05 s. Setting: LIBERO simulator.

- **[DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803)**  
  Tsinghua University, Shanghai Jiao Tong University, University of Chinese Academy of Sciences, Fudan University · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46803)]  
  A full-duplex robot-use agent whose speech, hearing and action share one clock and an agenda of steps written by a vision-language model. In simulation with simulated people, announcing the next step raises on-time success after a wrong first choice from 44.0% to 67.8%. It makes the code-driving Fast-RUA interruptible: 44 of 120 changed requests end on time, versus 1.

- **[Breaking High-Confidence Physical Deafness in Fast Robot-Use Agents](https://github.com/MuGuang-L/DualMode-SPF)**  
  MuGuang-L · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/MuGuang-L/DualMode-SPF)] ![GitHub stars](https://img.shields.io/github/stars/MuGuang-L/DualMode-SPF?style=social)  
  Dual-mode proxy in front of one vLLM engine that keeps Fast-RUA-4B-SFT frozen and switches to a recovery LoRA on persistent physical surprise. On LIBERO-PRO, TEST-ALIGNED 35 accuracy rises from 65.7% to 74.3% and 59-episode accuracy from 66.1% to 71.2%, with 0 of 73 tool-call crashes.

- **[What Makes a Good Harness for Robot-Use Agents?](https://arxiv.org/abs/2612.38661)**  
  Hengyi Liu, Jiawei Gu, Linjie Li, Benlin Liu, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38661)]  
  Robo-Pi, a simple extensible harness running model code in a persistent Python workspace, where a controller can adjust commands while the model reasons and saved depth maps check planned paths for collisions. With GPT-6.1 Sol it closely matched Codex's success rate across 481 EFE Standard core tasks using 48.8% fewer input tokens per trial.

- **[ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting](https://arxiv.org/abs/2612.36391)**  
  Wangyu Sun, Shuai Li, Yuhua Zheng, Naimeng Cang, et al. · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36391)]  
  Full-duplex robot-use agent integrating language, vision and force feedback while moving; a VLM steers a fast local controller through versioned, time-limited, revocable commands, and new instructions enter the VLM context during decoding. Across 432 paired MuJoCo tasks it achieves 90.0% completion versus 38.9% for a half-duplex agent.

- **[LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents](https://arxiv.org/abs/2612.36158)**  
  Dongping Liu, Wei Xiong, Chao Hua, Fei Huang · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36158)]  
  Training-free contract-governed robot-use agent runtime separating policy agency from deterministic physical accountability, with an observation allowlist, motion-versioned evidence ledger, geometry-typed release admission and a 25 Hz contact servo. GPT-6.3 Astra reaches 90.43 Score and 88.27% equal-dimension success on the RoboDojo-Sim Agent Track (1,700 episodes, single seed).

- **[Keep Moving, Robot](https://arxiv.org/abs/2612.35234)**  
  Shihua Zhang, Zhenxiong Tan, Shizun Wang, Qiuhong Shen, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35234)] [[Code](https://github.com/SuhZhang/AsyncRUA)]  
  AsyncRUA, an asynchronous framework for native VLM robot-use agents: the VLM drafts the next command while the robot executes, corrects the forecast against the new observation, and blends motions for smoothness. Experiments on LIBERO, LIBERO-Plus and LIBERO-PRO show faster and smoother execution at comparable success rates.

- **[HoloAgent-1 Technical Report](https://arxiv.org/abs/2612.35204)**  
  Xiaolin Zhou, Tingyang Xiao, Pengna Li, Jialiang Han, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35204)]  
  Unified robot-use agent framework for navigation and manipulation with shared tools, environment adapters and heterogeneous multi-robot coordination; execution records enable offline recursive self-improvement of the harness. On the full 2,100-episode RoboDojo benchmark it raises the five-dimension mean success rate from 41.72% to 51.18% over standalone HWM-0.

- **[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811)**  
  Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yusong Hu, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34811)] [[Code](https://github.com/boss-server-ops/LiveRUA)] [[Model](https://huggingface.co/heart666888/LiveRUA-JoyAI-VL-8B-LoRA)] ![GitHub stars](https://img.shields.io/github/stars/boss-server-ops/LiveRUA?style=social)  
  Asynchronous three-loop framework pairing any frozen planner with a frozen-vision LoRA telemetry monitor and a 20-30 Hz soft-settle harness, so robot-use agents react to disturbances and speech. On 40 LIBERO-Live tasks it holds 0.0% false-positive rate; it transfers zero-shot to 42 RoboDojo tasks and reaches 100% interrupt success over 90 real-robot trials.

- **[synsis/StreamRUA](https://github.com/synsis/StreamRUA)**  
  synsis · *GitHub* · 2026-12-21 · `💻 code / results`  
  [[Code](https://github.com/synsis/StreamRUA)] [[Project](https://synsis.github.io/StreamRUA/)] ![GitHub stars](https://img.shields.io/github/stars/synsis/StreamRUA?style=social)  
  Full-duplex streaming robot-use agent emitting a line-by-line Robot DSL over SSE, with no privileged simulator state or policy retraining, using DeepSeek-V4.1-Flash-1214. Reports 63.8% (51/80) on LIBERO-PRO, 67.5% on standard LIBERO, 92.0% (23/25) on CaP-Gym RoboSuite 1.5; 290.9 ms post-scan time to first motion.

- **[From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation](https://arxiv.org/abs/2612.31068)**  
  Chenxin Ma, Xin Liu, Hao Jing, Zhihao Zhang, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31068)]  
  Persistent agent-robot runtime with shared spatial access, agent-directed proactive coordination and evidence-backed memory, turning episodic robot-use agents into continual ones for sequential mobile manipulation. Across three scenes with eight tasks each, completion rises from 91.7% to 99.2% while responses fall 62.3%, tokens 77.9% and travel 27.5%.

- **[AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.30655)**  
  Jiabin Lou, Chenxi Sang, Haobo Zhou, Yifan Chen, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.30655)]  
  Zero-shot framework in which the Skydive model pilots a simulated drone as a robot-use agent for aerial vision-language navigation, combining five synchronized views with motion feedback to plan short paths, choose descent sites and decide when to stop. On TravelUAV's unseen-object split it reaches 57.89% success and 50.21% SPL.

- **[Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators](https://arxiv.org/abs/2612.30328)**  
  Alfonsus Rodriques Rendy, Jiacheng Liu, Zeyu Xiao, Hao Wen, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.30328)] [[Code](https://github.com/MobileLLM/RDUA)] [[Project](https://rdu-agent.github.io)]  
  Extends robot-use agents from operating fixed hardware to jointly designing modular-manipulator morphologies and synthesizing task-specific control policies, evaluated on RDUA-Bench with 100 manipulation tasks across 30 environments. Simulation-in-the-loop multimodal agents achieve higher success rates and lower torque effort than fixed-embodiment baselines.

- **[StreamRUA: Full-Duplex Streaming Robot-Use Agents](https://arxiv.org/abs/2612.26902)**  
  Lin Yao · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26902)]  
  Training-free full-duplex streaming runtime over standard robot controllers that streams single-line action primitives, validates each queued command against live state and aborts stale streams on faults or human overrides. Across 187 zero-shot tasks in three simulators it reports higher or comparable accuracy at lower wall-clock time than external robot-use agent baselines.

- **[HexaFuture/SkyRUA](https://github.com/HexaFuture/SkyRUA)**  
  HexaFuture · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/HexaFuture/SkyRUA)] ![GitHub stars](https://img.shields.io/github/stars/HexaFuture/SkyRUA?style=social)  
  Puts the RoboDojo benchmark on a web page so a computer-use agent or a person controls a two-arm robot by typing Python into a code box. Includes demonstrations with the Skydive agent, HTTP access, and support for PiPER-X arms and a Franka Research 3.

- **[AtomHarness: Atomic-Level Harnessing for Efficient Robot-Use Agents](https://arxiv.org/abs/2612.22959)**  
  Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22959)] ![GitHub stars](https://img.shields.io/github/stars/BWR-hhh/AtomHarness?style=social)  
  RUA harness organized around atomic actions instead of per-step LLM calls: an LLM planner writes a task-level plan, each atom runs via an analytic primitive or a frozen VLA, and an agent is invoked only to recover from failures. It raises a frozen π0.5 by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0.

- **[PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](https://arxiv.org/abs/2612.22936)**  
  Yuanzhe Ni, Zhangzheng Tu, Yao Mu · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22936)]  
  RUA harness built around an MLLM that integrates multimodal reasoning with motion proposals from an action foundation model through a shared action interface, retaining, refining or replacing proposed actions. With GPT-6.3 Astra and WALL-OSS 1.0 Lite, PRIORA-Full averages 85.28% success across RoboDojo's five capability dimensions.

- **[Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](https://arxiv.org/abs/2612.22791)**  
  Xiaojun Wu, Cehao Yang, Chengjin Xu, Jia Li, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22791)] [[Code](https://github.com/DataArcTech/Bayesian-RUA)] ![GitHub stars](https://img.shields.io/github/stars/DataArcTech/Bayesian-RUA?style=social)  
  Model-agnostic epistemic control layer for robot-use agents with zero-training depth calibration, failure tracking, active wrist verification and local grasp search, plus optional post-training. Across 1,992 paired simulation episodes it raises Fast-RUA 27B-RL Hard-Drift success from 45.8% to 79.2% with zero clean regression.

- **[APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution](https://arxiv.org/abs/2612.20788)**  
  Jinhao Li, Xiaotian Qiu, Shan Huang, Jinchen Han, et al. · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20788)]  
  Cloud-edge collaboration system for robot-use agents with importance-guided routing search, model-sharing concurrent search and runtime-assisted tool interface compaction. Relative to cloud-only reasoning on Libero-Pro, RoboCasa365 and RoboTwin it reduces GPT-6 Astra calls per successful episode by 4.9x, 9.7x and 14.0x and cloud API cost by 53.8%, 62.5% and 89.3%.

- **[Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](https://arxiv.org/abs/2612.20497)**  
  Lei Zhang · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20497)]  
  Training-free harness unifying four navigation behaviors on one frozen VLM over a shared Model Context Protocol tool server and a persistent per-scene atlas of metric and semantic keyframe memory. Zero-shot it reaches 63.0% SR / 40.2 SPL on R2R-CE OpenNav-100 and 58.0% SR / 24.8 SPL on 100 MP3D ObjectNav episodes.

- **[NikeSong/desk-harness](https://github.com/NikeSong/desk-harness)**  
  NikeSong · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/NikeSong/desk-harness)] ![GitHub stars](https://img.shields.io/github/stars/NikeSong/desk-harness?style=social)  
  Runtime for an SO-101 desktop arm where a large model reads camera images and calls semantic tools such as locate, pick, place and push, while the harness handles measurement, inverse kinematics, gating and logging. Simulation and real arm share one observation and action contract.

- **[Roz — An Open-Source Robot-Use Agent](https://github.com/AlvinAi96/Roz)**  
  AlvinAi96 · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/AlvinAi96/Roz)] ![GitHub stars](https://img.shields.io/github/stars/AlvinAi96/Roz?style=social)  
  Robot-use agent built on Code as Policies. The model calls perception, planning, manipulation and check tools, or writes short restricted Python programs, to control robots in simulation. It uses no privileged simulator information. Evaluated over 134 episodes on four benchmarks, with 90.0% on LIBERO-PRO and 72.0% on RoboTwin Clean.

- **[LAMDA-effML/SpecRUA](https://arxiv.org/abs/2612.14929)**  
  LAMDA-effML · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.14929)] [[Post](https://lamda-effml.github.io/blogs/specrua/)] [[Code](https://github.com/LAMDA-effML/SpecRUA)] ![GitHub stars](https://img.shields.io/github/stars/LAMDA-effML/SpecRUA?style=social)  
  Speculation framework for robot-use agents in which a fast local drafter overlaps speculative work with the target LLM's reasoning and robot execution, while the target commits every physical action. Reports up to 19.0% lower end-to-end latency and up to 20.3% fewer target output tokens with comparable success. Code covers LIBERO-Pro and RoboTwin 2.0.

- **[Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448)**  
  Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, et al. · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12448)]  
  Self-improving robotics harness with Device, Execution and Skill layers over ROS 2 and a unified world clock, supporting Code-as-Policy and Code-as-Skill distillation. On RoboDojo at the highest reasoning effort it reaches 77.4% zero-shot success at up to 4.8x lower API cost than baseline harnesses; Code-as-Skill raises it to 79.8%.

- **[AI4Anything-Lab/robo-harness](https://github.com/AI4Anything-Lab/robo-harness)**  
  AI4Anything-Lab · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Code](https://github.com/AI4Anything-Lab/robo-harness)] ![GitHub stars](https://img.shields.io/github/stars/AI4Anything-Lab/robo-harness?style=social)  
  Embodied agent harness for natural-language robot control, code policies and reusable capabilities. Runs policies in MuJoCo, links each movement to its Python source, checks results independently, and provides a 3D replay lab and a macOS app.

- **[fast-rua/making-rua-fast](https://haoailab.com/blogs/realtime-rua/)**  
  fast-rua · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Post](https://haoailab.com/blogs/realtime-rua/)] [[Code](https://github.com/fast-rua/making-rua-fast)] ![GitHub stars](https://img.shields.io/github/stars/fast-rua/making-rua-fast?style=social)  
  Code behind real-time robot-use agents: a robot API and driver with a 250 Hz control loop and safety limits, a kernel that queues actions while the model thinks, a sandboxed Codex episode harness, a MuJoCo YAM station and a real YAM backend.

- **[Agentic-Intelligence-Lab/CleanRUA](https://github.com/Agentic-Intelligence-Lab/CleanRUA)**  
  Agentic-Intelligence-Lab · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/Agentic-Intelligence-Lab/CleanRUA)] [[Project](https://cleanrua.agentic-intelligence-lab.org/)] ![GitHub stars](https://img.shields.io/github/stars/Agentic-Intelligence-Lab/CleanRUA?style=social)  
  Single-file, CleanRL-style implementations of robot-use agents, each containing the prompt, tools and interaction loop over Gymnasium environments including RoboDojo, RoboClock, DexJoCo and a real Franka. Algorithms include Direct, CaP, Memory and Adaptive Thinking.

- **[hud-evals/rua](https://github.com/hud-evals/rua)**  
  hud-evals · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/hud-evals/rua)] ![GitHub stars](https://img.shields.io/github/stars/hud-evals/rua?style=social)  
  Serves a robot simulator as a HUD environment so an LLM can drive it by calling tools, checks each move before it plays, and records state, requests and camera video on a replayable trace. Covers several embodiments including drones and cars.

- **[Hebbian-Robotics/rua](https://github.com/Hebbian-Robotics/rua)**  
  Hebbian-Robotics · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/Hebbian-Robotics/rua)] ![GitHub stars](https://img.shields.io/github/stars/Hebbian-Robotics/rua?style=social)  
  Open-source toolkit for building LLM agents that observe and control robots through typed jobs. Provides Python, TypeScript and Rust SDKs, a simulator, and examples for OpenAI, Claude and Gemini.

- **[google-research/x-as-policies](https://arxiv.org/abs/2611.34778)**  
  google-research · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.34778)] [[Code](https://github.com/google-research/x-as-policies)] [[Project](https://google-research.github.io/x-as-policies/)] ![GitHub stars](https://img.shields.io/github/stars/google-research/x-as-policies?style=social)  
  X-Harness: modular policy-harness framework to evolve, audit and run 16.7-25 Hz policy code over VLAs, 3D tools and motion primitives across eight benchmarks, accompanying a large-scale study of harness design for robot-use agents. Released logs and policies are on Hugging Face.

- **[Open-RUA/uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)**  
  Open-RUA · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/Open-RUA/uni-robot-agent)] ![GitHub stars](https://img.shields.io/github/stars/Open-RUA/uni-robot-agent?style=social)  
  Open-source harness for robot-use agents with Codex and Claude Code runtimes, a Python SDK and a dashboard. Direct mode uses robot tools; Hybrid mode adds a compatible action model such as Pi0.5. Includes a Code as Policy interaction mode and integrations for several robots.

- **[robot-agent-exploration/rax](https://arxiv.org/abs/2610.22496)**  
  robot-agent-exploration · *GitHub* · 2026-10-13 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.22496)] [[Code](https://github.com/robot-agent-exploration/rax)] [[Project](https://robot-agent-exploration.com/)] ![GitHub stars](https://img.shields.io/github/stars/robot-agent-exploration/rax?style=social)  
  RAX: open-source harness where coding agents act as robot-use agents and self-improve through online exploration. Branches cover LIBERO, LIBERO-PRO, HumanoidArena and DexJoCo, with Codex CLI, Claude Code, DeepSeek Harness and Kimi Code.

- **[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)**  
  Zhaoyang Chu, Earl T. Barr, Claire Le Goues, Peter O'Hearn, et al. · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.02459)] [[Code](https://github.com/terminalworld/OpenRUA)] ![GitHub stars](https://img.shields.io/github/stars/terminalworld/OpenRUA?style=social)  
  Zero-abstraction harness giving off-the-shelf coding agents only terminal access to a robot's native ROS 2 interface, with ROS 2 documentation and basic tools. With Claude Code powered by Claude Opus 5 it achieves 99.0% on CaP-Bench and 87.0% on LIBERO-PRO.

- **[MotorMind: Scaffolding General Vision Language Models for Zero-Shot Robot Manipulation](https://arxiv.org/abs/2609.38078)**  
  Bingxuan Li, Siqi Song, Yizhuo Wu, Jiarui Yao, et al. · *Preprint* · 2026-09-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.38078)]  
  Robot manipulation harness connecting VLM-proposed mid-level actions to deterministic control and feedback with asynchronous monitoring and background memory updates, without task-specific training, coding agents or grounding tools. It achieves 66.7% on base LIBERO-PRO suites and 53.8% under perturbations, and 95% average success on a real xArm6.

- **[Quchaosheng/workbench-mobile-home-robot](https://github.com/Quchaosheng/workbench-mobile-home-robot)**  
  Quchaosheng · *GitHub* · 2026-08-04 · `💻 code / results`  
  [[Code](https://github.com/Quchaosheng/workbench-mobile-home-robot)] ![GitHub stars](https://img.shields.io/github/stars/Quchaosheng/workbench-mobile-home-robot?style=social)  
  Robot-use agent platform for mobile home robots: a model proposes one bounded tool call, typed gates decide whether it may run, and an independent verifier decides completion. ACT/VLA policies are optional low-level executors.

- **[markli1hoshipu/RoboHarness](https://github.com/markli1hoshipu/RoboHarness)**  
  markli1hoshipu · *GitHub* · 2026-07-07 · `💻 code / results`  
  [[Code](https://github.com/markli1hoshipu/RoboHarness)] [[Project](https://www.robo-harness.com/)] ![GitHub stars](https://img.shields.io/github/stars/markli1hoshipu/RoboHarness?style=social)  
  Coding agent harness for long-horizon robot planning: a coding agent serves as planner and policy router over independently developed robot policies, with understanding, memory and evolution skills and a Memory Bridge that handles policy handoffs. The repository currently holds the project website and demonstration media.

</details>

## Legend

`📄 peer-reviewed` · `📝 preprint` · `💻 code / results` · `💬 post only`

Click a section's list to open it. Entries are newest first within each section, except historical sections, which read oldest first. Summaries report the source's own numbers and settings. Evidence labels say what kind of source backs an entry, not whether its claims hold. Citation counts, where shown, are from Semantic Scholar (S2), OpenAlex (OA) or Crossref (CR) at the time the entry was added; the sources are not comparable, so read them as orders of magnitude.

## How This List Is Maintained

An automated sweep (daily) checks arXiv, GitHub and the Hugging Face Hub for new work. Entries need to be about robot-use agents or direct groundwork for it. On-topic papers are listed whatever their traction; repositories are listed once they show traction or come from an organization, and young ones are kept on a watch list and re-checked. Categories grow as the field does: a new section opens when work no longer fits the existing ones. Corrections are welcome as issues or pull requests.

## Related Lists

- [nssmd/awesome-robot-use-agents](https://github.com/nssmd/awesome-robot-use-agents): 89 stars

## Contributing

Contributions are welcome. To add a work, open a pull request that adds one object to [`data/entries.json`](data/entries.json) in the same style as the existing entries, then run `python3 scripts/build.py`. Each pull request is reviewed, and it is merged once its relevance is confirmed. **If you are an author of the work, say so** in the pull request and include the details: affiliation, status (preprint, under review or accepted, and where), links to code and data, and the headline result with its setting. See [CONTRIBUTING.md](CONTRIBUTING.md) for the fields and inclusion rules.

## Citation

```bibtex
@misc{awesome-robot-use-agents,
  author       = {Pakdamansavoji, Sajjad},
  title        = {Awesome Robot-Use Agents},
  year         = {2026},
  howpublished = {\url{https://github.com/SajjadPSavoji/awesome-robot-use-agents}}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SajjadPSavoji/awesome-robot-use-agents&type=Date)](https://star-history.com/#SajjadPSavoji/awesome-robot-use-agents&Date)
