# Vulkan Ray-Tracing Benchmarks — RDNA 2/3/3.5/4 vs NVIDIA

> **Document status:** HISTORICAL - External benchmark reference data compiled for comparison; not project output. See [status convention](../../README.md#document-status-convention).

**Compiled:** 2026-12-26 · reference data for the Ghost project
**Purpose:** baseline comparison for **Vulkan KHR ray tracing** workloads (the API the Omniverse/Isaac RTX renderers actually use), as a counterweight to Blender Cycles/OptiX numbers.

> **Read the caveats first (bottom of file).** GravityMark numbers are user-submitted single-GPU bests from the public hierarchy (not medians, not controlled), several entries are obvious mislabels (iGPUs, engineering samples), and driver/OS/clock vary per entry. Treat them as directional.
>
> **Ratio columns:** `vs RTX 4070` = score ÷ 30,759 · `vs RTX 2080 Ti` = score ÷ 25,606. 1.00× = parity with that card; >1.00× = faster.

---

## 1. GravityMark — Ray Tracing, Vulkan, 4K (3840×2160), single GPU

Source: <https://gravitymark.tellusim.com/hierarchy> (`api=vk&render=ray&size=4k&mode=one`), pages 0–4, fetched 2026-12-26.
Score / FPS as shown in the hierarchy. "RADV" = Linux Mesa RADV; otherwise Windows Vulkan.

### AMD

| # | GPU | Arch | Score | FPS | OS / driver | vs RTX 4070 | vs RTX 2080 Ti |
|---:|---|---|---:|---:|---|---:|---:|
| 4 | Radeon RX 7900 XTX | RDNA 3 | 58,026 | 347.4 | Linux | **1.89×** | **2.27×** |
| 6 | Radeon RX 7900 XTX | RDNA 3 | 55,643 | 333.2 | Linux (RADV NAVI31) | 1.81× | 2.17× |
| 14 | Radeon RX 9070 XT | RDNA 4 | 43,512 | 260.5 | Linux (RADV GFX1201) | 1.41× | 1.70× |
| 16 | Radeon RX 9070 XT | RDNA 4 | 42,891 | 256.8 | Windows | 1.39× | 1.68× |
| 18 | Radeon RX 9070 | RDNA 4 | 41,949 | 251.2 | Linux (RADV GFX1201) | 1.36× | 1.64× |
| 19 | Radeon RX 7900 XT | RDNA 3 | 41,853 | 250.6 | Windows | 1.36× | 1.63× |
| 21 | Radeon RX 7900 XT | RDNA 3 | 41,245 | 247.0 | Linux (RADV NAVI31) | 1.34× | 1.61× |
| 22 | Radeon RX 9070 / RX 9070 XT ("Device 7550", Navi 48) | RDNA 4 | 40,447 | 242.2 | Linux | 1.31× | 1.58× |
| 31 | Radeon RX 6950 XT | RDNA 2 | 37,116 | 222.2 | Windows | 1.21× | 1.45× |
| 33 | Radeon RX 9070 | RDNA 4 | 36,717 | 219.8 | Windows | 1.19× | 1.43× |
| 34 | Radeon AI PRO R9700 | RDNA 4 | 36,397 | 217.9 | Linux (RADV GFX1201) | 1.18× | 1.42× |
| 38 | Radeon RX 6900 XT | RDNA 2 | 33,398 | 200.0 | Windows | 1.09× | 1.30× |
| 39 | Radeon RX 6950 XT | RDNA 2 | 32,905 | 197.0 | Linux (RADV NAVI21) | 1.07× | 1.29× |
| 40 | Radeon RX 6800 XT | RDNA 2 | 32,741 | 196.0 | Windows | 1.06× | 1.28× |
| 42 | Radeon RX 7800 XT | RDNA 3 | 31,780 | 190.3 | Linux (RADV NAVI32) | 1.03× | 1.24× |
| 43 | Radeon RX 6900 XT | RDNA 2 | 31,596 | 189.2 | Linux (RADV NAVI21) | 1.03× | 1.23× |
| 47 | Radeon RX 7800 XT | RDNA 3 | 29,394 | 176.0 | Linux | 0.96× | 1.15× |
| 48 | Radeon RX 7900 GRE | RDNA 3 | 29,070 | 174.1 | Linux | 0.95× | 1.14× |
| 49 | Radeon RX 7900 GRE | RDNA 3 | 28,442 | 170.3 | Windows | 0.92× | 1.11× |
| 53 | RADV SIENNA_CICHLID | RDNA 2 (iGPU?) | 25,659 | 153.6 | Linux | 0.83× | 1.00× |
| 55 | Radeon RX 6800 | RDNA 2 | 25,135 | 150.5 | Windows | 0.82× | 0.98× |
| 58 | Radeon RX 9070 GRE | RDNA 4 | 23,019 | 137.8 | Windows | 0.75× | 0.90× |
| 63 | Radeon RX 6750 XT | RDNA 2 | 21,613 | 129.4 | Windows | 0.70× | 0.84× |
| 65 | Radeon RX 7700 XT | RDNA 3 | 21,362 | 127.9 | Linux | 0.69× | 0.83× |
| 66 | Radeon RX 6700 XT | RDNA 2 | 21,180 | 126.8 | Linux | 0.69× | 0.83× |
| 67 | Radeon Pro W6800 | RDNA 2 | 21,140 | 126.6 | Linux (RADV NAVI21) | 0.69× | 0.83× |
| 68 | Radeon RX 6750 XT | RDNA 2 | 21,014 | 125.8 | Linux (RADV NAVI22) | 0.68× | 0.82× |
| 69 | Radeon RX 9060 XT | RDNA 4 | 20,981 | 125.6 | Linux (RADV GFX1200) | 0.68× | 0.82× |
| 74 | Radeon RX 6700 XT | RDNA 2 | 20,132 | 120.5 | Linux (RADV NAVI22) | 0.65× | 0.79× |
| 75 | Radeon RX 9060 XT | RDNA 4 | 20,089 | 120.3 | Windows | 0.65× | 0.78× |

Excluded as clearly invalid/ambiguous iGPU or engineering-device submissions: `Raphael (rev c5/cb/c2/c1/c7)` (Ryzen 7000 iGPU, 2 CU) shown at 34k–50k, `Phoenix1/3` (Ryzen 7000/8000 iGPU), `Device 13c0` (Radeon 610M, RDNA 2-based 2-CU iGPU in Ryzen 7000 "Raphael" / Ryzen 9000 "Granite Ridge" desktop CPUs) shown at 31,572, and `Radeon Graphics` entries — they appear at levels no 2-CU iGPU can reach and contradict every other source.

### NVIDIA

| # | GPU | Score | FPS | OS / driver | vs RTX 4070 | vs RTX 2080 Ti |
|---:|---|---:|---:|---|---:|---:|
| 1 | GeForce RTX 5090 | 80,810 | 483.9 | Windows | **2.63×** | **3.16×** |
| 2 | RTX PRO 6000 Blackwell Workstation | 72,656 | 435.0 | Linux | 2.36× | 2.84× |
| 3 | GeForce RTX 4090 | 72,196 | 432.3 | Windows | 2.35× | 2.82× |
| 5 | GeForce RTX 5080 | 57,036 | 341.5 | Windows | 1.85× | 2.23× |
| 7 | GeForce RTX 4080 | 51,852 | 310.5 | Linux | 1.69× | 2.02× |
| 10 | GeForce RTX 4080 SUPER | 48,416 | 289.9 | Windows | 1.57× | 1.89× |
| 11 | RTX 5000 Ada Generation | 45,658 | 273.4 | Windows | 1.48× | 1.78× |
| 12 | GeForce RTX 5070 Ti | 44,766 | 268.0 | Linux | 1.46× | 1.75× |
| 13 | GeForce RTX 4070 Ti SUPER | 44,443 | 266.1 | Linux | 1.44× | 1.74× |
| 15 | RTX PRO 4500 Blackwell | 43,290 | 259.2 | Linux | 1.41× | 1.69× |
| 17 | GeForce RTX 5090 Laptop GPU | 42,616 | 255.2 | Windows | 1.39× | 1.66× |
| 23 | GeForce RTX 4070 Ti | 39,844 | 238.6 | Windows | 1.30× | 1.56× |
| 26 | GeForce RTX 3090 Ti | 39,000 | 233.5 | Windows | 1.27× | 1.52× |
| 28 | GeForce RTX 3080 Ti | 38,247 | 229.0 | Windows | 1.24× | 1.49× |
| 29 | GeForce RTX 5070 | 38,183 | 228.6 | Windows | 1.24× | 1.49× |
| 30 | GeForce RTX 3090 | 37,446 | 224.2 | Windows | 1.22× | 1.46× |
| 36 | GeForce RTX 3080 | 33,871 | 202.8 | Windows | 1.10× | 1.32× |
| 37 | GeForce RTX 4070 SUPER | 33,466 | 200.4 | Windows | 1.09× | 1.31× |
| 41 | GeForce RTX 4080 Laptop GPU | 31,783 | 190.3 | Windows | 1.03× | 1.24× |
| 45 | GeForce RTX 3070 | 31,125 | 186.4 | Linux | 1.01× | 1.22× |
| 46 | GeForce RTX 4070 | 30,759 | 184.2 | Windows | 1.00× | 1.20× |
| 51 | GeForce RTX 3070 Ti | 26,417 | 158.2 | Windows | 0.86× | 1.03× |
| 52 | GeForce RTX 5060 Ti | 25,925 | 155.2 | Windows | 0.84× | 1.01× |
| 54 | GeForce RTX 2080 Ti | 25,606 | 153.3 | Windows | 0.83× | 1.00× |
| 59 | GeForce RTX 3080 Ti Laptop GPU | 22,585 | 135.2 | Windows | 0.73× | 0.88× |
| 60 | GeForce RTX 5060 | 22,291 | 133.5 | Linux | 0.72× | 0.87× |
| 61 | GeForce RTX 4060 Ti | 22,160 | 132.7 | Linux | 0.72× | 0.87× |
| 64 | Quadro RTX 8000 | 21,502 | 128.7 | Windows | 0.70× | 0.84× |
| 70 | GeForce RTX 3080 Laptop GPU | 20,958 | 125.5 | Windows | 0.68× | 0.82× |
| 71 | GeForce RTX 3060 Ti | 20,527 | 122.9 | Windows | 0.67× | 0.80× |
| 72 | GeForce RTX 3070 Ti Laptop GPU | 20,427 | 122.3 | Windows | 0.66× | 0.80× |
| 73 | RTX A4000 | 20,343 | 121.8 | Windows | 0.66× | 0.79× |

### Intel (for completeness)

| # | GPU | Score | FPS | OS | vs RTX 4070 | vs RTX 2080 Ti |
|---:|---|---:|---:|---|---:|---:|
| 56 | Arc Pro B70 Graphics | 24,282 | 145.4 | Windows | 0.79× | 0.95× |
| 62 | Graphics (BMG G31) | 21,811 | 130.6 | Linux | 0.71× | 0.85× |

### Key ratios (GravityMark RT / Vulkan / 4K)

| Comparison | vs RTX 4070 | vs RTX 2080 Ti |
|---|---:|---:|
| RX 7800 XT (31,780 RADV) | **1.03×** | **1.24×** |
| RX 7800 XT (29,394) | 0.96× | 1.15× |
| RX 7800 XT vs RTX 4070 SUPER (33,466) | 0.88–0.95× | 1.15–1.24× |
| RX 9070 XT (42,891–43,512) | **1.39–1.41×** | **1.68–1.70×** |
| RX 9070 XT vs RTX 4070 Ti SUPER (44,443) | 0.97–0.98× | 1.74× |
| RX 9070 XT vs RTX 5070 Ti (44,766) | 0.96–0.97× | 1.75× |
| RX 7900 XTX (58,026) | 1.89× | 2.27× |
| RX 7900 XTX vs RTX 5080 (57,036) | 1.02× | 2.23× |
| RX 7900 XTX vs RTX 4090 (72,196) | 0.80× | 2.82× |
| RX 6800 XT (32,741) | 1.06× | 1.28× |
| RX 6800 XT / RX 7800 XT | 1.03× | — |
| RTX 4080 Laptop (31,783) / RX 7800 XT (31,780 RADV) | 1.00× | 1.24× |
| RX 7800 XT / RTX 3080 Laptop (20,958) | 1.40–1.52× | 1.40–1.52× |
| RTX 4070 (30,759) | 1.00× | 1.20× |
| RTX 2080 Ti (25,606) | 0.83× | 1.00× |

---

## 2. GPUScore: Breaking Limit Ultra — Vulkan, native FPS (wccftech run, Jul 2024)

Source: <https://wccftech.com/basemark-breaking-limit-ray-tracing-benchmark-tested-with-nvidia-amd-intel-gpus/> ("Basemark Breaking Limit Ultra (Vulkan)", native FPS, no upscaling). Vulkan RT enabled.

| GPU | Native FPS | FSR2 | DLSS2 | vs RTX 4070 SUPER (29) |
|---|---:|---:|---:|---:|
| RTX 4090 | 60 | 104 | 114 | 2.07× |
| RTX 4080 SUPER | 49 | 92 | 101 | 1.69× |
| RTX 4070 Ti SUPER | 40 | 75 | 83 | 1.38× |
| RX 7900 XTX | 31 | 59 | — | 1.07× |
| RTX 4070 SUPER | 29 | 57 | 64 | 1.00× |
| RX 7900 XT | 29 | 53 | — | 1.00× |
| RTX 3090 | 25 | 48 | 54 | 0.86× |
| RTX 4060 Ti | 17 | 32 | 40 | 0.59× |
| RTX 4060 | 14 | 28 | 37 | 0.48× |
| RTX 3060 Ti | 12 | 23 | 30 | 0.41× |
| Arc A770 | 9 | 16 | — | 0.31× |

(An RTX 2080 Ti column is not available from this table — the 2080 Ti was not part of that test run.)

Phoronix's independent Linux run (RADV vs NVIDIA R555, Jul 2024) adds: **RX 7900 XT "just above 60 FPS" at 1080p, RX 7900 XTX and RTX 4070 "performing similarly"**; Breaking Limit was heavier on AMD drivers (occasional GPU hangs at the time).

---

## 3. Quake II RTX — Vulkan RT

- **RX 7800 XT vs RTX 4070** (pcgamebenchmarks.com, Quake II RTX at four resolutions): RX 7800 XT 142 / 113 / 91 / 74 fps vs RTX 4070 151 / 120 / 96 / 78 fps → **0.94–0.95×**.
- **4K:** RTX 5090 165 fps, RTX 4090 117 fps (gpupoet dataset); **RX 9070 XT ≈ 61 ± 1 fps**, **RX 7800 XT ≈ 39 fps** (OpenBenchmarking.org).

---

## 4. Contrast: Blender Cycles — Blender Open Data medians (OptiX/CUDA vs HIP/ZLUDA)

Source: opendata.blender.org device pages (fetched 2026-12-26). Not Vulkan RT — included only to show why the "0.8×" number was Cycles-specific.

| Device | Backend | Median score | n | vs RTX 2080 Ti |
|---|---|---:|---:|---:|
| RTX 2080 Ti | OptiX/CUDA | 3,028 | 1,628 | 1.00× |
| RX 7800 XT | HIP | 2,425 | 887 | 0.80× |
| RX 7800 XT | [ZLUDA] | 2,733 | 17 | 0.90× |
| RX 6800 XT | HIP | 2,427 | 1,138 | 0.80× |
| RX 7900 XTX | HIP | 4,084 | 2,510 | 1.35× |
| RX 9070 XT | HIP | 3,291 | 1,997 | 1.09× |
| RTX 4060 | OptiX | 3,132 | 2,133 | 1.03× |
| RTX 4070 | OptiX | 5,387 | 3,070 | 1.78× |
| RTX 4070 Laptop GPU | OptiX | 3,587 | 2,264 | 1.19× |
| RTX 4080 | OptiX | 8,679 | 2,929 | 2.87× |
| RTX 5080 | OptiX | 9,158 | 4,025 | 3.02× |

---

## Caveats

1. **GravityMark hierarchy = per-GPU best single-user submissions**, not controlled medians. OS (Windows vs RADV), driver, board model, clocks and CPU vary per row. Some rows are obvious mislabels/outliers (see exclusions above); treat all GravityMark numbers as ±10–20 % noisy.
2. **Breaking Limit** is one vendor-run article (wccftech, 2024, Windows) plus Phoronix's Linux tests; drivers on both sides have changed since (AMD's RADV RT performance improved substantially across 2025).
3. **Quake II RTX** figures come from mixed resolutions/presets across sources; the RX 7800 XT vs RTX 4070 row is one consistent source.
4. **RDNA 3.5** has no trustworthy discrete Vulkan-RT entry in these tables (Strix Halo/Strix Point APUs are absent or mislabeled); assumed close to RDNA 3 per-CU minus bandwidth/laptop limits.
5. **RTX 4070 Laptop** is not present in the GravityMark hierarchy pages captured here; RTX 4080 Laptop (31,783) ≈ RX 7800 XT (31,780) and RTX 3080/3070-Ti Laptop ≈ 20–21k, so a 4070 Laptop would be expected between them (~22–28k) — i.e. plausibly below the RX 7800 XT in this workload.
6. Cycle scores and Vulkan-RT scores **do not agree**: RDNA 3 is ~0.8–0.9× a 2080 Ti / ~1.1× RTX 4070-class in Cycles, but ≈ RTX 4070 (0.96–1.03×) and ~1.15–1.24× a 2080 Ti in GravityMark Vulkan RT.

## Sources

- GravityMark hierarchy (Ray Tracing / Vulkan / 4K / single GPU): <https://gravitymark.tellusim.com/hierarchy?api=vk&mode=one&render=ray&size=4k>
- wccftech — Basemark "Breaking Limit" tested (Jul 2024): <https://wccftech.com/basemark-breaking-limit-ray-tracing-benchmark-tested-with-nvidia-amd-intel-gpus/>
- Phoronix — AMD vs NVIDIA Vulkan Ray-Tracing with Breaking Limit (Jul 2024): <https://phoronix.com/review/breaking-limit-rt-linux>
- Phoronix — RX 9070 / 9070 XT Linux review, page 5 (Breaking Limit, Quake II RTX): <https://www.phoronix.com/review/amd-radeon-rx9070-linux/5>
- gpupoet — Quake II RTX dataset: <https://gpupoet.com/news/quake-ii-rtx-benchmark-launch>
- pcgamebenchmarks — Quake II RTX GPU table: <https://pcgamebenchmarks.com/game/quake-ii-rtx-110187>
- Blender Open Data device pages: <https://opendata.blender.org/devices/>
