# Arquitetura Unificada — CraudeLarper

**Versão:** 1.0 (rascunho inicial)  
**Data:** 2026-12-06  
**Base:** Darner (motor técnico) + LARP (UX/compatibilidade)

---

## 1. Princípios de Design

1. **Motor único, camadas claras:** Core emulation (CPU, GPU, HLE, Memory) isolado de UX/Launcher.
2. **Compatibilidade por adição:** Shaders replacement, AMD fixes, Raw Input como features opt-in, não hacks.
3. **Configuração declarativa:** INI para usuário, TOML para avançado, env vars para override — prioridade clara.
4. **Observabilidade nativa:** Tracy, logs estruturados, painel HUD, zip-logs — sem dependências externas pesadas.
5. **Distribuição amigável:** Releases FULL/UPDATE por GPU vendor (NVIDIA/AMD), Linux/Proton.

---

## 2. Estrutura de Diretórios (Repositório)

```
CraudeLarper/
├── .github/
│   └── workflows/           # CI/CD (build, test, release packaging)
├── apps/
│   └── craudelarper/        # Binário principal (entry point unificado)
├── crates/
│   ├── craudelarper-core/       # Core emulator: CPU exec, memory, scheduling
│   ├── craudelarper-formats/    # Formatos de arquivo: XVC, ERASE, containers Xbox
│   ├── craudelarper-game/       # Game-specific logic, title ID handling, saves
│   ├── craudelarper-gpu/        # GPU translation, pipeline, resource management (MAIOR crate)
│   ├── craudelarper-hle/        # High-Level Emulation: OS services, audio, input, storage
│   ├── craudelarper-loader/     # PE/EXE loading, imports, TLS, DirectStorage
│   ├── craudelarper-pe/         # PE/COFF parser, relocations, imports
│   ├── craudelarper-pipeline/   # Render pipeline orchestration, draw call translation
│   ├── craudelarper-shader/     # DXIL compiler/translator + shader replacement system
│   ├── craudelarper-simd/       # SIMD helpers, math, vectorized ops
│   └── craudelarper-tracy/      # Tracy profiling integration (opt-in feature)
├── docs/
│   ├── architecture/          # Este arquivo + diagramas
│   ├── reports/               # Relatórios técnicos
│   ├── releases.md            # Guia de releases
│   ├── setup-and-quickstart.md
│   ├── troubleshooting.md
│   ├── controls.md
│   ├── faq.md
│   └── asset-policy.md
├── locales/                   # i18n (pt-BR, en-US, etc.)
├── scripts/
│   ├── configure.cmd          # Setup assistido (do LARP)
│   ├── series-s.cmd           # Launch Series S profile
│   ├── series-x.cmd           # Launch Series X profile
│   ├── nv-profile.cmd         # NVIDIA profile inspector automation
│   └── zip-logs.cmd           # Coleta de logs para bug reports
├── shaders/
│   ├── replace/               # Shaders de substituição (decompilados) — do LARP
│   └── compiler/              # Artifacts do compiler DXIL (cache)
├── tools/
│   └── bench-kit/             # Benchmarking automatizado (do Darner)
├── xtask/                     # Build tasks customizados (cargo xtask)
├── Cargo.toml                 # Workspace root
├── Cargo.lock
├── rust-toolchain.toml        # rustc 1.89+
├── rustfmt.toml
├── LICENSE                    # GPL-3.0-or-later
├── README.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── AGENTS.md
└── CREDITS.md
```

---

## 3. Responsabilidade de Cada Crate

