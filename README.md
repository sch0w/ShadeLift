# Shadow correction for outdoor robot vision

I started this in 2023 to see if I could lift shadows in outdoor footage without losing the texture underneath. The original model, **Legacy U-Net 3.0**, used a cGAN with a U-Net generator.

[![One frame from the three-way comparison: camera input, compact model and tracked U-Net](demos/shadelift-cover.jpg)](#demo)

## Demo

https://github.com/user-attachments/assets/f3c7697b-8d59-4f6d-8fe1-5caedd00ce43

[Download the three-way comparison (MP4)](https://raw.githubusercontent.com/sch0w/ShadeLift/main/demos/dirt-shadow-comparison.mp4)

## Ongoing work

This video work is part of my ongoing PhD research at the University of East Anglia (UEA). The December 2026 demo shows the camera input alongside two versions designed to make the correction steadier from frame to frame:

- **Compact U-Net v1** is a smaller model I trained separately. It uses colour information from earlier frames to keep the correction steadier as the scene changes.
- **Tracked U-Net v1** keeps the original weights and tracks shadow regions to reduce flicker. I took a cue from [Clément Fredembach and Graham Finlayson’s work on handling shadow regions separately](https://www.robots.ox.ac.uk/~phst/BMVC2005/papers/paper-57-49.html).

Some shadows are still visible, and naturally dark areas sometimes get brighter. The clip shows the effect on one scene; it doesn’t measure speed or performance on a robot. The new video implementation isn’t included here while the work is ongoing.

## Original work (2023)

The [original README](https://github.com/sch0w/ShadeLift/blob/468678fa04b14a517e37cb8d5b277c524c1cba08/README.md) dates v3.0 to 10 October, and the original notebook is in the [17 October 2023 commit](https://github.com/sch0w/ShadeLift/commit/468678fa04b14a517e37cb8d5b277c524c1cba08).

- [Training and inference notebook](final_shadow_remover.ipynb)
- [Layer-freezing experiment](freeze_layer_shadow_remover.ipynb)
- [Frame sampling and evaluation notebook](frame_sample_and_metrics.ipynb)

The 2023 experiments used the ISTD dataset and separate agricultural training images. Those agricultural images are not included here.

Code: [MIT licence](LICENSE).
