# Jugend forscht 2027 — Berichtsentwurf (15 Seiten)

> **Document status:** PLANNED - Outline for the Jugend forscht 2027 report; the report is not yet written. See [status convention](../../README.md#document-status-convention).


**Arbeitstitel:** Ghost — OptiX-Raytracing auf AMD-GPUs: API-Übersetzung, Evaluierung und Grenzen am Beispiel von Blender Cycles und Isaac Sim
**English:** Ghost — OptiX Ray Tracing on AMD GPUs: API Translation, Evaluation and Limits

**Fachgebiet:** Mathematik/Informatik
**Leitfrage:** Inwieweit lässt sich eine NVIDIA-gebundene Raytracing-API (OptiX 8.1) durch eine Interoperabilitätsschicht auf AMD-RDNA3-Hardware ausführen, und wo liegen die Grenzen in Korrektheit, Leistung und Speicher?

**Teilfragen:**
1. Architektur: Wie lässt sich OptiX 8.1 auf einer Nicht-NVIDIA-GPU abbilden (ABI-Shim, PTX-Rewriting, Vulkan-Ray-Query-Wavefront)?
2. Leistung/Korrektheit: Wie schnell und wie genau arbeitet das Verfahren im Vergleich zu Software-Traversal (Backend H) und nativer HIP-Referenz?
3. Fallstudie Speicher: Woraus resultiert der ~7,6-GB-VRAM-Anstieg von Isaac Sim auf AMD (AMDVLK/PAL), und wie lässt er sich erklären?

> Wording-Regel: „auf AMD-Hardware ausgeführt über eine Übersetzungsschicht“ — nicht „nativ auf AMD portiert“. Pro Komponente präzise: initialisiert / JIT-kompiliert / ausgeführt / korrekt / Performance gemessen / offen.

---

## Seitenbudget (Text = 15 S.; Titel, Inhaltsverzeichnis, Literatur, Anhang zählen i. d. R. nicht — aktuelles Jufo-Template prüfen)

| Abschnitt | Seiten |
|---|---|
| 1 Einleitung | 1,5 |
| 2 Grundlagen & Stand der Technik | 2,5 |
| 3 Systemarchitektur & Methodik | 4,0 |
| 4 Ergebnisse | 4,0 |
| 5 Diskussion | 2,0 |
| 6 Zusammenfassung & Ausblick | 1,0 |
| **Summe** | **15,0** |

Zusätzlich (nicht auf die 15 Seiten): Titelblatt, Inhaltsverzeichnis, Abkürzungen/Glossar, Literaturverzeichnis, Anhang (Testprotokoll, Evidenzliste, Hardware), Erklärung der Selbstständigkeit + Hilfsmittel/KI.

---

## 1 Einleitung (~1,5 S.)

- **Motivation:** NVIDIA dominiert mit CUDA/OptiX die GPU-Compute- und Raytracing-Ökosphäre; Software wie Isaac Sim setzt RTX/OptiX voraus. Wer nur eine AMD-GPU hat (Kosten, Verfügbarkeit, Lehre/Forschung, Hardware-Nachhaltigkeit), ist ausgeschlossen. Vendor Lock-in ist ein praktisches Zugangsproblem.
- **Problem:** OptiX ist geschlossen, hardware- und treibergebunden; AMD bietet mit Vulkan KHR Ray Tracing / Ray Query eine offene Hardware-Raytracing-Schnittstelle.
- **Forschungsfragen** (siehe oben).
- **Abgrenzung:** Kein vollständiger GPU-Treiber, keine vollständige Portierung aller Anwendungen; Fokus auf OptiX-Raytracing, exemplarisch Blender Cycles + Isaac Sim; einzelne GPU (RX 7800 XT, Windows).

## 2 Grundlagen & Stand der Technik (~2,5 S.)

- **Begriffe:** CUDA Driver/Runtime, PTX, NVRTC; ZLUDA (CUDA→HIP); HIP/ROCm; Vulkan Ray Tracing (BLAS/TLAS, Ray Query, SPIR-V); AMDVLK/PAL/LLPC.
- **OptiX 8.1:** Host-ABI (48 Slots / 384 B Funktionstabelle), Module/Program Groups/Pipelines, Acceleration Structures, SBT, Device-Intrinsics (`optixTrace`, Payload, Any-Hit/Closest-Hit/Miss).
- **Verwandte Arbeiten:** ZLUDA, HIP RT, Vulkan-Treiber, DXVK/Wine/Proton als etablierte API-Übersetzungsschichten; einordnen, was Ghost beiträgt (eigene OptiX-Implementierung + Hardware-Traversal über Vulkan Ray Query).
- Kurze Tabelle: API-Schicht → NVIDIA-Original → Ghost-Ersatz → AMD-Ziel.

## 3 Systemarchitektur & Methodik (~4,0 S.)

### 3.1 Gesamtarchitektur (Abbildung 1)
- Rust-Orchestrator (`ghost_amd.exe`): Hardware-Erkennung, Kompatibilitätsprofil, Dependency-Setup, JIT-Bau/Deployment der Shims, Shell/Cleanup.
- Schichten: Loader/Identität → CUDA-Shim/Interop → OptiX-Shim → Backends → AMD-Hardware.
- **Nur saubere Teile beschreiben** (keine Zertifikats-/Signatur-Umgehungsdetails; siehe Abschnitt 5.3 und Sanitization-Checkliste).

### 3.2 CUDA-Pfad
- `nvcuda.dll`-Router (`cuGetProcAddress`), Weiterleitung an ZLUDA/HIP; Ergänzungen: External-Memory/Semaphore-Interop (`ghost_cuda_interop`), Fatbin-Dekodierung/PTX-Auswahl, PTX-Call-Prototyp-Rewriting, Speicher-Bilanz.
- CUDART-Shim direkt auf HIP; NVRTC-Tee (Weiterleitung + Mitschrieb der erzeugten .cu/.ptx als Korpus).

### 3.3 OptiX-Shim (`nvoptix.dll`)
- Ein Binary, mehrere Modi: stub / capture / soft (S) / core-h (H) / core-v (V) / core-c (C) / denoiser (D).
- ABI-Tabelle exakt (OptiX 8.1); Handle-Registries; Logging; Evidenzregeln.

### 3.4 Backends (Tabelle)
| Backend | Traversal | App-PTX | Rolle |
|---|---|---|---|
| S (soft) | CPU, linearer Dreieckstest | nein (festes Shading) | Referenz/Test ohne GPU |
| H (core-h) | Software auf AMD (HIP) | ja, via ZLUDA | semantische Basis |
| V (core-v) | Vulkan Ray Query | teils | Hardware-Traversal |
| C (core-c) | Vulkan Ray Query | ja (gather/commit) | Standard, schnellster Pfad |
| D | — | — | OIDN-Denoising |

### 3.5 Backend C im Detail (Abbildung 2)
- Gather → Vulkan-Ray-Query → Commit-Wavefront; Zero-Copy über exportierten Win32-External-Memory → HIP-Import.
- Any-Hit über Kandidatenlisten (bis 8 pro Strahl), SBT-Dispatch je Hitgroup-Ordinal, Shadow-Ray-Hitgroups.
- ZLUDA-Randbedingungen: keine wertrückgebenden Getter (State-Pointer-Cache + direkte Loads), keine Multi-Return-Funktionen, 32-Payload-Traces als Void-Calls, ~1,1-MB-Modulgrenze, Caches für Travlib/Dispatcher/Modul.
- Kein stiller Fallback in C (Fehler brechen Launch ab, damit keine 400-s-Fehltests als Erfolg durchgehen).

### 3.6 Evaluationsdesign & Testumgebung
- Hardware/Software: RX 7800 XT (RDNA3, 16 GB), Windows, AMDVLK-Treiber, ZLUDA, Blender 5.2.3, Isaac Sim 6.2 (Newton Physics), ggf. Intel-Laptop als CPU-Testumgebung.
- Szenen: 64×64-Würfel (byte-identischer Referenztest), „Overkill“-Szene 512×512, 32 spp, ohne Denoising; Isaac-Sim-Viewport; VRAM-Messreihen.
- Metriken: Wanduhrzeit, mittlere absolute RGB-Differenz vs. native HIP-Referenz, Strahl-Hit-Mismatches, VRAM-Delta, FPS; Evidenzklassen [VERIFIED]/[INFERRED]/[OPEN].

## 4 Ergebnisse (~4,0 S.)

### 4.1 Kompatibilitätsmatrix (Tabelle)
Komponente | genutzte APIs | Status (init/JIT/exec/korrekt) | Evidenz | Performance | offener Fehler
- Blender Cycles (CUDA/OptiX), Isaac Sim RTX-Viewport, Warp 1.13, PhysX, PyTorch/ONNX Runtime (nur was belegt ist; nichts unbewiesen als „läuft“ eintragen).

### 4.2 Performance Blender Cycles (Overkill-Szene, 512×512, 32 spp)
- H-Baseline 438,2 s → C 2,04–2,41 s (Median 2,15 s) ≈ 204×.
- Mehrfach-Render: 2,0 s + 1,0 s; drei Renders 2,27 + 0,94 + 0,92 s.
- Aufschlüsselung: C-Phasen ~0,2 s; Rest Cycles-Setup/BVH/Film; Caches.
- Abbildung: Balkendiagramm H vs. C + Zeitanteile.

### 4.3 Korrektheit & Genauigkeit
- 64×64-Würfel: byte-identisch zu H (0/4096, 0/425).
- Direkterstrahl-Test über 65.536 Strahlen: 1 Mismatch (Dreieckskanten-Gleichstand).
- Gegen native HIP (256×256, 64 spp): mittlere abs. Differenz 37,3 (mit Any-Hit) vs. 46,9 (ohne); verbleibende Abweichung offen (u. a. ~13 % dunklere Objekte, Schattenterm-Semantik; Partial-Tile-Halo bei 8 spp).

### 4.4 Fallstudie VRAM (Isaac Sim / AMDVLK)
- Sprung +7,6–8,1 GB beim ersten `vkCmdTraceRaysKHR`.
- Formel: `RayGen 3.568 + max(340, 1.776, 114.512+592) + 3·1.776 = 124.000 B` pro Thread; Scratch-Ring `124.000 × 32 × 1.922 = 7,626,496,000 B`.
- Ursache: 20 von 178 RT-Pipeline-Libraries teilen dasselbe 703.284-B-Intersection-SPIR-V-Modul mit 39 lokalen Arrays (28×112 B); LLPC-Stack 114.512 B.
- Gegenrechnung ohne diese Libraries: 10.672 B → ~656 MB (≈ −7 GB).
- Getestete Hebel: `CpsFlags=0` wirkungslos, `LlpcRaytracingMode=Legacy` nur ~0,5 GB; Ghost-Layer nachweislich nicht Ursache (Standalone-Reproduktion).
- Offen: SPIR-V-Optimierung/Mitigation; PhysX 719 & 4 fps beim Start der Simulation.

### 4.5 Rezeption (kurz)
- Open-Source-Repo: 112 Stars, 50 Mitglieder Discord (organisch), 38 Beta-Anmeldungen; einordnen als Hinweis auf Bedarf/Verwertung, nicht als wissenschaftliches Ergebnis.

## 5 Diskussion (~2,0 S.)

- **Interpretation:** Hardware-Raytracing über Vulkan Ray Query ist der entscheidende Faktor (~200×); Architektur ist modular (ein ABI, mehrere Backends).
- **Fehlerquellen:** ZLUDA-ABI-Grenzen, SBT/Hitgroup-Semantik, Speicher-Import-Lebenszyklus (132 Imports → 3); Generalisierbarkeit begrenzt auf eine GPU/Windows/ZLUDA-Stand; Fidelity-Lücke und PhysX-Fehler offen.
- **Vendor Lock-in & Interoperabilität:** warum Signatur-/Identitätsprüfungen eine technische Interposition erzwingen; Trennung von Forschung (lokal) und Veröffentlichung (sauber); keine Verbreitung proprietärer Komponenten; Interoperabilitätsforschung als Motivation.
- **Grenzen der Arbeit:** Einzelmessungen teils mit Cache-Effekten; wenige Szenen; keine native RTX-Vergleichsmessung; Fallstudie treiberversionsabhängig.
- **Verwertung:** Open Source, Community, sanierte technische Reports für Blender-/Isaac-/ROCm-Community.

## 6 Zusammenfassung & Ausblick (~1,0 S.)

- Drei Kernergebnisse in je einem Satz (Architektur, 204×-Beschleunigung bei 37,3 Farbabweichung, 7,6-GB-Ursache).
- Ausblick: PhysX-719-Root-Cause, Fidelity-Fix, SPIR-V-Stack-Mitigation (7 GB → 656 MB), weitere GPUs/Anwendungen, Linux, reproduzierbare Benchmarks, sanierte Veröffentlichung.

## Literatur (Auswahl)
ZLUDA; NVIDIA OptiX SDK/Doku; Vulkan-Spezifikation (KHR_acceleration_structure, KHR_ray_query); AMDVLK/PAL/LLPC-Quellen; Intel OIDN; Blender Cycles; Isaac Sim Docs; DXVK/Wine/Proton als API-Translation-Referenzen.

## Anhang (nicht auf 15 S.)
- Hardware-/Softwarekonfiguration, Testkommandos, Evidenz- und Log-Auszüge, Glossar, Liste der Upstream-Komponenten und eigener Beiträge.

---

## Abbildung 1 — Gesamtarchitektur (Mermaid)

```mermaid
flowchart TB
    subgraph APPS["Anwendungen"]
        BL["Blender Cycles"]
        IS["Isaac Sim 6.2 / nrend / Warp / PhysX"]
    end

    subgraph ORCH["Ghost-Orchestrator (Rust, ghost_amd.exe)"]
        BOOT["Hardware-Profil & Dependency-Setup"]
        DEPLOY["JIT-Bau & Deployment der Shims"]
    end

    subgraph SHIMS["API-Übersetzungsschichten"]
        NVC["nvcuda.dll Router / CUDA-Shim"]
        CUD["cudart64_12 Shims"]
        NVO["nvoptix.dll (OptiX 8.1)"]
        NVR["nvrtc64_112_0 Tee"]
        INT["ghost_cuda_interop"]
        VKL["VK_LAYER_GHOST_SPOOF"]
    end

    subgraph OPTIX["OptiX-Backends in nvoptix.dll"]
        S["S: CPU-Raytracer"]
        H["H: PTX auf ZLUDA/HIP"]
        V["V: Vulkan-Ray-Query"]
        C["C: Gather → Vulkan-RT → Commit"]
        D["D: OIDN-Denoising"]
    end

    ZLUDA["ZLUDA"]
    HIP["HIP / amdhip64_7"]
    VKR["Vulkan KHR Ray Tracing (BLAS/TLAS, Ray Query)"]
    GPU["AMD Radeon RX 7800 XT (RDNA3)"]

    ORCH --> DEPLOY
    DEPLOY --> SHIMS
    BL --> NVO
    IS --> NVO
    IS --> NVC
    NVC --> NVR
    NVC --> ZLUDA
    CUD --> HIP
    NVO --> OPTIX
    C --> H
    H --> ZLUDA
    ZLUDA --> HIP
    C --> VKR
    V --> VKR
    INT --> HIP
    C -. "Zero-Copy External Memory" .- INT
    VKR --> GPU
    HIP --> GPU
    S --> CPU["CPU"]
    VKL -. "App-sichtbares Vulkan" .-> VKR
```

## Abbildung 2 — Backend C: Frame-Pfad (Mermaid)

```mermaid
flowchart LR
    A["App: optixModuleCreate (PTX)"] --> B["PTX-Rewrite _optix_* → _ghost_*\nModule-Cache (Hash)"]
    B --> C["optixLaunch\nTravlib + Dispatcher + App-PTX\n(ZLUDA/HIP)"]
    C --> D["Gather:\nThreads an Trace-Sites schreiben\nStrahl → sRay, return"]
    D --> E["Vulkan Ray Query\nBLAS/TLAS-Spiegel + Compute-Shader\n→ sHit / sCand"]
    E --> F["Commit:\nState laden, Any-Hit (Kandidaten),\nCH/Miss-Dispatch, Shading fortsetzen"]
    F --> G{"Weitere Traces?"}
    G -- ja --> D
    G -- nein --> H["Framebuffer / Film"]
    D -. "zero-copy Win32 External Memory" .- E
```

---

## Abstract-Entwurf (DE, ~150 Wörter)

Ghost ist eine Interoperabilitätsschicht, die NVIDIA-gebundene CUDA- und OptiX-Anwendungen auf AMD-RDNA3-GPUs ausführbar macht. Kernstück ist eine eigene Implementierung der OptiX-8.1-Schnittstelle, welche Anwendungs-PTX über ZLUDA/HIP ausführt und Raytracing-Aufrufe als Wavefront an eine Vulkan-Ray-Query-Pipeline auf der Hardware-Raytracing-Einheit der AMD-GPU weiterleitet. An Blender Cycles und Isaac Sim wird gezeigt, dass Hardware-Raytracing auf AMD grundsätzlich funktioniert: Die Renderzeit sinkt gegenüber reinem Software-Traversal von 438 s auf 2,15 s (~204×), bei einer mittleren Farbabweichung von 37,3 zur nativen HIP-Referenz. Eine Speicher-Fallstudie führt den VRAM-Anstieg von Isaac Sim um ~7,6 GB auf ein einziges prozedurales Intersection-Shader-Modul zurück, dessen 114,5 KB großer Stack von AMDVLK/PAL über alle Wave-Slots reserviert wird. Offen bleiben u. a. ein PhysX-Fehler (719) und ein Helligkeitsdefizit bei Objekten.

## Eigenleistung / Hilfsmittel — Bausteine für die Erklärung

- Solo, 8 Monate, Eigeninitiative ohne technische Betreuung; alle Architektur-, Implementierungs- und Messentscheidungen selbst.
- Upstream-Fremdkomponenten klar nennen (ZLUDA, HIP/ROCm, OIDN, Slang, Blender, Isaac Sim).
- KI-/LLM-Unterstützung als Werkzeug deklarieren (OpenRouter-Modelle), eigene Verantwortung für Design, Verifikation, Ergebnisse.
- Evidenzbasierte Arbeitsweise: [VERIFIED]/[INFERRED]/[OPEN], Messprotokolle, Reproduktionskommandos.
- Open Source (AGPL-3.0) + Community (GitHub-Stars, Discord, Beta-Anmeldungen) als Verwertungsnachweis.

## Sanitization-Checkliste für spätere Veröffentlichung („Ghost Technical Reports“)

**Nicht veröffentlichen / vorher entfernen:**
- Wintrust-/Crypt32-/SetupAPI-/CUPTI-Shim-Code, Zertifikats-Assets, `signed_decoy.dll`, Registry-/System32-Deployment-Details, exakte Umgehungsprozeduren.
- Extrahierte proprietäre Header/Texte/Binaries (NVIDIA SDK-Auszüge, nrend-Strings, NVIDIA-Binaries, Isaac-Sim-Binaries).
- Persönliche Pfade, Tokens, Keys, Logs mit sensiblen Daten.

**Veröffentlichungskandidaten:**
- Architektur, Backend-S/H/C/V-Design, Messmethodik, Benchmarks, VRAM-Analyse, Kompatibilitätsmatrix, Fehlerklassifikation.
- Code-Trennung: öffentlicher „clean core“ (AGPL) vs. research-only/privater Teil; Doku unter CC-BY-4.0.
- Report-Reihe: TR-1 „OptiX Translation on RDNA3“, TR-2 „VRAM Scratch-Ring Analysis in AMDVLK/PAL“, TR-3 „Compatibility Matrix NVIDIA-Stack auf AMD“.
- Disclaimer: unabhängiges Interoperabilitätsforschungsprojekt, keine Verbindung zu NVIDIA/AMD; keine Umgehungsanleitungen.
