# Awesome Robot Models and Policies

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robomodels/).

A curated guide to robot policies, imitation-learning methods, learned world models and supporting perception models. Entries distinguish released weights from implementations that require training.

This is the broad model index. For deeper comparisons, exact source revisions,
artifact availability and per-project reviews, see
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA) for vision-language-action models
and [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA) for world/action modeling and
planning. These focused catalogs welcome additions and corrections through their
contribution guides. Representative entries remain here for discovery across
model families.

**23 curated projects and resources.** Baseline source review: **2 December 2026**; new observation-model artifacts checked **6 December 2026**; SenseNova robot-agent checkpoints checked **7 December 2026**.

Match cameras, state fields, action space, control frequency and normalization to the checkpoint. Cross-robot pretraining does not establish compatibility with every robot. Code, weights and inherited backbones may have different licenses.

**Availability:** **Released weights** links to publisher checkpoints or their index; **Training code** identifies a learning implementation. **Gated dependency** requires separate access; **Custom terms** flags a separate license review. Linked releases have not been downloaded or run by this directory.

**Evaluation tip.** Before comparing two checkpoints, verify the camera order, state features, action scaling, control frequency and robot embodiment. Save the exact model revision with the results. An action vector of the expected length can still command the wrong motion.

## Contents

- [Robot policies with released checkpoints](#robot-policies-with-released-checkpoints)
- [Imitation-learning methods and task policies](#imitation-learning-methods-and-task-policies)
- [Learning and planning with world models](#learning-and-planning-with-world-models)
- [Video and physical world models](#video-and-physical-world-models)
- [Perception components](#perception-components)
- [Related components with custom terms](#related-components-with-custom-terms)
- [From a checkpoint to a robot experiment](#from-a-checkpoint-to-a-robot-experiment)
- [Related directories](#related-directories)
- [Contributing and review](#contributing-and-review)
- [License](#license)

## Robot policies with released checkpoints

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [OpenVLA](https://github.com/openvla/openvla) | Vision-language-action model with training, fine-tuning and inference code. | **Released weights** · [model card](https://huggingface.co/openvla/openvla-7b). [MIT code](https://github.com/openvla/openvla/blob/main/LICENSE); inherited Llama/base-model terms apply. |
| [openpi / π family](https://github.com/Physical-Intelligence/openpi) | Vision-language-action base models and task/robot-specific policy checkpoints. | **Released weights** · [checkpoint table](https://github.com/Physical-Intelligence/openpi#model-checkpoints). [Apache-2.0 code](https://github.com/Physical-Intelligence/openpi/blob/main/LICENSE); distinguish fine-tuning bases from robot/task experts. |
| [Octo](https://github.com/octo-models/octo) | Generalist transformer policy with inference and observation/action adaptation examples. | **Released weights** · [base model](https://huggingface.co/rail-berkeley/octo-base-1.5). [MIT code](https://github.com/octo-models/octo/blob/main/LICENSE); use the matching action normalization and embodiment. |
| [NVIDIA Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) | Humanoid-oriented action models, embodiment interfaces and fine-tuning tools. | **Released weights** · **Gated dependency** · [base model](https://huggingface.co/nvidia/GR00T-N1.7-3B). [Apache-2.0 code](https://github.com/NVIDIA/Isaac-GR00T/blob/main/LICENSE); NVIDIA weight terms and gated backbone access apply. |
| [MolmoAct2](https://github.com/allenai/molmoact2) | Action-reasoning models with a continuous-action expert and robot deployment examples. | **Released weights** · [base models](https://huggingface.co/collections/allenai/molmoact2-models-69f81e05242e2499606b1be6) · [fine-tuned policies](https://huggingface.co/collections/allenai/molmoact2-finetuned-models-69f81e23d5a7b34fde34f2ce). [Apache-2.0 code](https://github.com/allenai/molmoact2/blob/main/LICENSE); check the selected model card. |
| [SenseNova-RoboRSI](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | Robot-agent vision-language models that invoke VLA tools or generate control programs. | **Released weights** · [9B model card](https://huggingface.co/sensenova/SenseNova-RoboRSI-9B) · [27B model card](https://huggingface.co/sensenova/SenseNova-RoboRSI-27B). [Apache-2.0 code](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/main/LICENSE); both inspected model cards declare Apache-2.0. Robot adapters and action tools are required; this is not a drop-in continuous-action policy. |
| [SmolVLA](https://huggingface.co/lerobot/smolvla_base) | Compact vision-language-action policy integrated with LeRobot. | **Released weights** · [model card](https://huggingface.co/lerobot/smolvla_base). Apache-2.0 checkpoint; deploy through the documented LeRobot interface. |
| [RDT](https://github.com/thu-ml/RoboticsDiffusionTransformer) | Diffusion-transformer robot policy with multi-robot pretraining and fine-tuning routes. | **Released weights** · [RDT-1B](https://huggingface.co/robotics-diffusion-transformer/rdt-1b). [MIT code](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/LICENSE); backbone/weight terms and action adapters are separate. |
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | OpenVLA fine-tuning and action-chunk inference implementation. | **Released weights** · [LIBERO Spatial model](https://huggingface.co/moojink/openvla-7b-oft-finetuned-libero-spatial). [MIT code](https://github.com/moojink/openvla-oft/blob/main/LICENSE); OpenVLA/base-model terms still apply. |
| [RoboFlamingo](https://github.com/RoboFlamingo/RoboFlamingo) | Language-conditioned robot learning using pretrained vision-language backbones. | **Released weights** · [models](https://huggingface.co/roboflamingo/RoboFlamingo). [MIT code](https://github.com/RoboFlamingo/RoboFlamingo/blob/main/LICENSE); chosen vision/language backbones have separate conditions. |
| [Magma](https://github.com/microsoft/Magma) | Multimodal agent model with robot-action and digital-interaction examples. | **Released weights** · [model card](https://huggingface.co/microsoft/Magma-8B). [MIT code](https://github.com/microsoft/Magma/blob/main/LICENSE); select the robot-action example for the intended interface. |

## Imitation-learning methods and task policies

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [ACT](https://github.com/tonyzhaozh/act) | Action Chunking with Transformers for imitation from demonstrations. | **Training code** · [MIT code](https://github.com/tonyzhaozh/act/blob/main/LICENSE); quickstart learns from task demonstrations rather than loading a general robot policy. |
| [Diffusion Policy](https://github.com/real-stanford/diffusion_policy) | Diffusion-based visuomotor imitation with simulation and physical-robot examples. | **Released weights** · [task experiment/checkpoint index](https://diffusion-policy.cs.columbia.edu/data/experiments/). [MIT code](https://github.com/real-stanford/diffusion_policy/blob/main/LICENSE); task configuration and normalization must match. |
| [VQ-BeT](https://github.com/jayLEE0301/vq_bet_official) | Vector-quantized behavior transformer for action-sequence imitation. | **Released weights** · [Kitchen checkpoint](https://drive.google.com/file/d/1iGRyxwPHMsSVDFGojTiPteU3NVNNXMfP/view). [MIT code](https://github.com/jayLEE0301/vq_bet_official/blob/main/LICENSE); use the documented goal-conditioned Kitchen configuration. |
| [PerAct](https://github.com/peract/peract) | Language-conditioned voxel-based manipulation policy. | **Released weights** · [checkpoint release](https://github.com/peract/peract/releases/tag/v1.0.0). [Apache-2.0 code with additional notices](https://github.com/peract/peract/blob/main/LICENSE); RLBench and CoppeliaSim add separate use/version conditions. |

## Learning and planning with world models

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [TD-MPC2](https://github.com/nicklashansen/tdmpc2) | Latent-dynamics learning and model-predictive control for continuous actions. | **Released weights** · [model index](https://www.tdmpc2.com/models). [MIT code](https://github.com/nicklashansen/tdmpc2/blob/main/LICENSE); match model size, task domain and runtime. |
| [DreamerV3](https://github.com/danijar/dreamerv3) | World-model reinforcement learning with actor-critic learning from imagined trajectories. | **Training code** · [MIT code](https://github.com/danijar/dreamerv3/blob/main/LICENSE); learns a world model and policy from interaction. |

## Video and physical world models

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [NVIDIA Cosmos](https://github.com/NVIDIA/Cosmos) | Models and tools for physical-world video generation and learned simulation workflows. | **Released weights** · **Gated dependency** · [Cosmos 3 models](https://huggingface.co/collections/nvidia/cosmos3). [OpenMDW-1.1](https://github.com/NVIDIA/Cosmos/blob/main/LICENSE); the documented guardrail dependency requires access approval. |
| [V-JEPA 2](https://github.com/facebookresearch/vjepa2) | Predictive video representations, with V-JEPA 2-AC action-conditioned robot modeling. | **Released weights** · [video model collection](https://huggingface.co/collections/facebook/v-jepa-2-6841bad8413014e185b497a6) · [action-conditioned model](https://github.com/facebookresearch/vjepa2#v-jepa-2-ac). [MIT source with specified Apache-2.0 portions](https://github.com/facebookresearch/vjepa2/blob/main/LICENSE); inspect each checkpoint’s terms. |

## Perception components

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [SAM 2](https://github.com/facebookresearch/sam2) | Promptable segmentation and mask tracking in images/video. | **Released weights** · [checkpoint and inference guide](https://github.com/facebookresearch/sam2#download-checkpoints). [Apache-2.0 code](https://github.com/facebookresearch/sam2/blob/main/LICENSE); segmentation/tracking component. |
| [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO) | Text-conditioned object detection for perception pipelines. | **Released weights** · [model files](https://huggingface.co/ShilongLiu/GroundingDINO/tree/main). [Apache-2.0 code](https://github.com/IDEA-Research/GroundingDINO/blob/main/LICENSE); detection component. |

## Related components with custom terms

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [World-as-Prompt](https://github.com/EmbodiedCity/WAP.code) | Observation translation for frozen robot policies; the released model generates camera views rather than motor actions. | **Released weights** · [38B model card](https://huggingface.co/EmbodiedCity/WAP) lists Apache-2.0 weights. The inspected inference repository has no root license file; code reuse terms need confirmation. Reference/depth inputs, inherited components and per-query latency remain part of deployment. |
| [FoundationPose](https://github.com/NVlabs/FoundationPose) | Object pose estimation and tracking for manipulation perception. | **Released weights** · **Custom terms** · [weight folder](https://drive.google.com/drive/folders/1DFezOAD0oD1BblsXVxqDsl8fj0qzB82i). [NVIDIA custom terms](https://github.com/NVlabs/FoundationPose/blob/main/LICENSE); do not assume an OSI-approved license. |

## From a checkpoint to a robot experiment

1. Select the exact checkpoint and read its model card, including any gated backbone and weight terms.
2. Match the documented robot, cameras, state inputs, units, coordinate frames, action space and control frequency.
3. Use the checkpoint’s normalization statistics, preprocessing and history/action-chunk settings.
4. Run the upstream evaluation example for the matching environment before changing the embodiment or task.
5. Record the revision, checkpoint identity, data used for adaptation and held-out evaluation protocol.

A released checkpoint is a useful starting artifact. Success on an unfamiliar task, robot or environment needs independent evidence. For learning frameworks rather than particular models, see RoboTools; for data, see RoboData.

## Related directories

[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA) (vision-language-action models) · [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA) (world models and actions) · [RoboHands](https://github.com/RoboGoGoGo/RoboHands) (dexterous manipulation) · [RoboSensors](https://github.com/RoboGoGoGo/RoboSensors) (sensing and calibration) · [RoboSim2Real](https://github.com/RoboGoGoGo/RoboSim2Real) (transfer) · [RoboDeploy](https://github.com/RoboGoGoGo/RoboDeploy) (inference and deployment)

[RoboLabs](https://github.com/RoboGoGoGo/RoboLabs) (research labs and startups) · [RoboData](https://github.com/RoboGoGoGo/RoboData) (datasets and formats) · [RoboSim](https://github.com/RoboGoGoGo/RoboSim) (simulation environments) · [RoboBench](https://github.com/RoboGoGoGo/RoboBench) (benchmarks and tasks) · [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) (hardware designs) · [RoboTools](https://github.com/RoboGoGoGo/RoboTools) (software tools) · [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) (teleoperation and collection)

## Contributing and review

Suggest additions or corrections through an issue or pull request. Include the official source, available artifacts, upstream license/access conditions and the most specific category. Keep entries in this root README; projects across open-source license families are welcome. Label restrictions on separate weights, designs, data, assets or dependencies.

The review date records source inspection. Entries are discovery resources, not rankings or reproduced results. Check the selected upstream release and its notices before use.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.

## Licensing of original work

Original software is available under [Apache-2.0](LICENSE-APACHE); original
documentation and media are available under [CC BY 4.0](LICENSE-CONTENT).
See [LICENSING.md](LICENSING.md) for scope, existing licenses and third-party
exceptions.
