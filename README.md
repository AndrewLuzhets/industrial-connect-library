# Industrial models for Blender

Industrial 3D models prepared as `.blend` files, so they can be appended straight into a Blender scene. The files are on the
[Releases page](https://github.com/AndrewLuzhets/industrial-connect-library/releases).

These models were made by other people. The credits, licenses and changes are below.

| Release | What is in it | Made by | License |
|---|---|---|---|
| [falcon-1](https://github.com/AndrewLuzhets/industrial-connect-library/releases/tag/falcon-1) | A fictional gas plant: 37 single models, 10 groups, 15 plant sections and the entire plant | Stefan Johnsen | [CC0 1.0](licenses/falcon-gas-plant-CC0.txt) |
| [boards-1](https://github.com/AndrewLuzhets/industrial-connect-library/releases/tag/boards-1) | Two detailed circuit boards: Artix DC-SCM and ICT Baseboard | NVIDIA Corporation, from board designs by Antmicro | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), board designs Apache 2.0 |

Every file was saved with Blender 5.3. Models are in meters at real-world size.

## Falcon gas plant

Source: [Falcon Gas Processing Plant](https://github.com/StefanJohnsen/FalconGasProcessingPlant) by Stefan Johnsen, CC0. Its author says it was
developed in Blender with assistance from AI tools.

Changes: the plant was split into single models, groups and sections. Some connecting pipes, valves, supports and small loose parts were
left out of the single models and groups, and the paving in one group was cut to size. The ground plane is only in the entire plant. The
original lights in the sections and the entire plant are included but hidden. Objects were merged and renamed, and equal materials were
combined and renamed.

The entire plant has about 27 million faces and needs a lot of memory.

## Circuit boards

Source: [CDF PCB USD Dataset](https://huggingface.co/datasets/nvidia/cdf-pcb-usd-dataset), Copyright © 2026 NVIDIA Corporation, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The board designs are by Antmicro, licensed under the Apache License 2.0:

- [artix-dc-scm](https://github.com/antmicro/artix-dc-scm): [license](licenses/artix-dc-scm-LICENSE.txt), [design license](licenses/artix-dc-scm-LICENSE-upstream.txt), [notice](licenses/artix-dc-scm-NOTICE.txt)
- [ict-baseboard](https://github.com/antmicro/ict-baseboard): [license](licenses/ict-baseboard-LICENSE.txt), [design license](licenses/ict-baseboard-LICENSE-upstream.txt), [notice](licenses/ict-baseboard-NOTICE.txt)
- Component models: [hardware-components](https://github.com/antmicro/hardware-components) by Antmicro, Apache License 2.0 ([license text](licenses/artix-dc-scm-LICENSE-upstream.txt))

NVIDIA had already removed the Antmicro and Open Source Hardware logos from the boards.

Changes: converted from OpenUSD to `.blend`, the pieces of each component joined into one object named as on the board, the board's own pieces
joined into layers, equal materials combined and renamed, and shading recalculated. The part metadata of the original is not included.

These are models for rendering. They are not manufacturing files.

## Not affiliated

This page is not affiliated with or endorsed by NVIDIA, Antmicro or Stefan Johnsen. Product and company names belong to their owners.