| Crate | Responsabilidade Principal | Origem Base | Integrações LARP |
|---|---|---|---|
| `craudelarper-core` | CPU execution loop, memory map, syscall dispatch, scheduling | `darner-core` | — |
| `craudelarper-formats` | XVC decompression, ERASE, game containers, save formats | `darner-formats` | Save migration helpers |
| `craudelarper-game` | Title ID database, game-specific quirks, save/storage paths | `darner-game` | VRAM presets (Series S/X), game-specific key maps |
| `craudelarper-gpu` | **Coração gráfico**: command translation, resource heaps, descriptors, synchronization, VRAM management | `darner-gpu` | Shadow pool cap (64MiB), texture_at cache opt-in, copy span writer tracking, TRIANGLES loop hoist, AMD fixes |
| `craudelarper-hle` | HLE services: file I/O, audio, input, networking, time, crypto, XMA decode | `darner-hle` + `larp-hle` | Raw Input mouse/keyboard, DualSense adaptive triggers + haptics + light bar, DirectStorage, preload tuning, GTA VI keys |
| `craudelarper-loader` | PE loading, import resolution, TLS, exception handling, DirectStorage prep | `darner-loader` | Preload residency (CRAUDELARPER_PRELOAD), DirectStorage integration |
| `craudelarper-pe` | PE/COFF parsing, relocations, imports, exports, debug info | `darner-pe` | — |
| `craudelarper-pipeline` | Draw call batching, pipeline state objects, render pass management | `darner-pipeline` | LARP replacement shader integration, preload residency reads |
| `craudelarper-shader` | DXIL → SPIR-V/DXBC translation, shader cache, **shader replacement system** | `darner-shader` | Replacement shaders (decompiled), cache persistente, preload |
| `craudelarper-simd` | SIMD intrinsics wrappers, math utils | `darner-simd` | — |
| `craudelarper-tracy` | Tracy client integration, zones, plots (feature-gated) | `larp-tracy` | — |

---

## 4. Comunicação Entre Componentes

```
┌─────────────────────────────────────────────────────────────────┐
│                      craudelarper (app)                         │
│  ├── Config loader (INI → TOML → Env)                          │
│  ├── Launcher / CLI commands (configure, series-s, series-x)   │
│  ├── Tracy init (if feature)                                   │
│  └── Logger init (structured, zip-logs ready)                  │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   craudelarper- │ │   craudelarper- │ │   craudelarper- │
│      core       │ │      gpu        │ │      hle        │
│  (CPU + Mem)    │ │  (GFX Pipeline) │ │  (OS Services)  │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         │    ┌──────────────┴──────────────┐   │
         │    │     craudelarper-pipeline   │   │
         │    │   (Draw translation)        │   │
         │    └──────────────┬──────────────┘   │
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ craudelarper-   │ │ craudelarper-   │ │ craudelarper-   │
│ loader + pe     │ │ shader          │ │ formats + game  │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

- **Core ↔ GPU**: Command buffers submetidos via trait `GpuBackend` (async, ring buffer).
- **Core ↔ HLE**: Syscall interface `HleService` (sync/async), shared memory handles.
- **GPU ↔ Pipeline**: Pipeline encodes draws → GPU executes via command buffer.
- **Shader ↔ Pipeline**: Pipeline requests shader variants; Shader crate compiles/caches/replaces.
- **Loader ↔ Core**: Loaded modules registered in Core's module table; entry point invoked.
- **Tracy**: Instrumentação via macros `tracy_client::span!` em crates críticos (feature `tracy`).

---

## 5. Gerenciamento de Memória

### 5.1 Memory Map (Core)
- **Title memory:** 1:1 mapping where possible (UMA on PC), guard pages for invalid access.
- **System reserved:** Heap twin (Darner) — dual heap for GPU-visible + CPU staging.
- **Constant buffers:** 256-byte aligned pools (Darner optimization).
- **Shader resources:** Descriptor heaps (CBV/SRV/UAV) managed by GPU crate.

### 5.2 VRAM Management (GPU crate)
- **Budget tracking:** Per-heap (default, upload, readback, shader) + global cap.
- **Shadow snapshot pool:** Capped at 64 MiB (LARP) — evicts LRU outside lock.
- **Texture_at cache:** Opt-in per-thread cache (LARP `CRAUDELARPER_TEXTURE_AT_CACHE=1`).
- **Copy span writer tracking:** Keep last writer for repeated identical copies (LARP).
- **Buffer views:** `CRAUDELARPER_KEEP_BUFFERS=1` retains old view until new ready (Darner).

### 5.3 Allocation Strategy
- **Bump allocator** for frame-transient (command buffers, descriptors).
- **Slab allocator** for persistent objects (pipelines, shaders, buffers).
- **Virtual memory** for large sparse mappings (texture arrays, sparse buffers).

---

## 6. Pipeline Gráfico

```
Game Draw Call (Xbox API)
         │
         ▼
