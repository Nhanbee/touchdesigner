# TouchDesigner Projects

A collection of TouchDesigner experiments, visual sketches, and reusable components. This repository includes `.toe` project files and a `.tox` component for learning and prototyping generative visuals, particles, point clouds, blob tracking, attractors, and glass-style effects.

## Contents

| File | Description |
| --- | --- |
| `P_attractors.toe` | Particle attractor visual experiment. |
| `Pointscloud.toe` | Point cloud based visual setup. |
| `particleswave.toe` | Particle wave animation project. |
| `blob_track.toe` | Blob tracking experiment, likely camera or image-input based. |
| `collapse_noise.toe` | Noise-driven collapse or distortion visual. |
| `diamond_glass.toe` | Diamond/glass material or refraction style experiment. |
| `glass.toe` | Glass visual/material experiment. |
| `3d_models.toe` | 3D model related TouchDesigner setup. |
| `thomas_particular.toe` | Particular/particle system experiment. |
| `Create_dialog.toe` | Dialog/UI creation experiment. |
| `Fundametal.toe` | Fundamental TouchDesigner practice file. |
| `lifeTime.tox` | Reusable TouchDesigner component. |
| `Backup/` | Older backup versions of several `.toe` projects. |

Some files have numbered variants such as `.1`, `.2`, `.3`, or `.5`. These are kept as project iterations or backups.

## Requirements

- TouchDesigner installed on your machine.
- A GPU-capable computer for real-time visual playback.
- A webcam or video input device for projects that use blob tracking or camera input.

## How to Use

1. Clone or download this repository.
2. Open TouchDesigner.
3. Open any `.toe` file from the project root.
4. If TouchDesigner asks to locate missing media or devices, update the file paths or input devices inside the network.
5. Press `F1` or use Perform Mode to view the visual output full screen.

Clone with Git:

```bash
git clone https://github.com/Nhanbee/touchdesigner.git
cd touchdesigner
```

## Suggested Workflow

- Use the latest non-numbered file first, for example `particleswave.toe` before `particleswave.1.toe`.
- Use files in `Backup/` only when you need older versions.
- Duplicate a `.toe` file before making major changes so experiments are easy to compare.
- Export reusable networks as `.tox` components when they can be shared across projects.

## Notes

- `.toe` files are TouchDesigner project files and must be opened with TouchDesigner.
- `.tox` files are reusable TouchDesigner components.
- Large generated media, cache files, and recordings should be kept out of Git unless they are required to run a project.
