# Run evidence

Upstream runs archived in this directory. Each folder contains the run log and a README stating the command, environment, result, and caveats. These are smoke tests and simulator outputs on this machine — not reproductions of the papers' accuracy tables and not silicon measurements.

| Folder | Paper | Run date | What ran | Headline result | Caveat |
|---|---|---|---|---|---|
| [aihwkit-20261101](aihwkit-20261101/) | 31 AIHWKit | 2026-11-01 | Upstream `examples/01_simple_layer.py` on CPU (AIHWKit 1.2.0, torch 2.15.0+cpu) | Loss 0.379 (epoch 1) → 0.0093 (epoch 100), ~10 s | Current PyPI release, not a frozen 2021 version; proves the toolchain runs |
| [columnquant-20261102](columnquant-20261102/) | 35 ColumnQuant / RUnQuant | 2026-11-02 | Minimal upstream forward pass, `SplitConv4Pim_group` on `torch.randn(1, 64, 32, 32)` | Output `(1, 64, 32, 32)` in ~1.3 s | Module builds and runs only; no upstream licence file found, nothing redistributed |
| [xbtorch-20261104](xbtorch-20261104/) | 22 XBTorch | 2026-11-04 | README tiny MLP patched with `xbtorch_model`, forward on `torch.randn(4, 10)` | Output `(4, 2)`, exit 0, ~12 s | Install needed `pip install -e . --no-deps` from the repo root, not the README's path |
| [tetrisg-20261104](tetrisg-20261104/) | 26 TetrisG-SDK | 2026-11-04 | TetrisG Python part only (stdlib), config cnn8-3 + group 2 | VW-SDK 48, optimal PW shape 8x4x16x42, grouped Total CC 32.0 | NeuroSim C++ part not built; no licence file found upstream |
| [openacm-20261105](openacm-20261105/) | 25 OpenACM | 2026-11-05 | Two stdlib-only v2 generators (multiplier, SRAM) | 8-bit multiplier RTL generated (`Exact_8bit.v`, `Appro4_2_8bit.v`, `Log_our_8bit.v`) | SRAM step produced no change — shipped `sram.v` already is 16x8; PE/backend not attempted |
| [asim-20261116](asim-20261116/) | 44 ASiM | 2026-11-16 | ResNet-18 / CIFAR-10, W8A8 bit-serial, ADC 8-bit, nrow 255, no noise, CPU | 92.00% (46/50) on a 50-image subset, ~7.5 min | Simulator estimate on a tiny subset; scratch clone patched only to build the selected model instead of all 17 |
| [asim-noise005-20261120](asim-noise005-20261120/) | 44 ASiM | 2026-11-20 | Same 50-image subset, noise sigma 0.0 → 0.05 (config unit is %) | 92.00%, identical misses (0→8, 2→6, 4→1, 7→2) | 0.05% ≈ 0.13 LSB, below the paper's 1 LSB claim; single unseeded run |