┌────────────────────────────────────────────┐
│ craudelarper-hle: Graphics syscall intercept│
│ (Present, DrawIndexed, Dispatch, etc.)     │
└────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────┐
│ craudelarper-pipeline: Translate & Batch   │
│ - Pipeline state hash → PSO                │
│ - Resource binding → Descriptor tables     │
│ - Draw args → Command buffer               │
│ - Replacement shader check (Shader crate)  │
└────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────┐
│ craudelarper-gpu: Execute                  │
│ - Command buffer submission (queue)        │
│ - Synchronization (fences, semaphores)     │
│ - VRAM management (heaps, eviction)        │
│ - Present / swap chain                     │
└────────────────────────────────────────────┘
         │
         ▼
   Windows / DX12 / Vulkan (wgpu/hal)
```

### 6.1 Shader Replacement System (Híbrido)
1. **Compiler path (Darner):** DXIL → SPIR-V/DXBC via `craudelarper-shader` compiler.
2. **Replacement path (LARP):** Hash de shader original → lookup em `shaders/replace/` → shader pré-compilado.
3. **Prioridade:** Replacement > Compiler > Fallback.
4. **Cache:** Persistente em disco (GPU vendor + driver version no key).

---

## 7. Sistema de Áudio

- **HLE Audio:** XMA decode → PCM → WASAPI output (Darner).
- **DualSense Haptics:** `PadHaptics` submix → USB audio endpoints ch 3/4 (WASAPI, wired only) — Darner.
- **Adaptive Triggers:** PS5 effect profiles → DualSense USB HID — LARP/Darner.
- **Config:** `CRAUDELARPER_DS_TRIGGERS`, `CRAUDELARPER_DS_HAPTICS`, `CRAUDELARPER_DS_LIGHTBAR`.

---

## 8. Sistema de Entrada (Input)

| Dispositivo | Implementação | Origem |
|---|---|---|
| **Xbox Controller (XInput)** | Native XInput + GI (GameInput) fallback | Darner |
| **DualSense / DS4 (USB/BT)** | HID raw + adaptive triggers + haptics + light bar | Darner + LARP |
| **Mouse (Raw Input)** | `WM_INPUT` + high-DPI, relative mode, capture toggle | **LARP** (novo) |
| **Keyboard (Raw Input)** | `WM_INPUT` + scancode mapping, puzzle stick-drag keys | **LARP** (novo) |
| **Custom Mapping** | `controls.ini` (INI) + menu persistente + inline comments | **LARP** |

**Arquitetura:** `InputManager` trait → backends plugáveis → `InputEvent` unificado → HLE input service.

---

## 9. Inicialização e Configuração

### 9.1 Ordem de Inicialização
```
1. craudelarper.exe (app)
   ├── Parse CLI args / subcommands (configure, series-s, series-x, zip-logs, bench)
   ├── Load config: controls.ini → env vars (CRAUDELARPER_*) → defaults
   ├── Initialize logger (file + console, structured)
   ├── Initialize Tracy (if feature enabled)
   ├── Initialize InputManager (backend selection)
   ├── Initialize Core (memory map, CPU)
   ├── Initialize Loader (PE, imports)
   ├── Initialize HLE (services registry)
   ├── Initialize GPU (device, swap chain, heaps)
   ├── Initialize Pipeline + Shader (cache warmup)
   ├── Load game (title ID, paths, saves)
   └── Run main loop
