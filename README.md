# Awesome Robot Models and Policies

A curated guide to robot policies, imitation-learning methods, learned world models and supporting perception models. Entries distinguish released weights from implementations that require training.

**21 curated projects and resources.** Last source review: **2 December 2026**.

Choose by the interface and available artifacts, not only by a model family’s name. A model trained across robots still needs compatible cameras, state fields, actions, control frequency and normalization. The source-code license does not automatically cover weights or inherited backbones.

**Artifact labels:** “released checkpoints” means the official source links a release; it does not mean this directory downloaded or ran it. “Training implementation” means code for learning a model is available. World models and perception components need additional control and evaluation logic.

## Contents

- [Robot policies with released checkpoints](#robot-policies-with-released-checkpoints)
- [Imitation-learning methods and task policies](#imitation-learning-methods-and-task-policies)
- [Learning and planning with world models](#learning-and-planning-with-world-models)
- [Video and physical world models](#video-and-physical-world-models)
- [Perception components](#perception-components)
- [Related components with custom terms](#related-components-with-custom-terms)

## Robot policies with released checkpoints

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [OpenVLA](https://github.com/openvla/openvla) · [guide](https://github.com/openvla/openvla/blob/main/README.md) | Vision-language-action model with training, fine-tuning and inference code. | Released checkpoints are linked in the README. [MIT code](https://github.com/openvla/openvla/blob/main/LICENSE); model weights inherit base-model conditions, including Llama terms. |
| [openpi / π family](https://github.com/Physical-Intelligence/openpi) · [guide](https://github.com/Physical-Intelligence/openpi/blob/main/README.md) | Vision-language-action base models and task/robot-specific policy checkpoints. | Official checkpoint table distinguishes fine-tuning bases from inference experts. [Apache-2.0 code](https://github.com/Physical-Intelligence/openpi/blob/main/LICENSE); inspect each checkpoint’s terms and documented embodiment. |
| [Octo](https://github.com/octo-models/octo) · [guide](https://github.com/octo-models/octo/blob/main/README.md) | Generalist transformer policy with inference and observation/action adaptation examples. | Released checkpoints and fine-tuning examples are linked upstream. [MIT code](https://github.com/octo-models/octo/blob/main/LICENSE); match action normalization, history and embodiment. |
| [NVIDIA Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) · [guide](https://github.com/NVIDIA/Isaac-GR00T/blob/main/README.md) | Humanoid-oriented action models, embodiment interfaces and fine-tuning tools. | Released model table and deployment guide are available. [Apache-2.0 code](https://github.com/NVIDIA/Isaac-GR00T/blob/main/LICENSE); weights use NVIDIA model terms and the current backbone requires gated access. |
| [MolmoAct2](https://github.com/allenai/molmoact2) · [guide](https://github.com/allenai/molmoact2/blob/main/README.md) | Action-reasoning models with a continuous-action expert and robot deployment examples. | Base and fine-tuned checkpoint collections are linked in the official repository. [Apache-2.0 code](https://github.com/allenai/molmoact2/blob/main/LICENSE); inspect the selected model card and robot configuration. |
| [SmolVLA](https://huggingface.co/lerobot/smolvla_base) · [model card](https://huggingface.co/lerobot/smolvla_base/blob/main/README.md) | Compact vision-language-action policy integrated with LeRobot. | The base checkpoint card declares Apache-2.0 and documents fine-tuning and deployment. Adapt its observations, action schema and normalization to the target robot. |
| [RDT](https://github.com/thu-ml/RoboticsDiffusionTransformer) · [guide](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/README.md) | Diffusion-transformer robot policy with multi-robot pretraining and fine-tuning routes. | Released model links and simulation examples are in the guide. [MIT code](https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/LICENSE); model/backbone terms and action adapters must be checked separately. |
| [OpenVLA-OFT](https://github.com/moojink/openvla-oft) · [guide](https://github.com/moojink/openvla-oft/blob/main/README.md) | OpenVLA fine-tuning and action-chunk inference implementation. | The README links a LIBERO fine-tuned checkpoint and inference example. [MIT code](https://github.com/moojink/openvla-oft/blob/main/LICENSE); OpenVLA/base-model terms still apply. |
| [RoboFlamingo](https://github.com/RoboFlamingo/RoboFlamingo) · [guide](https://github.com/RoboFlamingo/RoboFlamingo/blob/main/README.md) | Language-conditioned robot learning using pretrained vision-language backbones. | Released checkpoints are linked upstream; the chosen vision/language backbones affect terms and setup. [MIT code](https://github.com/RoboFlamingo/RoboFlamingo/blob/main/LICENSE). |
| [Magma](https://github.com/microsoft/Magma) · [guide](https://github.com/microsoft/Magma/blob/main/README.md) | Multimodal agent model with robot-action and digital-interaction examples. | The official repository links its model release and separate task-specific examples. [MIT code](https://github.com/microsoft/Magma/blob/main/LICENSE); check the model card and action interface for the intended use. |

## Imitation-learning methods and task policies

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [ACT](https://github.com/tonyzhaozh/act) · [guide](https://github.com/tonyzhaozh/act/blob/main/README.md) | Action Chunking with Transformers for imitation from demonstrations. | Training and evaluation implementation; the quickstart trains on task data. Treat this as a method, rather than a universal pretrained robot controller. [MIT code](https://github.com/tonyzhaozh/act/blob/main/LICENSE). |
| [Diffusion Policy](https://github.com/real-stanford/diffusion_policy) · [guide](https://github.com/real-stanford/diffusion_policy/blob/main/README.md) | Diffusion-based visuomotor imitation with simulation and physical-robot examples. | Official experiment logs and task checkpoints are linked in the guide. [MIT code](https://github.com/real-stanford/diffusion_policy/blob/main/LICENSE); select a matching dataset, task and observation/action configuration. |
| [VQ-BeT](https://github.com/jayLEE0301/vq_bet_official) · [guide](https://github.com/jayLEE0301/vq_bet_official/blob/main/README.md) | Vector-quantized behavior transformer for action-sequence imitation. | Includes training instructions and a task-specific pretrained Kitchen evaluation example. [MIT code](https://github.com/jayLEE0301/vq_bet_official/blob/main/LICENSE); weights are tied to the configured environment. |
| [PerAct](https://github.com/peract/peract) · [guide](https://github.com/peract/peract/blob/main/README.md) | Language-conditioned voxel-based manipulation policy. | Released task checkpoints and evaluation instructions are available. [Apache-2.0 code with additional notices](https://github.com/peract/peract/blob/main/LICENSE); RLBench and CoppeliaSim introduce separate use/version conditions. |

## Learning and planning with world models

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [TD-MPC2](https://github.com/nicklashansen/tdmpc2) · [guide](https://github.com/nicklashansen/tdmpc2/blob/main/README.md) | Latent-dynamics learning and model-predictive control for continuous actions. | Released single-task and multi-task checkpoints plus training/evaluation code. [MIT code](https://github.com/nicklashansen/tdmpc2/blob/main/LICENSE); model size, task domain and runtime versions must match. |
| [DreamerV3](https://github.com/danijar/dreamerv3) · [guide](https://github.com/danijar/dreamerv3/blob/main/README.md) | World-model reinforcement learning with actor-critic learning from imagined trajectories. | Training implementation that learns from interaction; no universal robot-ready checkpoint is implied. [MIT code](https://github.com/danijar/dreamerv3/blob/main/LICENSE). |

## Video and physical world models

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [NVIDIA Cosmos](https://github.com/NVIDIA/Cosmos) · [guide](https://github.com/NVIDIA/Cosmos/blob/main/README.md) | Models and tools for physical-world video generation and learned simulation workflows. | Current release uses [OpenMDW-1.1](https://github.com/NVIDIA/Cosmos/blob/main/LICENSE); inspect the specific model’s conditions. Generated video does not by itself supply a validated robot controller. |
| [V-JEPA 2](https://github.com/facebookresearch/vjepa2) · [guide](https://github.com/facebookresearch/vjepa2/blob/main/README.md) | Predictive video representations, with V-JEPA 2-AC action-conditioned robot modeling. | Model and robot-evaluation instructions are linked upstream. [MIT source with specified Apache-2.0 portions](https://github.com/facebookresearch/vjepa2/blob/main/LICENSE); verify each checkpoint and action-conditioned setup separately. |

## Perception components

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [SAM 2](https://github.com/facebookresearch/sam2) · [guide](https://github.com/facebookresearch/sam2/blob/main/README.md) | Promptable segmentation and mask tracking in images/video. | Released checkpoints and inference tools. [Apache-2.0 code](https://github.com/facebookresearch/sam2/blob/main/LICENSE); produces visual masks, not robot control actions. |
| [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO) · [guide](https://github.com/IDEA-Research/GroundingDINO/blob/main/README.md) | Text-conditioned object detection for perception pipelines. | Released model links and inference examples. [Apache-2.0 code](https://github.com/IDEA-Research/GroundingDINO/blob/main/LICENSE); detections need a downstream state estimator, planner or policy. |

## Related components with custom terms

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [FoundationPose](https://github.com/NVlabs/FoundationPose) · [guide](https://github.com/NVlabs/FoundationPose/blob/main/readme.md) | Object pose estimation and tracking for manipulation perception. | Source and model download instructions are available under [NVIDIA custom terms](https://github.com/NVlabs/FoundationPose/blob/main/LICENSE). Inspect restrictions separately; this entry is not an assertion of an OSI-approved license. |

## From a checkpoint to a robot experiment

1. Select the exact checkpoint and read its model card, including any gated backbone and weight terms.
2. Match the documented robot, cameras, state inputs, units, coordinate frames, action space and control frequency.
3. Use the checkpoint’s normalization statistics, preprocessing and history/action-chunk settings.
4. Run the upstream evaluation example for the matching environment before changing the embodiment or task.
5. Record the revision, checkpoint identity, data used for adaptation and held-out evaluation protocol.

A released checkpoint is a useful starting artifact. Success on an unfamiliar task, robot or environment needs independent evidence. For learning frameworks rather than particular models, see RoboTools; for data, see RoboData.

## Related directories

[RoboLabs](https://github.com/RoboGoGoGo/RoboLabs) (research labs and startups) · [RoboData](https://github.com/RoboGoGoGo/RoboData) (datasets and formats) · [RoboSim](https://github.com/RoboGoGoGo/RoboSim) (simulation environments) · [RoboBench](https://github.com/RoboGoGoGo/RoboBench) (benchmarks and tasks) · [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) (hardware designs) · [RoboTools](https://github.com/RoboGoGoGo/RoboTools) (software tools) · [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) (teleoperation and collection)

## Contributing and review

Suggest an entry or correction through an issue or pull request. Include an official project or repository, a concrete description of the available artifacts, and the upstream license or access conditions. Keep entries in this root README and place them in the most specific section. Useful projects under any open-source license family are welcome; identify restrictions on separate weights, designs, data, assets or dependencies.

This is a curated discovery directory, not a ranking or a claim that every project has been installed or reproduced. Review dates describe source inspection, not runtime testing. Links and release conditions can change; use the upstream release and its notices for your actual setup.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
