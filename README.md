# BAR-VSR

**Bidirectional Adaptive Latent Refinement for Real-World Video Super-Resolution with One-Step Diffusion**

BAR-VSR restores offline video with a one-step diffusion model. It uses low-resolution observations to recover structure, refines the predicted clean latent in both temporal directions, and lets users choose how many regions to process a second time.

**Release status:** This repository currently contains the project overview and figures. The implementation is not yet available.

## Why refine in time?

On UDM10 and SPMCS, spatial adaptation improves frame-level perceptual quality (lower LPIPS) but increases temporal error (higher tLP). Bidirectional latent refinement recovers part of that loss. With three reverse-time tiles, temporal error falls below the original baseline on both benchmarks.

![Spatial adaptation and temporal recovery on UDM10 and SPMCS](assets/temporal.png)

OSDM denotes the one-step diffusion baseline (DOVE). The left panel reports relative changes from that baseline. The right panel reports tLP × 100; lower is better.

## Architecture

![BAR-VSR training stages, bidirectional latent refinement and spatial adapter](assets/framework.png)

1. **Spatial adaptation.** Decoder adapters align low-resolution observations and suppress unreliable contributions with a learned risk gate.
2. **Temporal refinement.** With the spatially adapted model frozen, a bidirectional Mamba module learns a residual correction to the clean latent before decoding.

## Choosing an inference budget

![Forward and selective reverse-time prediction paths](assets/inference.png)

Each nine-frame clip is split into four overlapping tiles. All four run forward. The top **K** tiles ranked by spatial detail also run in reverse. After restoring frame order, BAR-VSR averages the two RGB predictions for each selected tile and stitches the valid regions. Each network evaluation uses one denoising step.

| Reverse tiles (K) | Network evaluations | Drone30 PSNR ↑ | REDS4 PSNR ↑ | UDM10 tLP × 100 ↓ | SPMCS tLP × 100 ↓ |
|---:|---:|---:|---:|---:|---:|
| 0 | 4 | 28.9435 | 26.2228 | 2.5270 | 1.5439 |
| 2 | 6 | 29.1110 | 26.6712 | 2.5019 | 1.3838 |
| 3 | 7 | 29.1703 | 26.8067 | 2.4939 | 1.3405 |

PSNR is reported in dB. Drone30 and REDS4 are target-domain evaluations that include model selection. UDM10 and SPMCS use the frozen REDS-adapted model without additional training. Changing K does not change the weights.
