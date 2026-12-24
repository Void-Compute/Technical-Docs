# Investigations

Deep-dive investigation reports.

- **[Isaac_RT_VRAM_Investigation.md](Isaac_RT_VRAM_Investigation.md)** — Root-cause analysis of the ~7.6 GB VRAM overhead of Isaac Sim's RTX pipeline on AMDVLK/PAL: a procedural-intersection shader with 39 identical constant-table arrays forces a 114,512-byte per-thread stack, causing PAL's scratch ring to reserve 124,000 × 32 × 1,922 = 7,626,496,000 bytes at the first trace. Documents the control experiments, the SPIR-V constant-array merge fix (stack 124,000 → 14,288 B), and remaining open items.
- **[JF2027_report_outline.md](JF2027_report_outline.md)** — Outline for the Jugend forscht 2027 project report.
