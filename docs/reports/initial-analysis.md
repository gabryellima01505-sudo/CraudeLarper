# Relatório de Análise Inicial — Fusão Darner + LARP → CraudeLarper

**Data:** 2026-12-06  
**Projetos analisados:** Darner (git.gtahub.st/TrustNo1/Darner) + LARP (github.com/gamingwithhomie/larp)  
**Destino:** github.com/gabryellima01505-sudo/CraudeLarper

---

## 1. Visão Geral dos Projetos

### 1.1 Darner
- **Descrição:** Emulador/camada de compatibilidade para jogos Xbox Series X|S no Windows. Iniciado como fork do VIctory (2026-12-01).
- **Linguagem:** Rust 2024 (rustc 1.89+), workspace Cargo com resolver v3.
- **Crates:** 10 crates internas + 1 app (`darner`) + `xtask` (ferramentas de build).
- **Linhas de código (src/):** ~474k linhas totais.
- **Licença:** GPL-3.0-or-later.
- **Foco técnico:** GPU pipeline avançado, DLSS/FSR frame generation, HLE profundo, otimizações de memória/VRAM.
- **Hardware alvo:** NVIDIA RTX 40/50 (DLSS FG nativo), RTX 20/30 (FSR 3 / MFG Unlocker), AMD (caminho FSR).
- **Commits:** 999 no branch main, 1154 total no histórico.
- **Branches ativas:** main, Test, bench-kit, no-title-tests, one-click-tester, post-merge, task-c1 + PRs.

### 1.2 LARP (Community Enhanced Fork)
- **Descrição:** Fork comunitário do VIctory (inicial: commit 1c2a608), com foco em usabilidade, compatibilidade AMD e qualidade de vida.
- **Linguagem:** Rust 2024 (rustc 1.88+), workspace Cargo similar.
- **Crates:** 10 crates internas + 1 app (`larp`) + `larp-tracy` (profiling).
- **Linhas de código (src/):** ~210k linhas totais.
- **Licença:** GPL-3.0-or-later.
- **Foco técnico:** UX (launcher scripts, setup assistido), input (Raw Input mouse, DualSense), correções AMD, painel de performance, shader cache, preload tuning.
- **Hardware alvo:** NVIDIA + AMD (releases `-amd` dedicados), laptops iGPU.
- **Commits:** 363 no main, 599 total.
- **Branches ativas:** Muitas branches `agent/*` com data de hoje (2026-12-06) — desenvolvimento muito ativo (dlss-jitter, amd-rdna2, right-stick, etc.).

### 1.3 Relação Histórica
- **Ancestral comum:** VIctory (github.com/Marvisak/VIctory).
- **Darner** afirma ser o projeto do qual o LARP fez fork (README: "A modified version of VIctory... fork of Darner").
- O Darner importou o `larp v1.1.0` como `reference/larp/` (read-only) em 2026-12-05 — 1 dia atrás.
- Ambos compartilham a mesma estrutura de crates (nomes paralelos: `*-core`, `*-gpu`, `*-hle`, `*-loader`, `*-pe`, `*-pipeline`, `*-shader`, `*-formats`, `*-game`).

---

## 2. Matriz Comparativa de Funcionalidades

