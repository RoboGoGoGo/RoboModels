# Awesome Robot Models and Policies

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robomodels/).

A curated guide to robot policies, imitation-learning methods, learned world models and supporting perception models. Entries distinguish released weights from implementations that require training.

This is the broad model index. For deeper comparisons, exact source revisions,
artifact availability and per-project reviews, see
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA) for vision-language-action models
and [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA) for world/action modeling and
planning. These focused catalogs own the detailed entries and reviews for their model
families. This index links to them and directly covers other robot-agent,
imitation-learning and perception resources. Updates should change the detailed
entry in its primary catalog instead of maintaining a second copy here.

**8 directly listed models and methods, plus dedicated VLA and world-model catalogs.** Baseline source review: **2 December 2026**; new observation-model artifacts checked **6 December 2026**; SenseNova robot-agent checkpoints checked **7 December 2026**.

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

VLA and generalist language-conditioned policy details are maintained in
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA). The entry below is a higher-level
robot-agent model whose action tools require a separate policy or controller.

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [SenseNova-RoboRSI](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | Robot-agent vision-language models that invoke VLA tools or generate control programs. | **Released weights** · [9B model card](https://huggingface.co/sensenova/SenseNova-RoboRSI-9B) · [27B model card](https://huggingface.co/sensenova/SenseNova-RoboRSI-27B). [Apache-2.0 code](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/main/LICENSE); both inspected model cards declare Apache-2.0. Robot adapters and action tools are required; this is not a drop-in continuous-action policy. |

## Imitation-learning methods and task policies

These are task-policy learning methods, including language-conditioned voxel
policies. Foundation VLA families and their adaptations belong in RoboVLA.

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [ACT](https://github.com/tonyzhaozh/act) | Action Chunking with Transformers for imitation from demonstrations. | **Training code** · [MIT code](https://github.com/tonyzhaozh/act/blob/main/LICENSE); quickstart learns from task demonstrations rather than loading a general robot policy. |
| [Diffusion Policy](https://github.com/real-stanford/diffusion_policy) | Diffusion-based visuomotor imitation with simulation and physical-robot examples. | **Released weights** · [task experiment/checkpoint index](https://diffusion-policy.cs.columbia.edu/data/experiments/). [MIT code](https://github.com/real-stanford/diffusion_policy/blob/main/LICENSE); task configuration and normalization must match. |
| [VQ-BeT](https://github.com/jayLEE0301/vq_bet_official) | Vector-quantized behavior transformer for action-sequence imitation. | **Released weights** · [Kitchen checkpoint](https://drive.google.com/file/d/1iGRyxwPHMsSVDFGojTiPteU3NVNNXMfP/view). [MIT code](https://github.com/jayLEE0301/vq_bet_official/blob/main/LICENSE); use the documented goal-conditioned Kitchen configuration. |
| [PerAct](https://github.com/peract/peract) | Language-conditioned voxel-based manipulation policy. | **Released weights** · [checkpoint release](https://github.com/peract/peract/releases/tag/v1.0.0). [Apache-2.0 code with additional notices](https://github.com/peract/peract/blob/main/LICENSE); RLBench and CoppeliaSim add separate use/version conditions. |

## Learning and planning with world models

See [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA#latent-dynamics-and-planning) for the
authoritative project entries, available artifacts, source revisions and reviews.

## Video and physical world models

See [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA#world-generation-and-simulation-components) for the
authoritative project entries, available artifacts, source revisions and reviews.

## Perception components

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [SAM 2](https://github.com/facebookresearch/sam2) | Promptable segmentation and mask tracking in images/video. | **Released weights** · [checkpoint and inference guide](https://github.com/facebookresearch/sam2#download-checkpoints). [Apache-2.0 code](https://github.com/facebookresearch/sam2/blob/main/LICENSE); segmentation/tracking component. |
| [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO) | Text-conditioned object detection for perception pipelines. | **Released weights** · [model files](https://huggingface.co/ShilongLiu/GroundingDINO/tree/main). [Apache-2.0 code](https://github.com/IDEA-Research/GroundingDINO/blob/main/LICENSE); detection component. |

## Related components with custom terms

| Project | What it provides | Available artifacts and terms |
|---|---|---|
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

Suggest additions or corrections through an issue or pull request. Include the official source, available artifacts, upstream license/access conditions and the most specific category. Keep directly owned entries in this root README. Send VLA/generalist policy updates to RoboVLA and world/action model updates to RoboWMA; cross-link instead of duplicating their rows. For the remaining categories, projects across open-source license families are welcome. Label restrictions on separate weights, designs, data, assets or dependencies.

The review date records source inspection. Entries are discovery resources, not rankings or reproduced results. Check the selected upstream release and its notices before use.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.

## Licensing of original work

Original software is available under [Apache-2.0](LICENSE-APACHE); original
documentation and media are available under [CC BY 4.0](LICENSE-CONTENT).
See [LICENSING.md](LICENSING.md) for scope, existing licenses and third-party
exceptions.
