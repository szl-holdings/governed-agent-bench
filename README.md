# governed-agent-bench (GitHub backing repo: WIRED)

Operational GitHub-side source mirror of the Hugging Face Space [SZLHOLDINGS/governed-agent-bench](https://huggingface.co/spaces/SZLHOLDINGS/governed-agent-bench), wired by the estate wiring lap on 2026-12-08. This repo carries the Space frontend, backend and Dockerfile so the app builds and runs from GitHub, aligned with the live Space.

## Scope and data boundary

The repository is an operational GitHub-side source mirror of the Hugging Face Space and carries the Space frontend, backend and Dockerfile. The Space renders only committed benchmark output. Non-clinical status, acceptance of PHI or patient data, and synthetic-only status are UNKNOWN because the excerpt does not state them.

## Run it

- ```bash
docker build -t governed-agent-bench . && docker run -p 7860:7860 governed-agent-bench
## What this is NOT

- The Space does not call a model.
- The Space does not mint a score.
- The Space does not upgrade a `SAMPLE` or `COMPUTED` result into a verified production claim.
- The Space renders only committed benchmark output.
- Skipped binaries remain on the Space rather than being replaced with fabricated content in the GitHub mirror.

```
- Live instance: https://huggingface.co/spaces/SZLHOLDINGS/governed-agent-bench

## Alignment facts

- Text files mirrored from the Space tree: 20
- Skipped (binary or >256KB): LICENSE. Binaries remain on the Space; nothing was fabricated to fill them.
- Alignment receipt: SZLHOLDINGS/wave-logs mesh/2026-12-08/ouroboros/github-wiring-lap/

## Original backing README (verbatim, preserved)

> # governed-agent-bench
> Backing repo for HF Space SZLHOLDINGS/governed-agent-bench (szl-holdings estate alignment, LAP133 fire)

## Space card (from the Space README)

---
title: Governed Agent Bench
emoji: "🧭"
colorFrom: gray
colorTo: blue
sdk: gradio
sdk_version: 6.20.0
app_file: app.py
pinned: false
license: apache-2.0
---

<!-- SZL-ESTATE-CARD:v2:START -->
<p align="center"><a href="https://a-11-oy.com/"><img src="https://huggingface.co/spaces/SZLHOLDINGS/README/resolve/main/assets/estate-banner-v2.svg" alt="SZL Holdings — governed, receipted, verifiable" width="100%"></a></p>

**Control before action. Evidence after.**

[Product](https://a-11-oy.com) · [Proof](https://a11oy.net) · [GitHub](https://github.com/szl-holdings) · [HF org](https://huggingface.co/SZLHOLDINGS)
<!-- SZL-ESTATE-CARD:v2:END -->

<p><img src="https://raw.githubusercontent.com/szl-holdings/szl-brand/fd62fe5856ed8e5f660eaae5a9c52957cd71b0a7/kit/logos/orbit-v2/suite/szl-icon-32.svg" width="40" height="40" alt="SZL Holdings" /></p>

Orbit artwork: Stephen P. Lutar / SZL Holdings · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Native source](https://github.com/szl-holdings/szl-brand/tree/fd62fe5856ed8e5f660eaae5a9c52957cd71b0a7/kit/logos/orbit-v2) · [Trademark notice](https://github.com/szl-holdings/szl-brand/blob/fd62fe5856ed8e5f660eaae5a9c52957cd71b0a7/NOTICE). Code: Apache-2.0.

# Governed Agent Bench
<!-- HOLO3D:v1 -->
## SZL Holo-Stats 3D

![SZL Holo-Stats 3D](assets/holo_stats_3d.svg)

*Live hub metrics, isometric holo render, geometrically non-overlapping, 2026-11-26T23:33Z. Receipts: SZLHOLDINGS/wave-logs mesh/2026-11-26/ouroboros/holo3d-cards/*

<p align="center"><img src="https://huggingface.co/spaces/SZLHOLDINGS/governed-agent-bench/resolve/main/holo/banner.svg" alt="SZL Holo Banner"></p>


Evidence-labeled leaderboard payload for the governability benchmark generated
from `szl-holdings/a11oy@8b571eb7ea85f43f82214db9067ab5f50811022c`.

The Space renders only committed benchmark output. It does not call a model,
mint a score, or upgrade a `SAMPLE`/`COMPUTED` result into a verified production
claim.