```

### 9.2 Configuração (Prioridade: alta → baixa)
1. **CLI args** (ex: `--vram-preset=series-x`)
2. **Environment variables** (`CRAUDELARPER_*`)
3. **`controls.ini`** (user-editable, persists menu changes with inline comments)
4. **Hardcoded defaults** (Series S/X presets, VRAM budgets)

### 9.3 Launcher Scripts (Windows)
- `configure.cmd` — Assistente: detecta GPU, jogo, cria `controls.ini`, baixa DLSS/FSR/D3D12.
- `series-s.cmd` / `series-x.cmd` — Launch com preset VRAM + perfil NVIDIA/AMD.
- `nv-profile.cmd` — NVIDIA Profile Inspector automation (LARP).
- `zip-logs.cmd` — Coleta logs + crash dumps + config para bug report.

---

## 10. Sistema de Logs e Diagnóstico

- **Structured logging:** `tracing` crate, JSON + human format.
- **Levels:** ERROR, WARN, INFO, DEBUG, TRACE (Tracy zones).
- **Crash handler:** `minidump` + custom context (title ID, offset, GPU, driver).
- **Zip-logs:** F1 → zip play log + crash log + config + system info.
- **HUD Virtual (opt-in):** `CRAUDELARPER_EXPERIMENTAL_VIRTUAL_HUD=1` — overlay FPS, frametime, VRAM, CPU/GPU %.

---

## 11. Cache e Persistência

| Cache | Localização | Invalidação |
|---|---|---|
| **Shader compiler** | `%LOCALAPPDATA%\CraudeLarper\shader-cache\` | Driver version, GPU vendor, shader hash |
| **Shader replacement** | `shaders/replace/` (repo) + user override | File mtime, game update |
| **Pipeline PSO** | In-memory + disk (per game) | PSO hash change |
| **Game saves** | `%LOCALAPPDATA%\CraudeLarper\saves\<title_id>\` | User action |
| **Preload residency** | Memory + optional disk | Game launch |

---

## 12. Tratamento de Erros

- **Result types:** `craudelarper-core::Error` (enum) + `anyhow` para app.
- **Exit codes:** Documentados (compatíveis com LARP troubleshooting).
- **Recovery:** GPU device lost → recreate swap chain + pipeline (LARP fix).
- **Fallback paths:** DLSS → FSR → Native; Raw Input → Win32; XInput → GI.

---

## 13. Compatibilidade de Hardware (Windows)

| GPU Vendor | Recursos Suportados | Notas |
|---|---|---|
| **NVIDIA RTX 40/50** | DLSS FG nativo (2x–6x), DLSS upscaling, Reflex, DLAA | Melhor caminho |
| **NVIDIA RTX 20/30** | FSR 3 FG (2x max), MFG Unlocker (3rd party), DLSS upscaling | MFG Unlocker opcional |
| **AMD RDNA 2/3/4** | FSR 3 FG, FSR upscaling, HYPR-RX | Releases `-amd` dedicados |
| **Intel Arc** | XeSS, FSR 3 FG | Experimental |
| **iGPU / Laptop** | FSR upscaling, VRAM preset Series S (low) | `laptop-igpu-fix` (LARP) |

---

## 14. CI/CD e Releases

### 14.1 GitHub Actions (`.github/workflows/`)
- **ci.yml:** `cargo check`, `cargo test`, `cargo fmt --check`, `cargo clippy` (Linux + Windows).
- **build.yml:** Cross-compile Windows (MSVC + GNU), Linux (musl + glibc), package artifacts.
- **release.yml:** Trigger on tag `v*` → build FULL/UPDATE packages per vendor.

### 14.2 Release Packaging (Modelo LARP)
```
craudelarper-v{version}-windows-nvidia-FULL.zip     # Complete: exe + dlss + fsr + d3d12 + shaders + scripts
craudelarper-v{version}-windows-nvidia-UPDATE.zip   # Only exe + changed shaders
craudelarper-v{version}-windows-amd-FULL.zip        # AMD optimized (FSR, no DLSS)
craudelarper-v{version}-linux-proton-FULL.tar.zst   # Proton/Steam Deck ready
```
- SHA-256 publicado no release notes.
- `configure.cmd` incluído em FULL.

---

## 15. Riscos Técnicos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Conflito `darner-gpu` + otimizações LARP (unsafe) | Alta | Alto | Integração incremental + fuzzing + Miri |
| Shader replacement quebrando compiler cache | Média | Médio | Namespace separado, versionamento de cache |
| Raw Input + XInput concorrência | Baixa | Médio | InputManager single-owner, backend mutex |
| DLSS/FSR DLL version hell | Média | Alto | Vendoring DLLs no release FULL, version pin |
| GPL-3.0 compliance (estático vs dinâmico) | Baixa | Crítico | Link dinâmico wgpu/hal, license check CI |
| Rust version drift (1.89 vs 1.88) | Baixa | Baixo | Fixar `rust-toolchain.toml` = 1.89+ |

---

## 16. Métricas de Sucesso (Baseline)

| Métrica | Target Pós-Fusão |
|---|---|
| **Compilação** | `cargo build --release --workspace` ✅ sem warnings |
| **Testes** | `cargo test --workspace` ≥ 90% pass (unit + integration) |
| **Tamanho binário** | ≤ 50 MB (release, stripped) |
| **Tempo cold start** | ≤ 3s (até primeira frame) |
| **Shader compile (primeira vez)** | ≤ 30s (título típico) |
| **VRAM Series X preset** | ≤ 10 GB (8 GB + 2 GB system) |
| **FPS baseline (título referência)** | ≥ 30 FPS @ 1440p / RTX 3070 |
| **Input latency (Raw Input)** | ≤ 1 frame vs native |

---

## 17. Roadmap de Integração (Fase 3)

| Etapa | Entregável | Critério de Aceite |
|---|---|---|
| 3.1 | Workspace CraudeLarper inicializado com crates `craudelarper-*` | `cargo check --workspace` passa |
| 3.2 | Core + PE + Loader + Formats migrados (Darner) | Binário carrega PE, mapa memória |
| 3.3 | GPU + Pipeline + Shader migrados (Darner base) | Triangle render no swap chain |
| 3.4 | HLE merge (Darner + LARP) | Serviços de arquivo/áudio/input funcionam |
| 3.5 | Shader replacement system + shaders LARP | Título com shaders replace roda |
| 3.6 | Raw Input + DualSense + Adaptive Triggers | Mouse/teclado/DualSense funcionam |
| 3.7 | Launcher scripts + configure + INI config | `configure.cmd` cria setup jogável |
| 3.8 | Tracy + Performance Panels + HUD | Profiling visual ativo |
| 3.9 | Release packaging (FULL/UPDATE NVIDIA/AMD) | Artefatos gerados e testados |
| 3.10 | CI/CD + documentação final | `docs/` completo, release publicada |

---

## 18. Decisões de Nomenclatura

- **Prefixo crates:** `craudelarper-` (único, brandável, sem colisão).
- **Binary:** `craudelarper.exe` / `craudelarper`.
- **Env vars:** `CRAUDELARPER_*` (ex: `CRAUDELARPER_VRAM_PRESET=series-x`).
- **Config file:** `controls.ini` (user) + `craudelarper.toml` (advanced, opcional).
- **Data dir:** `%LOCALAPPDATA%\CraudeLarper\` (logs, cache, saves, shader-cache).
- **Log prefix:** `[CRAUDELARPER]`.