| Recurso | Darner | LARP | Melhor Implementação | Ação |
|---|---|---|---|---|
| **Inicialização / Launcher** | Scripts `.cmd` básicos (`Play-Darner.cmd`, `PLAY_FRAMEGEN.cmd`) | Sistema completo: `configure.cmd`, `series-s.cmd`, `series-x.cmd`, `nv-profile`, VRAM presets, save migration | **LARP** — UX muito superior, onboarding assistido | Integrar sistema de launcher/config do LARP |
| **Emulação CPU / Execução** | `darner-core` (2.3k linhas) + `darner-hle` (63k) | `larp-core` (931 linhas) + `larp-hle` (35k) | **Darner** — HLE mais completo, mais código | Usar base Darner; portar fixes específicos do LARP |
| **Gerenciamento Memória** | Integrado no core/HLE; buffers 256B, graphics-heap twin | Similar, menos detalhado | **Darner** | Preservar Darner |
| **Gerenciamento Processos** | `darner-loader` (14.6k), `darner-pe` (1.7k) | `larp-loader` (5.5k), `larp-pe` (601) | **Darner** — PE loader mais robusto | Preservar Darner |
| **Comunicação Componentes** | Traits internos, canais async | Similar | Empate | Unificar traits comuns |
| **GPU / Tradução Gráfica** | `darner-gpu` **283k linhas** — massivo | `larp-gpu` **122k linhas** | **Darner** — profundidade técnica muito maior | Base = Darner; integrar otimizações LARP (shadow pool cap, texture_at_cache) |
| **Renderização / Pipeline** | `darner-pipeline` (738) + shaders | `larp-pipeline` (109) + shaders replace | **Darner** (pipeline) + **LARP** (shaders de substituição) | Darner pipeline + LARP replacement shaders |
| **Compilação Shaders** | `darner-shader` (100k) — compiler/translator DXIL | `larp-shader` (45k) — mais focado em replace | **Darner** — compilador completo | Preservar Darner; usar shaders `.replace` do LARP |
| **Gerenciamento GPU/Recursos** | Heap twin, constant buffers, conditional flags | Shadow snapshot pool (cap 64MiB), texture_at cache opt-in | Complementares | Mesclar: heap twin Darner + caps LARP |
| **Áudio** | `darner-hle` inclui áudio (DualSense haptics via WASAPI) | Input DualSense + adaptive triggers | **Darner** — áudio/haptics mais completo | Preservar Darner; portar triggers LARP se faltarem |
| **Entrada / Controles** | DualSense USB/BT, adaptive triggers, light bar, haptics | Raw Input mouse/keyboard, puzzle stick-drag, GTA VI flight keys, DualSense | **LARP** — Raw Input mouse/teclado nativo + keys específicas | Integrar Raw Input do LARP no Darner |
| **Interface / Config** | `darner.example.toml`, variáveis `DARNER_*` | `controls.example.ini`, `LARP_*` env vars, menu settings persistence | **LARP** — config file + menu persistente + inline comments | Adotar sistema INI + menu do LARP |
| **Sistema de Logs** | `zip-logs` (F1), crash logs estruturados | Similar + `LARP_EXPERIMENTAL_VIRTUAL_HUD` | **Darner** — mais maduro | Preservar Darner |
| **Tratamento Erros** | Exit codes documentados, troubleshooting | Troubleshooting detalhado (códigos AMD, WaterTarget, etc.) | **LARP** — docs de troubleshooting mais práticas | Mesclar documentação |
| **Carregamento Jogos** | `darner-loader` + PE parser | `larp-loader` + DirectStorage/preload tuning | **Darner** (loader) + **LARP** (preload tuning) | Combinar |
| **Cache / Shader Cache** | Básico | Shader cache persistente, preload residency | **LARP** | Integrar cache LARP |
| **Otimizações** | Bench kit, graphics-heap twin, 256B buffers | Shadow pool cap, texture_at cache, TRIANGLES loop hoist, copy span writer tracking | Complementares | Mesclar todas |
| **Compatibilidade Windows** | Scripts NVIDIA/AMD/FSR/DLSS separados | Releases `-nvidia-FULL`, `-amd-FULL`, `-linux-proton` | **LARP** — packaging superior | Adotar modelo de releases do LARP |
| **Diagnóstico / Profiling** | Bench kit (tools/bench-kit) | `larp-tracy` (516 linhas), performance panels | **LARP** — Tracy + painéis visuais | Integrar Tracy + painéis |
| **Ferramentas Build** | `xtask` (cargo xtask) | Build scripts padrão | **Darner** — xtask mais flexível | Preservar xtask |

---

## 3. Diagnóstico Técnico

### 3.1 Pontos Fortes

| Projeto | Pontos Fortes |
|---|---|
| **Darner** | • GPU pipeline extremamente profundo (283k linhas)<br>• Compilador/translator DXIL completo (`darner-shader`)<br>• HLE abrangente (63k linhas)<br>• Otimizações de memória avançadas (heap twin, 256B buffers)<br>• Suporte DLSS FG nativo (RTX 40/50)<br>• Bench kit automatizado<br>• `xtask` para build customizado<br>• Licença GPL-3.0 compatível |
| **LARP** | • UX/onboarding superior (launcher, configure, VRAM presets)<br>• Raw Input mouse/keyboard nativo<br>• Correções AMD ativas (branches `amd-rdna2`, releases `-amd`)<br>• Painéis de performance visuais<br>• Shader replacement system (decompiled title shaders)<br>• Tracy profiling integrado<br>• Preload tuning / DirectStorage<br>• Troubleshooting docs práticas<br>• Releases empacotados (FULL/UPDATE, NVIDIA/AMD/Linux)<br>• Input DualSense completo + adaptive triggers<br>• Sistema de settings persistente (INI + menu) |

### 3.2 Pontos Fracos

