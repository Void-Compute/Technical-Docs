# Implementation Plan: Ghost Sandbox

> **Document status:** PLANNED - Design proposal for a standalone instrumentation framework; not part of the released Ghost source. See [status convention](../../README.md#document-status-convention).


> A standalone Windows dynamic binary instrumentation, live memory editing, and universal hardware identity spoofing framework.

## 1. Overview

Ghost Sandbox is a **completely standalone program** — not an NVIDIA-specific tool, not a Ghost submodule. It is a general-purpose framework that can:

1. **Instrument any Windows process** — intercept every API call across ntdll, kernelbase, kernel32, wintrust, crypt32, setupapi, advapi32, dxgi, and more
2. **See everything** — imports, exports, parameters, return values, output structs, registers, vtable dispatches, conditional branches
3. **Edit anything in memory** — patch bytes, replace `JZ` with `JMP`, NOP out checks, modify return values live
4. **Spoof any hardware identity** — define a complete virtual machine profile (CPU, GPU, motherboard, storage, network, BIOS, PCIe, instruction sets) and have every Windows API query return your custom values

### Use Cases
- Reverse engineering DRM / integrity checks in any application
- Testing how software behaves on different hardware configurations
- Debugging driver interactions without owning the physical hardware
- Anti-fingerprinting research
- Hardware compatibility testing

## 2. Hardware Identity Spoofing

The operator defines a complete hardware profile in a single TOML configuration file. Every API that queries hardware returns values from this profile instead of the real system.

### 2.1 Profile Configuration (`profile.toml`)

```toml
[identity]
computer_name = "WORKSTATION-7X"
user_name = "Developer"
machine_guid = "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
volume_serial = "1234-ABCD"
windows_product_id = "00330-80000-00000-AA123"

[cpu]
manufacturer = "GenuineIntel"
brand_string = "Intel(R) Core(TM) i9-14900K"
family = 6
model = 183
stepping = 1
cores_physical = 24
cores_logical = 32
base_clock_mhz = 3200
max_clock_mhz = 6000
l1_cache_kb = 2048
l2_cache_kb = 32768
l3_cache_kb = 36864
socket = "LGA1700"
architecture = "x86_64"

[cpu.features]
SSE = true
SSE2 = true
SSE3 = true
SSSE3 = true
SSE4_1 = true
SSE4_2 = true
AVX = true
AVX2 = true
AVX512F = false
AVX512BW = false
AVX512VL = false
FMA = true
AES_NI = true
POPCNT = true
RDRAND = true
RDSEED = true
BMI1 = true
BMI2 = true
ADX = true
SHA = true
CLMUL = true
F16C = true
MOVBE = true
LZCNT = true
ABM = true
TSX = false
SGX = false
VAES = true
VPCLMULQDQ = true
AVX_VNNI = true

[cpu.cpuid]
# Raw CPUID leaf overrides (leaf -> {eax, ebx, ecx, edx})
# Use this for surgical control over specific CPUID leaves
# "0x0" = { eax = 0x00000020, ebx = 0x756E6547, ecx = 0x6C65746E, edx = 0x49656E69 }

[gpu]
name = "NVIDIA GeForce RTX 4090"
vendor = "NVIDIA"
vendor_id = 0x10DE
device_id = 0x2684
subsystem_id = 0x16F11043
revision = 0xA1
driver_version = "560.94"
vram_mb = 24576
shared_memory_mb = 16384
pcie_gen = 4
pcie_width = 16

[gpu.vulkan]
api_version = "1.3.280"
driver_id = 4                    # VK_DRIVER_ID_NVIDIA_PROPRIETARY
driver_version_raw = 0x22800000
device_type = 2                  # VK_PHYSICAL_DEVICE_TYPE_DISCRETE_GPU

[gpu.directx]
feature_level = "12_2"
shader_model = "6.7"
ray_tracing_tier = "1_1"
variable_rate_shading_tier = 2
mesh_shader_tier = 1

[motherboard]
manufacturer = "ASUS"
product = "ROG MAXIMUS Z790 HERO"
serial = "MB-123456789"
version = "Rev 1.xx"
bios_vendor = "American Megatrends Inc."
bios_version = "2403"
bios_date = "04/15/2024"
bios_mode = "UEFI"
secure_boot = true

[motherboard.smbios]
type = 2
# Raw SMBIOS table overrides if needed

[storage]
[[storage.drives]]
model = "Samsung SSD 990 PRO 2TB"
serial = "S6XNNG0W123456"
firmware = "4B2QJXD7"
type = "NVMe"
interface = "PCIe Gen4 x4"
capacity_gb = 2000
rpm = 0                          # 0 for SSD
smart_temperature_c = 38

[[storage.drives]]
model = "WDC WD4005FZBX-00K5WB0"
serial = "WD-WX12345678"
firmware = "01.01A01"
type = "HDD"
interface = "SATA III"
capacity_gb = 4000
rpm = 7200
smart_temperature_c = 34

[network]
[[network.adapters]]
name = "Intel(R) Ethernet Controller I226-V"
mac = "A8:B1:C2:D3:E4:F5"
vendor_id = 0x8086
device_id = 0x125C
speed_mbps = 2500
ipv4 = "192.0.2.100"

[[network.adapters]]
name = "Intel(R) Wi-Fi 6E AX211 160MHz"
mac = "B2:C3:D4:E5:F6:A7"
vendor_id = 0x8086
device_id = 0x51F0
speed_mbps = 2400
ipv4 = "192.0.2.101"

[memory]
total_gb = 64
speed_mhz = 5600
type = "DDR5"
channels = 2
dimm_count = 2
manufacturer = "G.Skill"
part_number = "F5-5600J3636C16GX2-TZ5NR"
ecc = false

[pcie]
[[pcie.devices]]
bus = 0
device = 2
function = 0
vendor_id = 0x10DE
device_id = 0x2684
class_code = 0x030000         # VGA controller
link_speed = "16.0 GT/s"     # Gen4
link_width = "x16"
bar0_size_mb = 256

[[pcie.devices]]
bus = 0
device = 31
function = 0
vendor_id = 0x8086
device_id = 0x7A04
class_code = 0x060100         # ISA bridge (PCH)
link_speed = "8.0 GT/s"
link_width = "x1"

[monitor]
[[monitor.displays]]
name = "ASUS ROG Swift PG27AQN"
manufacturer = "AUS"
serial = "M1LMQS123456"
resolution_x = 2560
resolution_y = 1440
refresh_rate_hz = 360
hdr = true
color_depth = 10
connector = "DisplayPort 1.4"

[tpm]
present = true
version = "2.0"
manufacturer = "IFX"
```

### 2.2 Spoofing Coverage Matrix

Every hardware query API is intercepted and answered from the profile:

```mermaid
flowchart TD
    subgraph "Application Query"
        Q["App asks: What GPU do I have?"]
    end

    subgraph "Windows API Layers"
        A["SetupDi* (SPDRP_HARDWAREID)"]
        B["WMI (Win32_VideoController)"]
        C["Registry (HKLM\\SYSTEM\\...)"]
        D["DXGI (IDXGIAdapter::GetDesc)"]
        E["Vulkan (vkGetPhysicalDeviceProperties)"]
        F["D3D12 (CheckFeatureSupport)"]
        G["OpenGL (glGetString)"]
        H["DeviceIoControl"]
    end

    subgraph "Ghost Sandbox"
        I["sandbox_shim.dll<br/>Reads profile.toml<br/>Returns spoofed values"]
    end

    Q --> A & B & C & D & E & F & G & H
    A & B & C & D & E & F & G & H --> I
    I -->|"RTX 4090, VEN_10DE, 24GB VRAM"| Q

    style I fill:#e94560,stroke:#1a1a2e,color:#fff
    style Q fill:#16213e,stroke:#0f3460,color:#fff
```

| Hardware | APIs Intercepted |
|----------|-----------------|
| **CPU** | `CPUID` instruction (via exception handler), `GetSystemInfo`, `GetNativeSystemInfo`, `IsProcessorFeaturePresent`, `GetLogicalProcessorInformation`, WMI `Win32_Processor`, Registry `HARDWARE\DESCRIPTION\System\CentralProcessor` |
| **GPU** | `SetupDiGetDeviceRegistryPropertyW`, `IDXGIFactory::EnumAdapters`, `IDXGIAdapter::GetDesc`, `vkGetPhysicalDeviceProperties`, `vkGetPhysicalDeviceProperties2`, `D3D12CreateDevice`, WMI `Win32_VideoController`, Registry GPU class keys |
| **Motherboard** | `GetSystemFirmwareTable` (SMBIOS Type 2), WMI `Win32_BaseBoard`, Registry `HARDWARE\DESCRIPTION\System\BIOS` |
| **BIOS** | `GetSystemFirmwareTable` (SMBIOS Type 0), WMI `Win32_BIOS`, Registry BIOS keys |
| **Storage** | `DeviceIoControl` (`IOCTL_STORAGE_QUERY_PROPERTY`, `SMART_RCV_DRIVE_DATA`), WMI `Win32_DiskDrive`, `Win32_LogicalDisk`, `Win32_PhysicalMedia` |
| **Network** | `GetAdaptersInfo`, `GetAdaptersAddresses`, `GetIfTable`, WMI `Win32_NetworkAdapter`, `Win32_NetworkAdapterConfiguration` |
| **Memory** | `GlobalMemoryStatusEx`, `GetPhysicallyInstalledSystemMemory`, WMI `Win32_PhysicalMemory` |
| **PCIe** | `SetupDiGetDeviceRegistryPropertyW` (PCI config), `DeviceIoControl` (PCI config space reads), WMI `Win32_PnPEntity` |
| **CPUID / Instruction Set** | Vectored exception handler trapping `#UD` for CPUID, `IsProcessorFeaturePresent`, `__cpuid` / `__cpuidex` results |
| **Monitor** | `EnumDisplayDevices`, `EnumDisplayMonitors`, `GetMonitorInfo`, EDID via `SetupDi*`, WMI `Win32_DesktopMonitor` |
| **TPM** | `Tbsi_GetDeviceInfo`, WMI `Win32_Tpm`, Registry `SYSTEM\CurrentControlSet\Services\TPM` |
| **System Identity** | `GetComputerNameW`, `GetUserNameW`, `GetVolumeInformationW`, Registry `MachineGuid`, `ProductId` |

### 2.3 CPUID Interception

CPUID is a ring-0 instruction that cannot be hooked via normal API interception. Ghost Sandbox handles this via a **Vectored Exception Handler (VEH)**:

```mermaid
sequenceDiagram
    participant App as Application
    participant VEH as Vectored Exception Handler
    participant Profile as Hardware Profile

    App->>App: Execute CPUID (EAX=leaf, ECX=subleaf)
    Note over App: CPUID executes normally<br/>(we can't prevent it)

    alt Post-CPUID Interception
        Note over VEH: We hook the wrapper functions<br/>(__cpuid, __cpuidex) AND<br/>single-step after CPUID<br/>via debug registers
        VEH->>Profile: Lookup leaf/subleaf
        Profile-->>VEH: Spoofed {EAX, EBX, ECX, EDX}
        VEH->>App: Overwrite registers in CONTEXT
    end
```

For applications that call `__cpuid` / `__cpuidex` compiler intrinsics, we hook those directly. For raw `CPUID` instructions, we use hardware breakpoints (DR0–DR3) at known call sites after identifying them via disassembly.

## 3. Core Architecture

```mermaid
graph TB
    subgraph "Controller Process"
        A["ghost_sandbox.exe<br/>(Rust + crossterm TUI)"]
        B["Profile Loader<br/>(TOML parser)"]
        C["Trace Viewer"]
        D["Memory Editor"]
        E["Rule Engine"]
        F["Struct Decoder"]
        G["Disassembler"]
    end

    subgraph "Target Process (any .exe)"
        H["sandbox_shim.dll"]
        I["Hook Engine<br/>(inline + IAT)"]
        J["Hardware Spoofer<br/>(profile-driven)"]
        K["Trace Ring Buffer"]
        L["Memory Patcher"]
        M["VTable Monitor"]
        N["CPUID Interceptor<br/>(VEH)"]
        O["WMI Interceptor<br/>(COM hooks)"]
    end

    A <-->|"Named Pipe<br/>\\\\.\pipe\GhostSandbox"| H
    B --> A
    A --> C & D & E
    E --> F & G
    H --> I & J & K & L & M & N & O

    style A fill:#0f3460,stroke:#1a1a2e,color:#fff
    style H fill:#e94560,stroke:#1a1a2e,color:#fff
    style J fill:#f39c12,stroke:#1a1a2e,color:#fff
    style N fill:#f39c12,stroke:#1a1a2e,color:#fff
    style O fill:#f39c12,stroke:#1a1a2e,color:#fff
```

### 3.1 `ghost_sandbox.exe` — Controller (Rust + egui)

The standalone orchestrator. Launches any target application in a suspended state, injects `sandbox_shim.dll`, loads the hardware profile, and provides a full desktop GUI.

**Responsibilities:**
- Process creation (`CREATE_SUSPENDED`) and DLL injection
- TOML profile parsing and serialization to shared memory
- Named pipe server for bidirectional communication
- **Desktop GUI** (egui/eframe) for trace viewing, hardware profile editing, memory editing, and rule management
- Trace log export (structured JSON / CSV)
- Profile presets (save/load named hardware configurations)

### 3.2 `sandbox_shim.dll` — Injected Engine (C++)

The instrumentation DLL injected into the target process. Entirely self-contained — no external dependencies beyond the Windows SDK.

**Hook Categories:**

| Category | DLLs | Method | Purpose |
|----------|------|--------|---------|
| **NT Layer** | `ntdll.dll` | Inline trampoline | `NtQuerySystemInformation`, `NtQueryVolumeInformationFile`, `LdrLoadDll`, `LdrGetProcedureAddress`, `NtDeviceIoControlFile` |
| **Kernel Base** | `kernelbase.dll` | Inline trampoline | `RegOpenKeyExW`, `RegQueryValueExW`, `CreateFileW`, `DeviceIoControl`, `VirtualProtect`, `GetSystemFirmwareTable` |
| **Kernel32** | `kernel32.dll` | IAT patch | `LoadLibraryA/W/ExA/ExW`, `GetProcAddress`, `GetModuleHandle`, `GetModuleFileName`, `GetSystemInfo`, `GetComputerNameW`, `GetVolumeInformationW`, `GlobalMemoryStatusEx`, `IsProcessorFeaturePresent` |
| **Security** | `wintrust.dll` | Inline trampoline | `WinVerifyTrust` |
| **Crypto** | `crypt32.dll` | Inline trampoline | `CertFindCertificateInStore`, `CertGetCertificateChain`, `CertVerifyCertificateChainPolicy` |
| **Device Enum** | `setupapi.dll` | IAT patch | `SetupDiGetDeviceRegistryPropertyW`, `SetupDiEnumDeviceInfo`, `SetupDiGetDevicePropertyW` |
| **Network** | `iphlpapi.dll` | IAT patch | `GetAdaptersInfo`, `GetAdaptersAddresses`, `GetIfTable` |
| **Display** | `user32.dll` | IAT patch | `EnumDisplayDevicesW`, `EnumDisplayMonitors`, `GetMonitorInfoW` |
| **Graphics** | `dxgi.dll` | COM vtable | `IDXGIFactory::EnumAdapters`, `IDXGIAdapter::GetDesc` |
| **WMI** | `ole32/oleaut32` | COM vtable | `IWbemServices::ExecQuery` result spoofing |

### 3.3 Data Captured Per Hook

```
┌─────────────────────────────────────────────────────────┐
│ Trace Event                                             │
├──────────────┬──────────────────────────────────────────┤
│ Timestamp    │ QueryPerformanceCounter (µs resolution)  │
│ Thread ID    │ Calling thread                           │
│ Hook Name    │ e.g. "RegQueryValueExW"                  │
│ Source Module│ Which DLL the caller belongs to          │
│ Return Addr  │ RIP of the call site                     │
│ Registers    │ RAX, RCX, RDX, R8, R9, RSP at entry     │
│ Parameters   │ Decoded (string, int, pointer, struct)   │
│ Return Value │ After real/spoofed call completes        │
│ Output Bufs  │ Decoded output structs / buffers         │
│ Spoofed?     │ Whether the profile overrode the result  │
│ Duration µs  │ Time spent in real function              │
│ Stack Trace  │ Configurable depth (default 8 frames)    │
└──────────────┴──────────────────────────────────────────┘
```

### 3.4 Control Channel — Named Pipe Protocol

`\\.\pipe\GhostSandbox` — bidirectional, message-mode.

**Commands (Controller → Shim):**

| Command | Description |
|---------|-------------|
| `PROFILE_LOAD <shared_mem_name>` | Load hardware profile from shared memory |
| `PROFILE_RELOAD` | Hot-reload profile from disk |
| `PATCH addr hex_bytes` | Write raw bytes at virtual address |
| `PATCH_JMP addr` | Replace conditional jump with unconditional `JMP` |
| `PATCH_NOP addr len` | NOP out `len` bytes at `addr` |
| `RULE_ADD hook_name action value` | Override return value / parameter |
| `RULE_DEL hook_name` | Remove a rule |
| `VTABLE_WATCH addr` | Monitor vtable for modifications |
| `TRACE_FILTER module` | Filter traces to specific module |
| `TRACE_PAUSE` / `TRACE_RESUME` | Pause/resume trace output |
| `DUMP addr len` | Hex dump memory region |
| `DISASM addr len` | Disassemble instructions at address |
| `REGS thread_id` | Snapshot registers for thread |
| `MODULES` | List all loaded modules with base addresses |

**Events (Shim → Controller):**

| Event | Description |
|-------|-------------|
| `TRACE` | Hooked function called (full event data) |
| `SPOOF` | Hardware query was answered from profile |
| `VTABLE_MOD` | Watched vtable was modified |
| `DLL_LOAD` | New DLL loaded (name, base, size) |
| `DLL_UNLOAD` | DLL unloaded |
| `EXCEPTION` | Exception in target process |
| `PATCH_ACK` | Memory patch applied |
| `CPUID_TRAP` | CPUID instruction intercepted |

### 3.5 Memory Editor

Live byte-level patching of any loaded module.

| Operation | Encoding Change | Use Case |
|-----------|----------------|----------|
| `JZ` → `JMP` (short) | `74 xx` → `EB xx` | Force "true" branch |
| `JZ` → `JMP` (near) | `0F 84 xx xx xx xx` → `E9 xx xx xx xx 90` | Force "true" branch (32-bit offset) |
| `JNZ` → `JMP` (short) | `75 xx` → `EB xx` | Force "false" branch |
| `JNZ` → `JMP` (near) | `0F 85 xx xx xx xx` → `E9 xx xx xx xx 90` | Force "false" branch (32-bit offset) |
| `NOP slide` | Any → `90 90 90 ...` | Remove instructions |
| `RET override` | Insert `mov eax, N; ret` | Force function return value |
| Arbitrary bytes | Any → user-specified | Full control |

### 3.6 Struct Decoder

Automatic pretty-printing of Windows structures encountered as parameters or outputs.

| Structure | Decoded Fields |
|-----------|---------------|
| `CERT_CONTEXT` | Subject, Issuer, Serial, NotBefore, NotAfter, PublicKey algorithm |
| `WINTRUST_DATA` | dwUIChoice, fdwRevocationChecks, pFile→pcwszFilePath |
| `UNICODE_STRING` | Length, Buffer contents |
| `SP_DEVINFO_DATA` | ClassGuid, DevInst |
| `SYSTEM_INFO` | ProcessorArchitecture, NumberOfProcessors, ProcessorType |
| `MEMORYSTATUSEX` | TotalPhys, AvailPhys, TotalVirtual |
| `STORAGE_DEVICE_DESCRIPTOR` | VendorId, ProductId, SerialNumber, BusType |
| `SMBIOS tables` | Type 0 (BIOS), Type 1 (System), Type 2 (Baseboard), Type 4 (Processor), Type 17 (Memory) |
| `DXGI_ADAPTER_DESC` | Description, VendorId, DeviceId, DedicatedVideoMemory |
| `VkPhysicalDeviceProperties` | deviceName, vendorID, deviceID, driverVersion |

## 4. Desktop GUI

The controller application uses **egui** (via eframe) — a pure-Rust immediate-mode GUI framework that renders via wgpu. Dark theme, no external runtime dependencies, ships as a single `.exe`.

### 4.1 View: Dashboard

The main landing view. Shows real-time aggregate statistics, a live API call rate graph, recent trace events, and the currently active spoofing summary.

*[Screenshot: Ghost Sandbox Dashboard — real-time stats, API call graph, recent trace events, and active spoofing summary - local file omitted in public docs]*

**Components:**
- **Status Bar** (top): Target process name, PID, connection status, Pause/Resume/Export buttons
- **Stat Cards** (row): API Calls total, Spoofed Queries total, Active Hooks count, Memory Patches count
- **Live Graph**: API calls/second over time (scrolling 60-second window)
- **Recent Trace Events** (table): Time, Thread, Function, Module, Result, Spoofed? — filterable and searchable
- **Active Spoofing** (sidebar): Summary of what the profile is currently reporting (CPU, GPU, RAM, etc.)

### 4.2 View: Hardware Profile Editor

A form-based editor for the hardware profile. Every value from `profile.toml` is editable live. Changes can be applied to the running target process via hot-reload.

*[Screenshot: Ghost Sandbox Hardware Profile Editor — collapsible sections for CPU, GPU, storage, network with editable fields and instruction set toggles - local file omitted in public docs]*

**Components:**
- **Profile Selector** (dropdown): Load/save/switch between preset profiles
- **Collapsible Sections**: CPU, GPU, Motherboard, Storage, Network, Memory, PCIe, Monitor, TPM, System Identity
- **CPU Section**: Text fields for manufacturer/brand/model, numeric inputs for cores/clocks/cache, toggle grid for instruction set features (SSE, AVX, AES-NI, etc.)
- **GPU Section**: Text fields for name/vendor, hex inputs for vendor/device IDs, numeric inputs for VRAM/driver version
- **Action Bar**: Save Profile, Load Profile, Apply Live (hot-reload to running target)

### 4.3 View: Memory Editor & Disassembler

Side-by-side hex editor and x86-64 disassembly view with one-click patching controls.

*[Screenshot: Ghost Sandbox Memory Editor — hex view with colored patches, disassembly with JZ-to-JMP buttons, and register display - local file omitted in public docs]*

**Components:**
- **Address Bar**: Navigate to any virtual address, with Go/Back/Forward buttons
- **Hex View** (left): Traditional hex editor with offset, hex bytes, ASCII columns. Modified bytes highlighted in red/orange, breakpoint addresses in green
- **Disassembly View** (right): Address, raw bytes, decoded instruction. Conditional jumps (`JZ`, `JNZ`, `JE`, `JNE`) have inline "→ JMP" buttons for one-click patching
- **Patch Toolbar**: NOP Selection, JZ→JMP, JNZ→JMP, Write Bytes..., Undo Last
- **Register Panel** (bottom): RAX through R15, RIP, RFLAGS — values update on each trace event, changed registers highlighted

### 4.4 View: Trace Viewer

Full-screen scrolling table of every intercepted API call with deep parameter inspection.

**Components:**
- **Filter Bar**: Filter by module, function name, thread ID, spoofed-only, errors-only
- **Trace Table**: Timestamp, Thread, Function, Source Module, Parameters (expandable), Return Value, Duration µs, Spoofed?
- **Detail Panel**: Click any row to expand full parameter decode, output buffer contents, decoded structs, and stack trace
- **Export**: Export filtered traces to JSON or CSV

### 4.5 View: Modules

List of every DLL loaded in the target process.

**Components:**
- **Module Table**: Name, Base Address, Size, Entry Point, # Exports, # Imports, Signed?
- **Search/Filter**: By name, address range, signature status
- **Context Menu**: Dump to disk, view exports, view imports, set hook on any export

### 4.6 View: Rules Manager

Manage active instrumentation rules — return value overrides, parameter modifications, and conditional patches.

**Components:**
- **Rules Table**: Hook Name, Action (override return / modify param / force path), Value, Status (active/paused)
- **Add Rule**: Select hook from dropdown, choose action type, specify value
- **Preset Loader**: Load rule presets (drm_debug.toml, hw_fingerprint.toml)
- **Hot-Reload**: Apply changes without restarting the target

### 4.7 UI Navigation

```mermaid
flowchart LR
    A["📊 Dashboard"] --> B["📜 Trace Viewer"]
    A --> C["🖥️ Hardware Profile"]
    A --> D["🔧 Memory Editor"]
    A --> E["📦 Modules"]
    A --> F["📋 Rules Manager"]

    B -->|"Click row"| B1["Detail Panel"]
    C -->|"Edit fields"| C1["Apply Live"]
    D -->|"Click JZ"| D1["Patch to JMP"]
    E -->|"Right-click"| E1["Hook Export"]
    F -->|"Add rule"| F1["Hot-Reload"]

    style A fill:#e94560,stroke:#1a1a2e,color:#fff
    style B fill:#0f3460,stroke:#1a1a2e,color:#fff
    style C fill:#0f3460,stroke:#1a1a2e,color:#fff
    style D fill:#0f3460,stroke:#1a1a2e,color:#fff
    style E fill:#0f3460,stroke:#1a1a2e,color:#fff
    style F fill:#0f3460,stroke:#1a1a2e,color:#fff
```

## 5. Folder Structure

```
<GHOST_ROOT>\ghost_sandbox\
├── Cargo.toml
├── build.rs                      # Compile sandbox_shim.dll via cl.exe
├── README.md
├── src\
│   ├── main.rs                   # Entry point, eframe app launcher
│   ├── app.rs                    # Main egui App struct + view routing
│   ├── injector.rs               # CREATE_SUSPENDED + remote thread injection
│   ├── pipe_server.rs            # Named pipe server (async)
│   ├── profile.rs                # TOML profile parser + shared memory writer
│   ├── views\
│   │   ├── dashboard.rs          # Dashboard view (stats, graph, recent events)
│   │   ├── trace_viewer.rs       # Full trace table with filtering
│   │   ├── hardware_profile.rs   # Hardware profile editor (forms + toggles)
│   │   ├── memory_editor.rs      # Hex editor + disassembly + patching
│   │   ├── modules.rs            # Loaded module list
│   │   └── rules.rs              # Rules manager
│   ├── widgets\
│   │   ├── hex_view.rs           # Hex editor widget
│   │   ├── disasm_view.rs        # Disassembly widget
│   │   ├── register_panel.rs     # Register display widget
│   │   ├── stat_card.rs          # Stat card widget
│   │   └── live_graph.rs         # Real-time line graph widget
│   ├── rule_engine.rs            # Instrumentation rules (load/save/hot-reload)
│   ├── struct_decoder.rs         # Windows struct pretty-printer
│   ├── disasm.rs                 # x86-64 instruction decoder
│   └── module_list.rs            # Track loaded modules + base addresses
├── shim\
│   ├── sandbox_shim.cpp          # Main injected DLL
│   ├── hook_engine.h             # Inline trampoline + IAT hook primitives
│   ├── pipe_client.h             # Named pipe client (async ring buffer)
│   ├── hw_spoofer.h              # Hardware identity spoofer (reads profile)
│   ├── cpuid_trap.h              # CPUID VEH interceptor
│   ├── wmi_spoofer.h             # WMI/COM query interceptor
│   ├── dxgi_spoofer.h            # DXGI COM vtable hooks
│   ├── struct_serializer.h       # Serialize structs to wire format
│   └── trace_format.h            # Trace event binary format
├── profiles\
│   ├── default.toml              # Bare-minimum profile
│   ├── rtx4090_i9.toml           # High-end NVIDIA + Intel preset
│   ├── rtx2080ti_ryzen.toml      # Mid-range NVIDIA + AMD preset
│   ├── rx7900xtx_ryzen.toml      # AMD GPU + AMD CPU preset
│   └── custom.toml               # User's custom profile
├── rules\
│   ├── default.toml              # Default instrumentation rules
│   ├── drm_debug.toml            # Preset for debugging DRM/signature checks
│   └── hw_fingerprint.toml       # Preset for tracing all hardware queries
├── assets\
│   ├── icon.ico                  # Application icon
│   └── fonts\
│       ├── JetBrainsMono.ttf     # Monospace font for hex/disasm views
│       └── Inter.ttf             # UI font
└── docs\
    └── README.md                 # Usage documentation
```

## 5. Injection & Startup Flow

```mermaid
sequenceDiagram
    participant User as Operator
    participant GS as ghost_sandbox.exe
    participant OS as Windows
    participant Target as target.exe
    participant Shim as sandbox_shim.dll

    User->>GS: ghost_sandbox.exe --profile rtx4090_i9.toml -- app.exe args
    GS->>GS: Parse profile.toml into memory
    GS->>OS: CreateFileMapping (shared memory for profile)
    GS->>OS: CreateNamedPipe("\\.\pipe\GhostSandbox")
    GS->>OS: CreateProcess("app.exe", CREATE_SUSPENDED)
    OS-->>GS: hProcess, hThread

    GS->>Target: VirtualAllocEx (shim DLL path)
    GS->>Target: WriteProcessMemory (shim DLL path)
    GS->>Target: CreateRemoteThread → LoadLibraryA

    Note over Target,Shim: sandbox_shim.dll DllMain

    Shim->>Shim: OpenFileMapping (read profile from shared memory)
    Shim->>Shim: Install all inline + IAT hooks
    Shim->>Shim: Install CPUID VEH trap
    Shim->>Shim: Install WMI/DXGI COM hooks
    Shim->>GS: Connect to named pipe

    GS->>Target: ResumeThread
    Note over Target: Application runs<br/>All queries spoofed<br/>All calls traced

    loop Runtime
        Target->>Shim: API call / hardware query
        Shim->>Shim: Log params + spoof result from profile
        Shim->>GS: TRACE / SPOOF event
        GS->>User: Display in GUI
        User->>GS: PATCH / RULE command
        GS->>Shim: Forward command
        Shim->>Target: Apply live patch
    end
```

## 7. Phased Delivery

```mermaid
gantt
    title Ghost Sandbox Development Phases
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Phase 1 - Skeleton
    Project structure + Cargo.toml           :p1a, 2026-07-26, 1d
    Injector (CREATE_SUSPENDED)              :p1b, after p1a, 2d
    Named pipe server + client               :p1c, after p1a, 2d
    Minimal sandbox_shim.dll                 :p1d, after p1b, 2d
    Profile TOML parser                      :p1e, after p1a, 2d

    section Phase 2 - API Hooks
    kernel32 IAT hooks                       :p2a, after p1d, 2d
    ntdll inline hooks                       :p2b, after p2a, 3d
    kernelbase inline hooks                  :p2c, after p2a, 3d
    wintrust + crypt32 hooks                 :p2d, after p2b, 2d
    setupapi + iphlpapi hooks                :p2e, after p2c, 2d

    section Phase 3 - Hardware Spoofing
    CPU spoofer (CPUID + GetSystemInfo)      :p3a, after p2d, 3d
    GPU spoofer (SetupDi + DXGI + Vulkan)    :p3b, after p2e, 3d
    Storage spoofer (DeviceIoControl)        :p3c, after p3a, 2d
    Network spoofer (GetAdaptersAddresses)   :p3d, after p3a, 2d
    SMBIOS spoofer (motherboard + BIOS)      :p3e, after p3b, 2d
    WMI COM interceptor                      :p3f, after p3b, 3d
    System identity (name, GUID, serial)     :p3g, after p3c, 1d

    section Phase 4 - Desktop GUI
    eframe app shell + view routing          :p4a, after p3f, 2d
    Dashboard view (stat cards + live graph) :p4b, after p4a, 3d
    Trace viewer (table + filters + detail)  :p4c, after p4b, 3d
    Hardware profile editor (forms + toggles):p4d, after p4b, 3d
    Memory editor (hex + disasm + patching)  :p4e, after p4c, 4d
    Modules view                             :p4f, after p4c, 2d
    Rules manager                            :p4g, after p4d, 2d
    Register panel widget                    :p4h, after p4e, 2d

    section Phase 5 - Polish
    Struct decoder                           :p5a, after p4g, 2d
    VTable watcher                           :p5b, after p4h, 2d
    Rule engine hot-reload                   :p5c, after p5a, 2d
    Profile presets + export                 :p5d, after p5c, 1d
    Icon + fonts + theme polish              :p5e, after p5d, 1d
```

### Phase 1: Skeleton
Standalone Rust project. Process injector. Named pipe IPC. Minimal shim DLL that connects to the pipe and logs `DLL_PROCESS_ATTACH`. TOML profile parser.

### Phase 2: API Hooks
Expand `sandbox_shim.dll` to hook all critical Windows DLLs. IAT patching for kernel32/setupapi/iphlpapi. Inline trampoline hooks for ntdll/kernelbase/wintrust/crypt32. Full parameter capture and return value logging.

### Phase 3: Hardware Spoofing
Implement profile-driven response spoofing for every hardware query vector. CPUID interception via VEH. DXGI/Vulkan COM vtable hooks. WMI query result spoofing. SMBIOS table spoofing via `GetSystemFirmwareTable`. Storage and network identity spoofing.

### Phase 4: Desktop GUI
Build the full egui desktop application. Dashboard with real-time stat cards and live API call rate graph. Trace viewer with filtering, searching, and expandable detail panels. Hardware profile editor with collapsible sections, form fields, and instruction set toggle grids. Memory editor with side-by-side hex view and x86-64 disassembly, one-click JZ→JMP patching, NOP tools, and a live register panel. Module list and rules manager views.

### Phase 5: Polish
Windows struct decoder for automatic parameter pretty-printing. VTable modification watcher. Hot-reloadable rule engine with preset files. Profile presets and JSON/CSV export. Application icon, custom fonts (JetBrains Mono for code, Inter for UI), and final theme tuning.

## 8. Verification Plan

### Build
```
cd <GHOST_ROOT>\ghost_sandbox
cargo build --release
```
Confirm `ghost_sandbox.exe` compiles. Confirm `sandbox_shim.dll` compiles via MSVC (cl.exe) invoked from build.rs.

### Smoke Test
```
ghost_sandbox.exe --profile profiles\default.toml -- notepad.exe
```
- Verify shim injection and pipe connection
- Verify `LoadLibrary` traces appear in TUI
- Issue `PATCH_NOP` and verify bytes written
- Query `MODULES` and verify module list

### Hardware Spoof Test
```
ghost_sandbox.exe --profile profiles\rtx4090_i9.toml -- systeminfo_app.exe
```
- Verify CPU name shows "Intel Core i9-14900K" 
- Verify GPU shows "RTX 4090"
- Verify RAM shows 64 GB DDR5
- Verify all values match profile.toml exactly

### Integration Test
Run against a real application and verify that:
1. Hardware queries return spoofed values
2. Trace log captures every API call in the DRM path
3. Conditional branch at a DRM check can be patched `JZ` → `JMP`
4. Application proceeds past the check after patching
