# Blood v0.0.22 gaps encountered while building `pkg/film`

Compiler used: `blood 0.0.22 (#22a8a91f, store vintage #97d9c993)`.
Checkout at the start of this work: `4da83b48bc023f9685db230cc05a2ab8d3400845`.
Implementation commit recorded in the receipt: `d126fa217187510479cca326abbfed6c31d07f4c`.

These are observed holes in this tree, not guessed language differences.

## Missing names from the film brief

- There is no `BKIR` module, type, or CLI in this repository.
- There is no `provide Radiance` package. `pkg/film` defines `service Radiance` as the linear HDR `rgba32float` producer.
- `@derive(SoA)` is not the live spelling. The derive is `@derive(std.SoA)`.
- `effect FilmStock` is not a Blood form. The live form is `service FilmStock` plus `layer FilmStock.Cpu`.
- `blood test --gpu-parity` is not a flag. `blood test --help` rejects it as `unknown flag '--gpu-parity'`.
- There is no `__trap_mask` symbol in `std` or `compiler`. Gate 2 scans `rgba32float` / `rgba8` for NaN/Inf and requires the harness not to trap.

## GPU / UI host

- `pkg/gpu` is a handle contract plus `Gpu.Sim`. The README states it has no in-repo consumers. `Gpu.Sim.compile_shader` records WGSL bytes and does not execute compute kernels.
- `pkg/ui` Linux links `optional=wgpu_native` for the retained UI host. This VM's `blood`/`ui` build reported `ui linux: built without Wayland/XCB/xkbcommon headers; native window host unavailable`. `film.demo.main` therefore returns `2`.
- `pkg/ui/web` is a frame-snapshot adapter (`Surface`, JS host). It exposes no WebGPU compute API for FilmStock passes.
- No NVIDIA device is present (`nvidia-smi` is absent). RTX 4070 Super budgets cannot be measured here.

## Package API limits

- `audio.Buffer.samples` is package-private, so `pkg/film` cannot fill a `Buffer` from outside `pkg/audio`. The score uses `audio.PolyBlepOsc`, `audio.SR`, and `audio.equal_power_pan`, and keeps PCM in `Vec<f32>`.
- `std.json.encode_pretty<FilmReceipt>` typechecked, but native `blood build film.main` refused the call as `unsupported generics`. The receipt is written with a hand-built JSON object instead.
- A helper named `verify_main` is not a program root, so it cannot `provide { std.sys.Host }`. The verifier entry is `film.main`. The player entry is `film.demo.main`.

## Workarounds used

- CPU reference kernels implement the three FilmStock passes and the WGSL sources are compiled through `gpu.Gpu` under `provide { gpu.Gpu.Sim }`.
- Pass 2 parity compares the production CPU path with an independent scalar re-evaluation of the same H&D / dye formula (`<= 1e-5`). That is not a hardware WGSL dispatch.
- Gate 3 records CPU wall-clock times at 1920x1080. The 41.6 ms / 3.0 ms targets remain a local RTX 4070 Super re-run.