| Projeto | Pontos Fracos |
|---|---|
| **Darner** | • Launcher/scripts básicos<br>• Sem Raw Input mouse/keyboard nativo<br>• Menos foco em usabilidade/onboarding<br>• Shader replacement limitado<br>• Sem profiling visual (Tracy)<br>• Packaging manual |
| **LARP** | • GPU pipeline muito mais raso (122k vs 283k)<br>• HLE menos completo (35k vs 63k)<br>• Shader compiler mais simples<br>• Sem heap twin / 256B buffers<br>• Menos otimizações de VRAM profundas<br>• Dependência de branches `agent/*` experimentais |

### 3.3 Recursos Exclusivos

| Exclusivo do Darner | Exclusivo do LARP |
|---|---|
| Graphics-heap twin | Raw Input mouse/keyboard |
| 256-byte constant buffers | Performance panels (HUD visual) |
| Conditional flag stores | Tracy profiling (`larp-tracy`) |
| DLSS FG nativo RTX 40/50 | Shader replacement (decompiled) |
| Bench kit automatizado | AMD-specific fixes/releases |
| `xtask` build system | DirectStorage / preload tuning |
| PE loader robusto (1.7k vs 601) | VRAM presets (Series S/X) |
| DualSense haptics via WASAPI | Settings menu persistente + inline comments |
| zip-logs integrado (F1) | GTA VI specific key mappings |

### 3.4 Código Integração Direta vs Adaptação vs Reescrita

| Categoria | Componentes | Ação |
|---|---|---|
| **Integração direta** | `darner-core`, `darner-pe`, `darner-loader`, `darner-simd`, `darner-formats` (base), `darner-gpu` (core), `darner-shader` (compiler), `xtask`, bench kit | Copiar como base do workspace CraudeLarper |
| **Adaptação necessária** | `darner-hle` + `larp-hle` (merge), `darner-pipeline` + `larp-pipeline`, `darner-shader` + `larp-shader` (replace shaders), `darner-gpu` + otimizações LARP (shadow pool, texture_at), launcher scripts, config system (TOML → INI + menu) | Mesclar traits, unificar APIs, portar fixes |
| **Reescrita** | App entry point (unificar `darner` + `larp` binários), workspace Cargo.toml unificado, branding, CI/CD, release packaging | Novo código |
| **Descartar** | `reference/larp/` (read-only), scripts `.cmd` duplicados, branches experimentais `agent/*` não mergeadas | Não incluir |

### 3.5 Conflitos de Arquitetura

1. **Nomes de crates:** `darner-*` vs `larp-*` — unificar prefixo para `craudelarper-*` ou manter `darner-*` como base e aliasar.
2. **Config:** Darner usa TOML (`darner.example.toml` + env `DARNER_*`); LARP usa INI (`controls.ini` + env `LARP_*`) + menu. Precisa decisão única.
3. **Shaders:** Darner compila; LARP substitui. Sistema híbrido necessário.
4. **App binary:** Dois binários (`darner`, `larp`) → um só (`craudelarper`).
5. **Licença:** Ambos GPL-3.0-or-later → compatíveis, manter.

### 3.6 Dependências Incompatíveis / Riscos

- **Rust version:** Darner 1.89, LARP 1.88 → usar 1.89+ (Darner).
- **Edition:** Ambos 2024 → OK.
- **Dependencies externas:** Verificar `Cargo.lock` de ambos para conflitos de versão (wgpu, windows-rs, dxil, etc.).
- **Darner-gpu 283k linhas** pode ter código unsafe complexo — auditoria necessária ao mesclar otimizações LARP.

### 3.7 Oportunidades de Otimização

1. **Heap twin + shadow pool cap** → VRAM management unificado.
2. **Texture_at cache (LARP) + conditional flags (Darner)** → shader binding cache.
3. **Tracy profiling** → integrar no workspace para dev/profiling.
4. **Raw Input** → latência de input menor.
5. **Shader replacement** → compatibilidade jogos problemáticos.
6. **Preload tuning** → tempos de loading.
7. **Release packaging** → distribuição amigável.

---

## 4. Recomendação: Base Principal = Darner

**Justificativa:**
- Arquitetura GPU/HLE significativamente mais madura e completa.
- Compilador DXIL próprio (crítico para compatibilidade).
- Otimizações de memória/VRAM profundas (heap twin, 256B buffers).
- Bench kit e `xtask` para CI/CD robusto.
- Licença idêntica.

**Estratégia:** CraudeLarper = **Darner como motor técnico** + **LARP como camada de UX/compatibilidade/qualidade de vida**.

---

## 5. Próximos Passos (Fase 2)

1. Documentar arquitetura unificada (`docs/architecture/unified-architecture.md`).
2. Definir estrutura de workspace e nomes de crates finais.
3. Planejar merge de `darner-hle` + `larp-hle`.
4. Planejar integração shaders (compiler + replace).
5. Planejar launcher/config unificado.
6. Inicializar repositório CraudeLarper com estrutura base.