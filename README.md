# Awesome Dexterous Hand

> A curated list of **dexterous / multi-fingered robotic hands**: hardware, software, simulation, datasets, learning (RL/IL/VLA), teleoperation, and tactile sensing.

## Contents

- [Hardware — Commercial Hands](#hardware--commercial-hands)
  - [Anthropomorphic 5-Finger Hands](#anthropomorphic-5-finger-hands)
  - [Multi-Finger Research Hands & Grippers](#multi-finger-research-hands--grippers)
  - [Humanoid-Integrated Hands](#humanoid-integrated-hands)
- [Hardware — Open-Source / DIY Hands](#hardware--open-source--diy-hands)
- [Hand Models (URDF / MJCF)](#hand-models-urdf--mjcf)
- [Companies](#companies)
- [Software, Drivers & ROS](#software-drivers--ros)
- [Simulation](#simulation)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Learning for Dexterity](#learning-for-dexterity)
- [In-Hand Manipulation](#in-hand-manipulation)
- [Teleoperation & Retargeting](#teleoperation--retargeting)
- [Tactile Sensing](#tactile-sensing)
- [Grasp Synthesis & Planning](#grasp-synthesis--planning)
- [Surveys & Reviews](#surveys--reviews)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

---

## Hardware — Commercial Hands

### Anthropomorphic 5-Finger Hands

| Hand | Maker | DOF / Actuators | Notes |
|------|-------|-----------------|-------|
| [Shadow Dexterous Hand](https://shadowrobot.com/dexterous-hand-series/) | Shadow Robot (UK) | 24 DOF (20 active) | Research standard. Pneumatic & electric models; 4 joints per finger + 5-joint thumb. |
| [Allegro Hand V4 / V5](https://www.allegrohand.com/) | Wonik Robotics (KR) | 16 DOF (V4) / 9·16 DOF (V5) | Most widely used research hand. Per-joint torque sensing, rich ROS support. |
| [Schunk SVH](https://robots.ros.org/schunk-svh/) | SCHUNK (DE) | 9 drives / 5 fingers | Servo-electric 5-finger hand with integrated control electronics. |
| [DG-5F (Delto)](https://en.tesollo.com/dg-5f) | TESOLLO (KR) | 20 DOF (5×4) | Flagship 5-finger hand; four independently driven joints per finger. ros2_control, MoveIt 2 & Isaac Sim support. |
| [DG-5F-S](https://en.tesollo.com/dg-5f-s) | TESOLLO (KR) | 20 DOF / 15 DOF | Compact human-scale hand for humanoids (<1 kg), fingertip F/T sensing. Debuted at CES 2026, commercialized in 2026. |
| [Inspire Dexterous Hand](https://en.inspire-robots.com/product-category/the-dexterous-hands) | Inspire Robots (CN) | 6 DOF / 12 motors | Micro linear-servo drive, hybrid force-position control, 0.2 mm precision. |
| [Wuji Hand](https://humanoid.guide/product/wuji-hand/) | Wuji Tech (CN) | 20 active DOF | ~400 g, ~15 N fingertip force. Entering mass production for humanoids. |
| [SharpaWave](https://www.sharpa.com/) | Sharpa (SG) | 22 DOF | Human-scale hand with dense visuo-tactile fingertips. |
| [Unitree Dex5-1](https://www.unitree.com/Dex5-1) | Unitree (CN) | 20 DOF (16 active) | 5-finger hand for Unitree humanoids; optional tactile arrays. |
| [XHand1](https://www.robotera.com/en/) | RobotEra (CN) | 12 DOF | Fully direct-driven (gear) 5-finger hand with fingertip tactile sensing. |
| [Linker Hand](https://www.linkerbot.cn/) | Linkerbot (CN) | varies by model | Linkage- and tendon-driven 5-finger series (L10 / L20 / O6 …). [ROS 2 SDK](https://github.com/linker-bot/linkerhand-ros2-sdk) |
| [Ability Hand](https://www.psyonic.io/ability-hand) | PSYONIC (US) | 6 actuated DOF | Bionic hand with touch feedback, widely reused on humanoids. [API](https://github.com/psyonicinc/ability-hand-api) |
| [qb SoftHand](https://qbrobotics.com/) | qbrobotics (IT) | 19 joints / 1 motor | Synergy-based soft underactuated hand (Pisa/IIT SoftHand lineage). |
| [Mimic Hand M1](https://www.mimicrobotics.com/) | Mimic Robotics (CH) | 15 active DOF / 21 joints | Tendon-driven industrial hand with fingertip normal/shear sensing (2026). |

### Multi-Finger Research Hands & Grippers

| Hand | Maker | DOF | Notes |
|------|-------|-----|-------|
| [DG-3F / DG-3F-M (Delto)](https://www.therobotreport.com/3-finger-robotic-gripper-now-available-from-tesollo-in-north-america/) | TESOLLO (KR) | 12 DOF (3×4) | 3-finger gripper. Individual joint servo control; pinch/parallel/envelop modes; embedded grasping. |
| [DG-4F (Delto)](https://en.tesollo.com/) | TESOLLO (KR) | 4-finger | Delto 4-finger model. |
| [Unitree Dex3-1](https://www.unitree.com/Dex3-1) | Unitree (CN) | 7 DOF | 3-finger force-controlled hand for the G1 humanoid. |
| [DexH13](https://paxini.com/) | PaXini (CN) | 13 DOF / 4 fingers | Tactile-dense 4-finger hand built around PaXini tactile sensors. |
| [ROBOTIS RH-P12-RN](https://emanual.robotis.com/docs/en/platform/rh_p12_rn/) | ROBOTIS (KR) | 1 DOF adaptive | 2-finger adaptive gripper. Dynamixel 2.0 / RS-485, torque & current-based control. |
| [DLR Hand II / DLR-HIT Hand](https://www.dlr.de/en/rm/research/robotic-systems/hands) | DLR (DE) | multi-joint | Classic research-hand lineage. |
| [Utah/MIT Dextrous Hand](https://en.wikipedia.org/wiki/Dexterous_hand) | Utah/MIT | tendon-driven | Historical reference design. |

### Humanoid-Integrated Hands

| Hand | Robot / Maker | DOF | Notes |
|------|---------------|-----|-------|
| [Optimus Hand (Gen-3)](https://www.basenor.com/blogs/news/tesla-optimus-gen-3-hand-patents-revealed-25-actuators-22-dof) | Tesla | 22 DOF / 25 actuators | Tendon-driven; motors + ball screws in the forearm; 3-DOF wrist. |
| [NEO Hand](https://www.1x.tech/) | 1X | 22 DOF + 3-DOF wrist | Tendon-driven hand with tactile sensing of pressure, contact location and shear (2026). |
| [Figure / Clone / 1X, etc.](https://humanoid.guide/hands/) | Humanoid OEMs | varies | See humanoid.guide for spec comparisons. |

> Compare 70+ models: [humanoid.guide/hands](https://humanoid.guide/hands/)

---

## Hardware — Open-Source / DIY Hands

- [LEAP Hand](https://leaphand.com/) — Low-cost (<$2,000), direct-drive 16-DOF hand. Open-sources URDF, assembly guide, ROS/Python API, human-to-hand mapping, and an Isaac Gym environment. [paper](https://arxiv.org/pdf/2309.06440)
- [ORCA Hand](https://www.orcahand.com/) — Open-source 17-DoF tendon-driven hand with integrated tactile sensors (<2,000 CHF). [paper](https://arxiv.org/abs/2504.04259) · [code](https://github.com/orcahand/orca_core) · [2026 platform paper](https://arxiv.org/abs/2606.14561) (MIT-licensed stack with LeRobot integration)
- [RUKA](https://ruka-hand.github.io/) — Tendon-driven, 3D-printed humanoid hand with learned controllers (<$1,300). [code](https://github.com/ruka-hand/RUKA) · [Ruka-v2](https://ruka-hand-v2.github.io/) adds a 2-DoF wrist and finger abduction (2026).
- [CRAFT Hand](https://craft-hand.github.io/) — Tendon-driven hand with hybrid hard-soft compliance; <$600, 800 g (2026). [paper](https://arxiv.org/abs/2603.12120)
- [Amazing Hand](https://github.com/pollen-robotics/AmazingHand) — Pollen Robotics' 8-DOF, 4-finger, fully 3D-printable low-cost hand.
- [Aero Hand Open](https://github.com/Chestnut-Robotics/aero-hand-open) — TetherIA's open-source tendon-driven hand; MJCF available in MuJoCo Menagerie.
- [HOPEJr](https://github.com/TheRobotStudio/HOPEJr) — Open-source DIY humanoid arm with a dexterous hand (LeRobot-compatible).
- [BiDexHand](https://arxiv.org/abs/2504.14712) — Open-source 16-DoF cable-driven biomimetic hand.
- [GEX](https://arxiv.org/abs/2506.04982) — Fully-actuated 11-DoF hand paired with an exoskeleton glove; designs and firmware open-sourced.
- [DexHand](https://www.dexhand.org/) — Open-source dexterous humanoid hand as a low-cost R&D platform.
- [HRI Hand](https://www.hardware-x.com/article/S2468-0672(20)30009-2/fulltext) — Open-source anthropomorphic robot hand system (HardwareX).
- [DOGlove](https://arxiv.org/html/2502.07730v1) — Low-cost, open-source haptic force-feedback glove for teleoperation & data collection.

---

## Hand Models (URDF / MJCF)

- [dex-urdf](https://github.com/dexsuite/dex-urdf) — Collection of high-quality URDF models for dexterous hands and objects.
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) — Curated high-quality MJCF models, including several dexterous hands (Shadow Hand, Shadow DEX-EE, Allegro, LEAP, Aero Hand Open).
- [tesollo_model](https://github.com/tesollodelto/tesollo_model) — URDF, USD and MJCF models for TESOLLO hands and grippers.
- [robot_descriptions.py](https://github.com/robot-descriptions/robot_descriptions.py) — One-line access to 200+ robot descriptions (many hands) from Python.

---

## Companies

- [TESOLLO](https://en.tesollo.com/) (KR) — Delto Gripper series (DG-3F/4F/5F), dexterous hands for humanoids.
- [Wonik Robotics](https://www.allegrohand.com/) (KR) — Allegro Hand.
- [ROBOTIS](https://www.robotis.us/) (KR) — RH-P12-RN, Dynamixel actuators.
- [Shadow Robot](https://shadowrobot.com/) (UK) — Shadow Dexterous Hand.
- [SCHUNK](https://schunk.com/) (DE) — SVH 5-finger hand.
- [Inspire Robots](https://en.inspire-robots.com/) (CN) — Dexterous hand lineup.
- [Sharpa](https://github.com/sharpa-robotics) (SG) — SharpaWave dexterous hand ([blog](https://mikekalil.com/blog/singapore-sharpa-sharpawave-robotic-hand/)).
- [Wuji Tech](https://github.com/wuji-technology) (CN) — Wuji Hand.
- [Unitree](https://www.unitree.com/) (CN) — Dex3-1 / Dex5-1 hands for its humanoids.
- [Linkerbot](https://www.linkerbot.cn/) (CN) — Linker Hand series.
- [RobotEra](https://www.robotera.com/en/) (CN) — XHand1.
- [PaXini](https://paxini.com/) (CN) — Tactile sensors and DexH13 hand.
- [DexRobot](https://www.dex-robot.com/en) (CN) — DexHand021; DexCanvas dataset.
- [BrainCo](https://www.brainco.tech/) (CN) — Revo dexterous hands.
- [OYMotion](https://www.oymotion.com/en) (CN) — ROHand.
- [PSYONIC](https://www.psyonic.io/ability-hand) (US) — Ability Hand.
- [Sarcomere Dynamics](https://www.sarcomeredynamics.com/) (CA) — ARTUS hands.
- [Tacta Systems](https://www.tactasystems.com/) (US) — Tacta Hand (3- and 5-finger) with a skill-capture glove (2026).
- [Mimic Robotics](https://www.mimicrobotics.com/) (CH) — Mimic Hand M1.
- [qbrobotics](https://qbrobotics.com/) (IT) — qb SoftHand.
- [Clone Robotics](https://clonerobotics.com/) (PL) — Artificial-muscle musculoskeletal hand.

---

## Software, Drivers & ROS

- [tesollo_ros2](https://github.com/tesollodelto/tesollo_ros2) — TESOLLO ROS 2 drivers and control packages for all DG hands/grippers: ros2_control, MoveIt 2, Gazebo, SDK integration. [docs](https://tesollodelto.github.io/tesollo_ros2/) · per-model repos such as [dg5f_ros2](https://github.com/tesollodelto/dg5f_ros2) (incl. MANUS glove retargeting) and [dg5f_s_ros2](https://github.com/tesollodelto/dg5f_s_ros2).
- [dg_hardware](https://github.com/tesollodelto/dg_hardware) — Unified ros2_control hardware interface for TESOLLO hands (effort control, F/T sensors, GPIO, automatic model detection).
- [delto_m_ros2](https://github.com/tesollodelto/delto_m_ros2) — Earlier TESOLLO Delto-M (DG3F/4F/5F) ROS 2 package. ros2_control, Ignition Gazebo, Isaac Sim, `dg_msgs`, SDK bridge. ROS 2 Humble/Jazzy. (BSD-3)
- [allegro_hand_ros2_v4](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v4) / [v5](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v5) — Official Wonik Allegro Hand ROS 2 stacks.
- [LEAP_Hand_API](https://github.com/leap-hand/LEAP_Hand_API) — Python / ROS API for LEAP Hand.
- [orca_core](https://github.com/orcahand/orca_core) — Core Python controller for the ORCA Hand.
- [linkerhand-ros2-sdk](https://github.com/linker-bot/linkerhand-ros2-sdk) — Linker Hand ROS 2 SDK.
- [robotis_hand](https://github.com/ROBOTIS-GIT/robotis_hand) — Official ROBOTIS hand ROS packages (RH-P12-RN, Dynamixel-based). See also [robots.ros.org](https://robots.ros.org/rh-p12-rn/).
- [Shadow Robot ROS stack](https://github.com/shadow-robot) — `sr_interface` and related Shadow Hand ROS packages.
- [ros2_control](https://control.ros.org/) — Standard hardware-abstraction framework.

---

## Simulation

- [Isaac Lab / Isaac Gym](https://developer.nvidia.com/isaac/lab) — GPU-parallel large-scale RL; the de-facto standard for dexterous manipulation learning. [code](https://github.com/isaac-sim/IsaacLab) · [IsaacGymEnvs](https://github.com/isaac-sim/IsaacGymEnvs) (classic Shadow/Allegro in-hand tasks)
- [MuJoCo](https://mujoco.org/) — Soft-contact modeling; widely used for in-hand manipulation research.
- [MuJoCo HAPTIX](https://vikashplus.github.io/Projects/haptixVR/haptix_humanoids15.pdf) — VR system for hand manipulation.
- [Tacmap](https://arxiv.org/html/2602.21625) — High-fidelity tactile simulation integrated into Isaac Lab & MuJoCo.
- [Orbit](https://isaac-orbit.github.io/) — Unified robot-manipulation simulation framework (the predecessor of Isaac Lab).
- [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) — GPU-accelerated (MJX) sim-to-real environments from the MuJoCo team, including LEAP Hand in-hand tasks.
- [ManiSkill](https://github.com/mani-skill/ManiSkill) — GPU-parallelized manipulation simulator & benchmark with dexterous-hand tasks.
- [Genesis](https://github.com/Genesis-Embodied-AI/genesis-world) — General-purpose physics platform for robotics & embodied-AI learning.
- [Newton](https://github.com/newton-physics/newton) — Open-source GPU-accelerated physics engine built on NVIDIA Warp.
- [TacSL](https://arxiv.org/abs/2408.06506) — GPU-based visuotactile sensor simulation and learning library (Isaac).
- [TACTO](https://github.com/facebookresearch/tacto) — Simulator for vision-based tactile sensors.
- [tesollo_sim](https://github.com/tesollodelto/tesollo_sim) / [tesollo_sensor_lab](https://github.com/tesollodelto/tesollo_sensor_lab) — TESOLLO hand simulation assets and tactile-sensor simulation modules for Isaac Lab / Isaac Sim.
- [delto_mujoco](https://github.com/tesollodelto/delto_mujoco) — MuJoCo models for TESOLLO Delto grippers.
- [newton_ros](https://github.com/vybhav-ibr/newton_ros) — Bridge connecting the Newton simulator to ROS 2.

---

## Datasets & Benchmarks

- [Bi-DexHands / DexterousHands](https://github.com/PKU-MARL/DexterousHands) — Isaac Gym bimanual Shadow Hand benchmark. 20+ tasks, 40k+ FPS over 2,048 parallel envs, single/multi-agent RL (PPO→MAPPO), 2,000+ YCB & SAPIEN objects. (Apache-2.0)
- [DexGraspNet](https://github.com/PKU-EPIC/DexGraspNet) — 1.32M grasps over 5,355 objects, validated in Isaac Gym; synthesis pipelines for Allegro & MANO. [paper](https://arxiv.org/pdf/2210.02697)
- [GraspXL](https://github.com/zdchan/graspxl) — Objective-driven grasping motions for 500k+ objects across diverse hands (MANO, Allegro).
- [GenDexGrasp](https://github.com/tengyu-liu/GenDexGrasp) — Grasp generation that generalizes across multi-fingered hands via contact-map matching (MultiDex dataset).
- [DexFuncGrasp](https://github.com/hjlllll/DexFuncGrasp) — Functional grasp dataset (AAAI 2024); 12 categories, 14k+ grasp poses.
- [MultiGripperGrasp](https://irvlutd.github.io/MultiGripperGrasp/) — 30.4M grasps from 11 grippers (two-finger → five-finger + human hand) over 345 objects.
- [DexCanvas](https://github.com/dexrobot/dexcanvas) — Large-scale dataset bridging human demonstrations and robot learning for dexterous manipulation. [paper](https://arxiv.org/abs/2510.15786)
- [EgoDex](https://github.com/apple/ml-egodex) — Apple large-scale egocentric video dataset for dexterous manipulation. [paper](https://arxiv.org/abs/2505.11709)
- [OpenEgo](https://arxiv.org/abs/2509.05513) — Large-scale multimodal egocentric dataset for dexterous manipulation.
- [DexCap](https://dex-cap.github.io/) — Portable mocap data-collection system for dexterous manipulation. [code](https://github.com/j96w/DexCap)
- [GigaHands](https://ivl.cs.brown.edu/research/gigahands.html) — Massive annotated dataset of bimanual hand activities. [paper](https://arxiv.org/abs/2412.04244)
- [RP1M / RoboPianist](https://rp1m.github.io/) — 1M-motion bimanual dexterous piano-playing dataset. [code](https://github.com/google-research/robopianist)
- [Dex1B](https://arxiv.org/abs/2506.17198) — One billion synthetic demonstrations for dexterous manipulation.
- [DexMimicGen](https://dexmimicgen.github.io/) — Automated data generation for bimanual dexterous manipulation. [code](https://github.com/NVlabs/dexmimicgen)
- [DexYCB](https://arxiv.org/abs/2104.04631) — Benchmark for capturing hand grasping of objects.
- [OakInk2](https://arxiv.org/abs/2403.19417) — Bimanual hand-object manipulation dataset for complex task completion.
- [ARCTIC](https://arxiv.org/abs/2204.13662) — Dexterous bimanual hand-object manipulation dataset with articulated objects.
- [RealDex](https://arxiv.org/abs/2402.13853) — Real-robot dexterous grasping dataset with human-like grasp motions.
- [HRDexDB](https://arxiv.org/abs/2604.14944) — 4D dexterous grasping dataset across human and multiple robot embodiments (2026).
- [DexViTac](https://arxiv.org/abs/2603.17851) — Portable capture of human visuo-tactile-kinematic demonstrations for contact-rich dexterous manipulation (2026).
- [TactiDex](https://arxiv.org/abs/2607.09190) — Real-world tactile-guided benchmark for human-like dexterous manipulation (2026).
- [robopaper-atlas](https://github.com/gisbi-kim/robopaper-atlas) — Searchable database of 80k+ robotics papers.

---

## Learning for Dexterity

- [LeRobot](https://github.com/huggingface/lerobot) — Hugging Face end-to-end learning stack making robotics AI more accessible.
- [UniDex](https://github.com/unidex-ai/UniDex) — [CVPR 2026] Robot foundation suite for universal dexterous hand control from egocentric human videos (50k+ trajectories across 8 hands). [page](https://unidex-ai.github.io/)
- [EgoScale](https://arxiv.org/abs/2602.16710) — Scaling dexterous manipulation by pretraining a VLA on 20k+ hours of egocentric human video (2026).
- [Being-H0](https://beingbeyond.github.io/Being-H0) — Dexterous VLA pretrained from large-scale human videos.
- [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) — NVIDIA foundation model for generalist humanoid robots, including dexterous-hand embodiments.
- [DexUMI](https://dex-umi.github.io/) — Using the human hand as a universal manipulation interface via a wearable exoskeleton. [code](https://github.com/real-stanford/DexUMI)
- [RealDexUMI](https://arxiv.org/abs/2606.06033) — Wearable universal manipulation interface for dexterous robot learning (2026).
- [DexWild](https://dexwild.github.io/) — In-the-wild human interaction data for generalizable dexterous policies. [code](https://github.com/dexwild/dexwild)
- [DEXOP](https://dex-op.github.io/) — A device for robotic transfer of dexterous human manipulation.
- [ManipTrans](https://maniptrans.github.io/) — [CVPR 2025] Bimanual dexterous manipulation transfer via residual learning. [code](https://github.com/ManipTrans/ManipTrans)
- [DexMachina](https://project-dexmachina.github.io/) — Functional retargeting for bimanual dexterous manipulation. [code](https://github.com/MandiZhao/dexmachina)
- [Video2Sim2Real](https://arxiv.org/abs/2606.08828) — Full-stack autonomous dexterous skill acquisition from a single human video (2026).
- [Sim-to-Real RL for Vision-Based Dexterous Manipulation on Humanoids](https://arxiv.org/abs/2502.20396) — [CoRL 2025] Practical recipe for vision-based sim-to-real dexterity.
- [Closing the Reality Gap](https://arxiv.org/abs/2601.02778) — Zero-shot sim-to-real deployment for force-based dexterous grasping and manipulation (2026).
- [DextrAH-RGB](https://dextrah-rgb.github.io/) — Visuomotor policies to grasp anything with dexterous hands (RGB input, sim-to-real).
- [DexterityGen](https://arxiv.org/abs/2502.04307) — Foundation low-level controller for dexterous hands.
- [DexPoint](https://github.com/yzqin/dexpoint-release) — [CoRL 2022] Generalizable point-cloud RL for sim-to-real dexterous manipulation.
- [tesollo_rl](https://github.com/tesollodelto/tesollo_rl) — RL demo for the TESOLLO DG-5F (cylinder rotation) with sim-to-real deployment.
- [Catch It](https://github.com/hang0610/Catch_It) — [ICRA 2025] Learning to catch objects in flight with mobile dexterous hands.
- [HumanEgo](https://github.com/TX-Leo/HumanEgo) — Zero-shot robot learning from minutes of human egocentric video.
- [humanoid-touch-dream](https://github.com/chrisyrniu/humanoid-touch-dream) — Humanoid tactile learning system.
- [3D Diffusion Policy (DP3)](https://github.com/YanjieZe/3D-Diffusion-Policy) — [RSS 2024] 3D visuomotor policy strong on bimanual dexterous manipulation & cluttered grasping.
- [Language Conditioned Multi-Finger Dexterous Manipulation](https://arxiv.org/abs/2410.14022) — VLA + diffusion-policy controller switching for language-driven control of an anthropomorphic hand (2024).
- [Learning Complex Dexterous Manipulation with Deep RL and Demonstrations](https://vikashplus.github.io/Projects/RLwithDemo/RLwithDemo.pdf) — Foundational RL + demos paper.

---

## In-Hand Manipulation

- [Learning Dexterous In-Hand Manipulation (Dactyl)](https://arxiv.org/abs/1808.00177) — OpenAI's landmark sim-to-real cube reorientation with a Shadow Hand; followed by [Solving Rubik's Cube with a Robot Hand](https://arxiv.org/abs/1910.07113).
- [HORA](https://haozhi.io/hora/) — [CoRL 2022] In-hand object rotation via rapid motor adaptation. [code](https://github.com/HaozhiQi/hora)
- [Visual Dexterity](https://taochenshh.github.io/projects/visual-dexterity) — In-hand reorientation of novel and complex object shapes.
- [Lessons from Learning to Spin "Pens"](https://penspin.github.io/) — Sim-to-real pen spinning. [code](https://github.com/HaozhiQi/penspin)
- [AnyRotate](https://arxiv.org/abs/2405.07391) — Gravity-invariant in-hand object rotation with sim-to-real touch.
- [Robot Synesthesia](https://arxiv.org/abs/2312.01853) — In-hand manipulation with visuotactile sensing.
- [From Simple to Complex Skills: In-Hand Object Reorientation](https://arxiv.org/abs/2501.05439) — Progressive RL + sim2real for in-hand reorientation (2025).
- [In-Hand Manipulation of Articulated Tools with Sim-to-Real Transfer](https://arxiv.org/abs/2509.23075) — RL for articulated-tool manipulation (2025).
- [DexReMoE](https://arxiv.org/abs/2508.01695) — In-hand reorientation of general objects via mixtures of experts (2025).
- [Visuomotor Diffusion for In-Hand Manipulation](https://arxiv.org/abs/2503.02587) — Multifingered in-hand manipulation with diffusion (e.g., unscrewing a lid, Allegro Hand), 2025.

---

## Teleoperation & Retargeting

- [dex-retargeting](https://github.com/dexsuite/dex-retargeting) — Retargeting optimizers translating human hand motion to robot hand motion (includes a DexPilot optimizer; powers AnyTeleop).
- [AnyTeleop](https://anyteleop.com/) — General vision-based dexterous arm-hand teleoperation system (RSS 2023).
- [DexPilot](https://sites.google.com/view/dex-pilot) — Vision-based teleoperation of a dexterous robot hand-arm system.
- [ACE](https://ace-teleop.github.io/) — Cross-platform visual-exoskeleton system for low-cost dexterous teleoperation (2024).
- [Bunny-VisionPro](https://github.com/Dingry/BunnyVisionPro) — Real-time bimanual dexterous teleoperation (Apple Vision Pro) for imitation learning (2024).
- [Bimanual Dexterity (Bidex)](https://bidex-teleop.github.io/) — Teleoperation-based learning for complex bimanual tasks (2024).
- [ByteDexter Teleop](https://arxiv.org/abs/2507.03227) — Teleoperation of a 20-DoF hand via human motion retargeting (2025).
- [MocapRobot](https://rureadyo.github.io/MocapRobot/) — Transferring human hand skills to robot manipulation (2025).
- [dex-hand-teleop](https://github.com/yzqin/dex-hand-teleop) — Single-camera (iPhone Record3D RGB-D) teleop + imitation learning; SMPLX/MANO→URDF retargeting, behavior cloning. RA-L & IROS 2022.
- [DexMV (dexmv-sim)](https://github.com/yzqin/dexmv-sim) — Learning dexterous manipulation from human videos (ECCV 2022); sim env + retargeting code.
- [DexFlow](https://arxiv.org/abs/2505.01083) — Unified approach to dexterous hand-pose retargeting and interaction (2025).
- [IsaacTeleop](https://github.com/NVIDIA/IsaacTeleop) — NVIDIA unified framework for sim & real robot teleoperation.
- [wuji-hand-teleop](https://github.com/wuji-technology/wuji-hand-teleop) — Real-time Wuji Hand + robot arm control.
- [wuji-retargeting](https://github.com/wuji-technology/wuji-retargeting) — High-precision retargeting using Vision Pro hand tracking.
- [Open-TeleVision](https://robot-tv.github.io/) — [CoRL 2024] Teleoperation with immersive active visual feedback. [code](https://github.com/OpenTeleVision/TeleVision)
- [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) — Unitree humanoid + dexterous-hand teleoperation with XR devices.
- [Open-Teach](https://github.com/aadhithya14/Open-Teach) — Versatile Meta Quest 3 teleoperation framework (hands and arms).
- [Holo-Dex](https://github.com/SridharPandian/Holo-Dex) — Teaching dexterity with immersive mixed reality.
- [GeoRT](https://zhaohengyin.github.io/geort/) — Geometric retargeting: principled, ultrafast neural hand retargeting.
- [AnyDexRT](https://arxiv.org/abs/2607.08341) — Calibration-efficient dexterous hand retargeting with few-shot human guidance (2026).
- [SPIDER](https://github.com/facebookresearch/spider) — General physics-based retargeting framework.
- [TAG](https://arxiv.org/abs/2603.28542) — Tactile feedback array glove for dexterous manipulation (2026).
- [Bilateral Teleoperation Framework for Dexterous Manipulation](https://arxiv.org/abs/2606.15434) — Exoskeleton-based arm-hand retargeting with haptic feedback and shared control (2026).
- [MANUS](https://www.manus-meta.com/) — Commercial data gloves commonly used for dexterous-hand teleoperation.
- [HaMeR](https://github.com/geopavlakos/hamer) — Reconstructing hands in 3D with transformers (useful for hand-pose teleop input).
- [DOGlove](https://arxiv.org/html/2502.07730v1) — Low-cost open-source haptic force-feedback glove.
- [Leap Motion bilateral teleop](https://dl.acm.org/doi/10.1109/RO-MAN53752.2022.9900583) — Hand tracking + vibrotactile feedback glove.

---

## Tactile Sensing

- [Survey of Learning-based Approaches for Robotic In-Hand Manipulation](https://pmc.ncbi.nlm.nih.gov/articles/PMC11573780/)
- [The Role of Touch: Optimal Tactile Sensing Distribution in Anthropomorphic Hands](https://arxiv.org/html/2509.14984v1)
- [TacRefineNet](https://arxiv.org/html/2509.25746) — Tactile-only grasp refinement between arbitrary in-hand object poses.
- [Tacmap](https://arxiv.org/abs/2602.21625) — Bridging the tactile sim-to-real gap via geometry-consistent penetration-depth maps. [notes](https://davidlxu.github.io/posts/2026/03/tacmap-paper-notes/)
- [DexTouch](https://arxiv.org/abs/2401.12496) — Learning to seek and manipulate objects with tactile dexterity (RL).
- [SaTA](https://arxiv.org/abs/2510.14647) — Spatially-anchored tactile awareness for robust dexterous manipulation (2025).
- [Reactive Diffusion Policy](https://arxiv.org/abs/2503.02881) — Slow-fast visual-tactile policy learning for contact-rich manipulation (2025).
- [Learning Visuotactile Skills with Two Multifingered Hands (HATO)](https://toruowo.github.io/hato/) — Bimanual visuo-tactile manipulation. [code](https://github.com/toruowo/hato)
- [TacDiffusion](https://github.com/popnut123/TacDiffusion) — Force-domain diffusion policy for precise tactile manipulation.
- [TouchSDF](https://github.com/maurock/TouchSDF) — Touch-based 3D shape reconstruction (DeepSDF) for tactile sensing.
- [FeelAnyForce](https://github.com/prgumd/FeelAnyForce) — Tactile force estimation & feedback for manipulation.
- [Contact-Grounded Policy](https://arxiv.org/abs/2603.05687) — Dexterous visuotactile policy with generative contact grounding (2026).
- [TransDex](https://arxiv.org/abs/2603.13869) — Pre-trained 3D visuo-tactile policy for dexterous manipulation of transparent objects (2026).
- [Blind Dexterous Grasping](https://arxiv.org/abs/2606.11767) — Tactile-only grasping on a LEAP Hand via Real2Sim2Real policy learning (2026).
- [DexTac](https://arxiv.org/abs/2601.21474) — Contact-aware visuotactile policies via hand-by-hand teaching (2026).
- [DECO](https://arxiv.org/abs/2602.05513) — Decoupled multimodal diffusion transformer for bimanual dexterous manipulation with a plug-in tactile adapter (2026).
- [VTAO-BiManip](https://arxiv.org/abs/2501.03606) — Masked visual-tactile-action pre-training for bimanual dexterous manipulation.
- [3D-ViTac](https://binghao-huang.github.io/3D-ViTac/) — Fine-grained manipulation with dense, low-cost visuo-tactile sensing. [hardware](https://github.com/binghao-huang/3D-ViTac_Tactile_Hardware)
- [T-Dex](https://arxiv.org/abs/2303.12076) — Dexterity from touch: self-supervised tactile pre-training from robotic play.
- [Sparsh](https://sparsh-ssl.github.io/) — Self-supervised touch representations for vision-based tactile sensors. [code](https://github.com/facebookresearch/sparsh)
- [AnySkin](https://any-skin.github.io/) — Plug-and-play skin sensing for robotic touch. [code](https://github.com/raunaqbhirangi/anyskin)
- [DIGIT](https://digit.ml/) — Low-cost, compact vision-based tactile sensor. [design files](https://github.com/facebookresearch/digit-design) · [Digit 360](https://arxiv.org/abs/2411.02479) (multimodal artificial fingertip)
- [GelSight](https://www.gelsight.com/) — Commercial vision-based tactile sensors.
- [XELA Robotics](https://www.xelarobotics.com/) — uSkin 3-axis tactile sensors with integrations for many dexterous hands.

---

## Grasp Synthesis & Planning

- [DexGraspNet](https://arxiv.org/pdf/2210.02697) — Large-scale dexterous grasp synthesis & validation.
- [DexGraspNet 2.0](https://pku-epic.github.io/DexGraspNet2.0/) — Generative dexterous grasping in large-scale synthetic cluttered scenes (diffusion).
- [RobustDexGrasp](https://zdchan.github.io/Robust_DexGrasp/) — Robust dexterous grasping of general objects (RL + sim2real).
- [DexGrasp Anything](https://dexgraspanything.github.io/) — Universal dexterous grasping with physics awareness (diffusion).
- [DexGraspVLA](https://dexgraspvla.github.io/) — Vision-language-action framework for general dexterous grasping.
- [CrossDex](https://github.com/PKU-RL/CrossDex) — Cross-embodiment dexterous grasping with RL across multiple hands.
- [AnyDexGrasp](https://graspnet.net/anydexgrasp/) — General dexterous grasping for different hands with human-level learning efficiency.
- [GraspQP](https://graspqp.github.io/) — Differentiable optimization of force closure for diverse and robust dexterous grasping. [code](https://github.com/leggedrobotics/graspqp)
- [BODex](https://pku-epic.github.io/BODex/) — [ICRA 2025] Scalable dexterous grasp synthesis via bilevel optimization. [code](https://github.com/JYChen18/BODex)
- [Dexonomy](https://github.com/JYChen18/Dexonomy) — [RSS 2025] Synthesizing all dexterous grasp types in a grasp taxonomy.
- [Lightning Grasp](https://github.com/zhaohengyin/lightning-grasp) — High-performance procedural grasp synthesis with contact fields. [paper](https://arxiv.org/abs/2511.07418)
- [Get a Grip](https://github.com/tylerlum/get_a_grip) — Multi-finger grasp evaluation at scale for robust sim-to-real transfer.
- [D(R,O) Grasp](https://arxiv.org/abs/2410.01702) — Unified robot-object interaction representation for cross-embodiment dexterous grasping.
- [MachaGrasp](https://arxiv.org/abs/2510.06068) — Morphology-aware cross-embodiment hand articulation generation for grasping.
- [DiffMorphGrasp](https://arxiv.org/abs/2602.00915) — Diffusion conditioned on hand morphology for cross-embodiment grasp generation (2026).
- [FSAG](https://arxiv.org/abs/2601.08246) — Human-to-dexterous-hand finger-specific affordance grounding via diffusion (2026).
- [UniDexGrasp](https://github.com/PKU-EPIC/UniDexGrasp) — [CVPR 2023] Universal dexterous grasping via diverse proposal generation and goal-conditioned policy; see also [UniDexGrasp++](https://arxiv.org/abs/2304.00464).
- [DextrAH-G](https://arxiv.org/abs/2407.02274) — Pixels-to-action dexterous arm-hand grasping with geometric fabrics.
- [cuRobo](https://github.com/NVlabs/curobo) — CUDA-accelerated robot motion generation, commonly used in dexterous grasp pipelines.
- [MultiFingerTrajOpt](https://github.com/UM-ARM-Lab/MultiFingerTrajOpt) — Multi-finger trajectory optimization.

---

## Surveys & Reviews

- [A comprehensive review of dexterous robotic hands: design, implementation, and evaluation](https://iopscience.iop.org/article/10.1088/1748-3190/ade7e1) (Bioinspir. Biomim.)
- [Dexterous Manipulation for Multi-Fingered Robotic Hands With RL: A Review](https://pmc.ncbi.nlm.nih.gov/articles/PMC9083362/)
- [Survey of Learning-based Approaches for Robotic In-Hand Manipulation](https://pmc.ncbi.nlm.nih.gov/articles/PMC11573780/)
- [Dexterous Manipulation through Imitation Learning: A Survey](https://arxiv.org/abs/2504.03515)
- [The Developments and Challenges towards Dexterous and Embodied Robotic Manipulation: A Survey](https://arxiv.org/abs/2507.11840)

---

## Related Awesome Lists

- [awesome-robotics](https://github.com/kiloreux/awesome-robotics) — Robotics in general.
- [Awesome-Dexterous-Manipulation](https://github.com/kingchou007/Awesome-Dexterous-Manipulation) — Dexterous-manipulation papers.
- [awesome-humanoid-manipulation](https://github.com/Tsunami-kun/awesome-humanoid-manipulation) — Humanoid & multi-fingered manipulation papers/resources (hands, in-hand, bimanual, teleop, tactile).
- [Awesome-Robotics-Manipulation](https://github.com/BaiShuanghao/Awesome-Robotics-Manipulation) — Robot-manipulation papers & code.
- [Awesome_Manipulation](https://github.com/curieuxjy/Awesome_Manipulation)
- [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning)
- [Awesome-Robotics-Diffusion](https://github.com/showlab/Awesome-Robotics-Diffusion)
- [awesome-loco-manipulation](https://github.com/aCodeDog/awesome-loco-manipulation)

---

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).
New entries must (1) relate directly to dexterous / multi-fingered hands, (2) include an official link, and (3) carry a one-line description.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. See [LICENSE](LICENSE).
