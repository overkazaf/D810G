<div align="center">

# D810G

**Industrial-Grade Deobfuscation Framework for Ghidra 11.x & Standalone CLI Engine**

*Control Flow Deflattening · 96 Z3-Verified MBA Rules · Opaque Predicates & BCF · String Decryption · Tigress VM Devirtualization*

**[English](./README.md) | [简体中文](./README_CN.md)** · **[🌐 Live Documentation & Showcase](https://overkazaf.github.io/D810G/)**

[![Stars](https://img.shields.io/github/stars/overkazaf/D810G?style=flat-square&color=22d3ee)](https://github.com/overkazaf/D810G/stargazers)
[![Live Docs](https://img.shields.io/badge/Docs-GitHub_Pages-22d3ee?style=flat-square&logo=github)](https://overkazaf.github.io/D810G/)
[![Ghidra](https://img.shields.io/badge/Ghidra-11.x_Plugin_%2B_Analyzer-bf360c?style=flat-square)](https://github.com/NationalSecurityAgency/ghidra)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![MBA Rules](https://img.shields.io/badge/MBA_Rules-96_Z3_Verified-38bdf8?style=flat-square)](#mba-rule-sets)
[![Tests](https://img.shields.io/badge/Tests-398_Passing-10b981?style=flat-square)](#building--testing-from-source)
[![Arch](https://img.shields.io/badge/Arch-x86__64_%7C_ARM64_%7C_ARM32-f59e0b?style=flat-square)](#architecture-support)
[![License](https://img.shields.io/badge/License-Apache_2.0-8b5cf6?style=flat-square)](./LICENSE)

<br>

<img src="docs/assets/mockups/ghidra_comparison.svg" alt="Before and After D810G Deobfuscation in Ghidra" width="96%">

</div>

---

## Overview

**D810G** brings [IDA Pro D-810](https://gitlab.com/eshard/d810)-grade structural and algebraic deobfuscation — plus **Tigress VM devirtualization** and a **zero-Ghidra standalone CLI** — to the open-source Ghidra reverse-engineering ecosystem.

Modern compiler-level obfuscators (**OLLVM**, **Hikari**, **Armariris**, **Tigress**) break static decompilation by combining control-flow flattening (CFF), Mixed Boolean-Arithmetic (MBA) expressions, opaque predicates, bogus control flow (BCF), encrypted strings, and custom bytecode virtual machines. D810G defeats them systematically using a **hybrid Java + Python architecture**:

- **Ghidra Java Extension (`src/main/java/d810g/`)**: Provides interactive right-click deobfuscation (`D810GPlugin`), one-click automatic binary triage (`D810GAnalyzer`), headless batch scripting (`headless_deobfuscate.py`), P-code CFG extraction, and safe transactional binary patching (`PatchManager`).
- **Python Analysis Engine (`python/d810g_engine/`)**: Communicates over stdio JSON-RPC (or runs standalone via CLI) and orchestrates **Z3** formal equivalence proving, **Unicorn** CPU emulation, **Capstone** disassembly, and **Keystone** multi-arch instruction assembly across a **7-pass fixpoint pipeline**.

---

## Open-Source Ecosystem Benchmark

D810G complements binary capability triage tools (`capa`, `OALabs` research scripts) while bringing active multi-pass binary rewriting and SMT-verified MBA simplification to Ghidra without proprietary IDA Hex-Rays licensing:

| Capability | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` Scripts | Stock Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Role** | **Active multi-pass deobfuscation & binary patching** | Microcode MBA & CFF deobfuscation in IDA | Capability detection (`capa`) & targeted malware triage (`OALabs`) | General-purpose decompiler & disassembler |
| **Host Platform & Cost** | **Ghidra 11.x + Standalone CLI (100% Free, Apache 2.0)** | IDA Pro + Hex-Rays Decompiler ($2,700+ commercial) | Standalone CLI / IDA & Ghidra scripts (Free / OSS) | Ghidra 11.x (Free / Apache 2.0) |
| **Control Flow Deflattening** | **OLLVM switch-dispatch + Tigress indirect-jump & if-chain (Unicorn + Keystone)** | OLLVM microcode CFF un-flattening | Rule detection only (`capa` identifies CFF patterns) | Manual scripting required |
| **MBA Simplification** | **96 rules across 6 sets + bottom-up deep fixpoint + live Z3 equivalence proof** | 200+ Hex-Rays microcode rules (pattern-based) | Not targeted | Basic constant folding only |
| **Opaque Predicates & BCF** | **Z3 bitvector SAT + number-theory / integer-arithmetic + bogus branch stripping** | Microcode opaque predicate rules | Detection rules / single-family scripts | Unresolved fake branches pollute decompiler |
| **Dead Code Elimination** | **BFS CFG reachability + multi-arch NOP patching (`x86_64`, `ARM64`, `ARM32`)** | Delegated to Hex-Rays microcode optimizer | Not targeted | Partial IR dead-code removal |
| **String Decryption** | **Single/multi-byte/index XOR, RC4 key search, ROT-N & substitution tables** | Custom rule hooks (limited string recovery) | `FLOSS` / targeted family string decryptors | Manual script per binary |
| **VM Devirtualization** | **Tigress VM dispatcher detection, handler classification & bytecode trace lifting** | Not included | Manual / family-specific research scripts | None |
| **Standalone CLI & REPL** | **`simplify`, `opaque`, `rules --verify`, `batch`, `interactive` REPL, `pipeline`** | Coupled to IDA SDK | `capa` CLI (detection, non-rewriting) | `analyzeHeadless` only |

---

## Architecture & 7-Pass Fixpoint Pipeline

```mermaid
flowchart LR
    subgraph Host["Ghidra 11.x (Java 17) or Standalone User"]
        UI["D810GPlugin UI<br/>Right-Click Action"]
        ANA["D810GAnalyzer<br/>Auto-Analysis"]
        HDL["Headless Script<br/>analyzeHeadless"]
        CLI["Standalone CLI & REPL<br/>python -m d810g_engine cli"]
    end

    subgraph IPC["Core Bridge"]
        PM["PcodeUtils &<br/>PatchManager"]
        RPC["JSON-RPC Server<br/>(stdio Content-Length)"]
    end

    subgraph Pipeline["d810g_engine · 7-Pass Fixpoint Pipeline (Python 3.11+)"]
        direction LR
        P1["1. deflat_ollvm<br/>Unicorn State Trace"] --> P2["2. deflat_tigress<br/>JumpTable & If-Chain"]
        P2 --> P3["3. bcf<br/>Bogus Branch Strip"]
        P3 --> P4["4. opaque<br/>Z3 BitVec & Number Theory"]
        P4 --> P5["5. mba<br/>96-Rule Deep Z3 Simplify"]
        P5 --> P6["6. dce<br/>BFS Reachability + NOP"]
        P6 --> P7["7. strings<br/>XOR / RC4 / ROT-N / Sub"]
        P7 -. "Patches > 0<br/>(Iterate to Fixpoint)" .-> P1
    end

    subgraph VM["Out-of-Band VM Analysis"]
        VMA["Tigress VM Analyzer<br/>Dispatcher + Handler Classify + Bytecode Tracer"]
    end

    UI & ANA & HDL --> PM <--> RPC --> Pipeline
    RPC --> VMA
    CLI --> Pipeline
    CLI --> VMA
```

<details>
<summary><b>View Detailed Architecture & Pipeline Diagrams (SVG)</b></summary>

<br>

![Architecture](docs/assets/architecture.svg)

![Pipeline](docs/assets/pipeline.svg)

</details>

---

## Feature Matrix

| Module | Capability Highlights | Engine Stack |
| :--- | :--- | :--- |
| **Control Flow Deflattening** | Recovers OLLVM state-variable switch dispatchers and Tigress indirect-jump / if-chain CFF into direct basic-block edges | Unicorn + Keystone + Capstone |
| **MBA Simplification** | **96 rules** across 6 JSON rule packs; recursive sub-expression matching, multi-pass fixpoint iteration (`--deep`), 8/16/32/64-bit formal equivalence proof | AST Matcher + Z3 Solver |
| **Opaque Predicate Elimination** | Proves `ALWAYS_TRUE`, `ALWAYS_FALSE`, or `DYNAMIC` conditions via bitvector SAT plus integer-arithmetic & number-theoretic invariants | Z3 BitVec + Int Fallback |
| **Bogus Control Flow (BCF)** | Identifies and strips fake conditional branches guarded by opaque predicates and rewires block successors in place | CFG Analyzer + Z3 |
| **Dead Code Elimination (DCE)** | Computes BFS reachability from function entry after CFF/BCF/Opaque rewrites and overwrites unreachable blocks with architecture-native NOPs | CFG BFS + Multi-Arch NOPs |
| **String Decryption** | Automated recovery of single-byte XOR, multi-byte & index-XOR, RC4 brute-force key search, ROT-N, and lookup-table substitution | Section Scanner + Decryptors |
| **VM Devirtualization** | Detects Tigress virtualized dispatchers, classifies arithmetic/stack/branch VM handlers, traces bytecode execution, and lifts readable pseudocode | Capstone + VM Bytecode Tracer |
| **7-Pass Fixpoint Orchestrator** | Chains `deflat_ollvm → deflat_tigress → bcf → opaque → mba → dce → strings`, mutating the block graph until zero new patches remain | `pipeline/orchestrator.py` |
| **Interactive Rule REPL** | Live `test`, multi-width Z3 `verify`, custom rule `add`, and JSON rule-pack `save` directly from the terminal | `interactive.py` |
| **Ghidra Plugin, Analyzer & Headless** | Interactive context menu + Results panel, automatic background `Analyzer` during binary import, and batch `analyzeHeadless` post-script | Ghidra 11.x Extension API |

### Architecture Support

| Target Architecture | Control Flow Deflattening | Keystone Binary Patching | Dead Code NOP Fill |
| :--- | :---: | :---: | :---: |
| **`x86_64`** | ✅ | ✅ | ✅ |
| **`ARM64` (`AArch64`)** | ✅ | ✅ | ✅ |
| **`ARM32`** | ✅ | ✅ | ✅ |

---

## Installation & Quick Start

### Option 1: Standalone CLI & Rule Engine (No Ghidra Needed)

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

#### 1. Single-Pass & Multi-Pass (`--deep`) MBA Simplification

```console
$ PYTHONPATH=python python -m d810g_engine cli simplify "(x | y) - (x & y)"
  (x | y) - (x & y)
  -> (x ^ y) (Z3 verified)
  Rule: mba_xor_1

$ PYTHONPATH=python python -m d810g_engine cli simplify --deep \
    "((x | y) - (x & y)) ^ ((x | y) - (x & y))"
  ((x | y) - (x & y)) ^ ((x | y) - (x & y))
  -> ((x ^ y) ^ ((x | y) - (x & y)))  (step 1, mba_xor_1)
  -> ((x ^ y) ^ (x ^ y))              (step 2, mba_xor_1)
  -> 0                                (step 3, mba_zero_1)
  Final: Z3 verified equivalent
  Iterations: 3, fixpoint: True
```

<p align="center">
  <img src="docs/assets/recordings/mba.svg" alt="MBA Simplification Demo" width="49%">
  <img src="docs/assets/recordings/deep_mba.svg" alt="Deep MBA Simplification Demo" width="49%">
</p>

#### 2. Opaque Predicate Classification

```console
$ PYTHONPATH=python python -m d810g_engine cli opaque "x == x"
  x == x
  -> ALWAYS TRUE  -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "(x & 1) == 2" --bits 64
  (x & 1) == 2
  -> ALWAYS FALSE -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "x > 5"
  x > 5
  -> DYNAMIC      -- real condition, keep as-is
```

<p align="center">
  <img src="docs/assets/recordings/opaque.svg" alt="Opaque Predicate Detection Demo" width="800">
</p>

#### 3. Interactive Rule Editor & Z3 Verifier REPL

```console
$ PYTHONPATH=python python -m d810g_engine cli interactive
  D810G Interactive Rule Editor
  Loaded 96 rules from 6 files

d810g> test (x | y) - (x & y)
  -> (x ^ y)  [Z3 verified]
     Rule: mba_xor_1

d810g> verify (x & y) + (x ^ y) = x | y
  8-bit:  EQUIVALENT
  16-bit: EQUIVALENT
  32-bit: EQUIVALENT
  64-bit: EQUIVALENT

d810g> add my_rule ~(~x & ~y) = x | y
  Added rule 'my_rule': ~(~x & ~y) -> x | y [verified]
```

#### 4. Complete Standalone CLI Reference

```bash
PYTHONPATH=python python -m d810g_engine cli simplify "<expr>"                  # One-shot MBA simplify (+ Z3 check)
PYTHONPATH=python python -m d810g_engine cli simplify --deep "<expr>"           # Multi-pass fixpoint simplification
PYTHONPATH=python python -m d810g_engine cli simplify --json "<expr>"           # Machine-readable JSON output
PYTHONPATH=python python -m d810g_engine cli opaque "<cond>" --bits 64          # Classify opaque predicate (signed/unsigned)
PYTHONPATH=python python -m d810g_engine cli rules                              # List all 96 MBA rules across 6 packs
PYTHONPATH=python python -m d810g_engine cli rules --verify                     # Formally verify all 96 rules via Z3
PYTHONPATH=python python -m d810g_engine cli batch < exprs.txt                  # Batch simplify expressions from stdin
PYTHONPATH=python python -m d810g_engine cli interactive                        # Launch interactive rule REPL
PYTHONPATH=python python -m d810g_engine cli pipeline input.json                # Run full 7-pass fixpoint pipeline
PYTHONPATH=python python -m d810g_engine cli pipeline input.json --passes bcf opaque mba dce
```

---

### Option 2: Run the 8 Built-In Interactive Module Demos

```bash
# Execute the complete showcase suite in one shot
PYTHONPATH=python python demo/demo_all.py

# Or run individual module demonstrations
PYTHONPATH=python python demo/demo_mba.py         # MBA simplification (7 examples + Z3 proof table)
PYTHONPATH=python python demo/demo_deep_mba.py    # Multi-pass iterative simplification chain
PYTHONPATH=python python demo/demo_opaque.py      # Opaque predicate classification (true / false / dynamic)
PYTHONPATH=python python demo/demo_bcf.py         # 3-layer Bogus Control Flow removal with ASCII CFG diagrams
PYTHONPATH=python python demo/demo_deflat.py      # OLLVM Control Flow Flattening state-machine recovery
PYTHONPATH=python python demo/demo_strings.py     # String decryption (XOR / RC4 / multi-byte / ROT-N)
PYTHONPATH=python python demo/demo_vm.py          # Tigress VM handler classification + Fibonacci trace lifting
PYTHONPATH=python python demo/demo_pipeline.py    # End-to-end 7-pass pipeline with fixpoint convergence
```

---

### Option 3: Ghidra 11.x Extension (GUI Plugin, Auto-Analyzer & Headless)

```bash
# 1. Build the Ghidra 11.x extension ZIP (requires JDK 17+)
export GHIDRA_INSTALL_DIR=/path/to/ghidra_11.x
$GHIDRA_INSTALL_DIR/support/gradle/gradlew buildExtension

# 2. Install dist/*.zip in Ghidra: File > Install Extensions > Add extension
# 3. Provision the Python virtual environment inside the installed extension folder:
cd <ghidra_extensions_dir>/D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

- **Interactive Plugin**: Right-click any obfuscated function in the Decompiler or Listing view → **D810G > Deobfuscate Function** and inspect applied patches in the **D810G Results** dockable panel.
- **Automatic Analyzer**: Enable **D810G Deobfuscation** under **Analysis > Auto Analyze** to automatically detect and clean obfuscated functions on import.
- **Headless Batch Deobfuscation**:
  ```bash
  $GHIDRA_INSTALL_DIR/support/analyzeHeadless /path/to/project ProjectName \
      -import target_binary -postScript scripts/headless_deobfuscate.py
  ```

<details>
<summary><b>More Ghidra Plugin Workflow Screenshots</b></summary>

<br>

**1. Obfuscated Function Before D810G:**
<p align="center">
  <img src="docs/assets/mockups/ghidra_before.svg" alt="Ghidra showing OLLVM-obfuscated code" width="800">
</p>

**2. Context Menu Trigger (`D810G > Deobfuscate Function`):**
<p align="center">
  <img src="docs/assets/mockups/ghidra_rightclick.svg" alt="D810G right-click context menu" width="800">
</p>

**3. Reconstructed Control Flow & Results Panel After D810G:**
<p align="center">
  <img src="docs/assets/mockups/ghidra_after.svg" alt="Ghidra showing deobfuscated code with D810G results" width="800">
</p>

</details>

---

## MBA Rule Sets

D810G ships with **96 Z3-verified MBA simplification rules** organized across 6 modular JSON packs in `data/rules/`:

| Rule File | Count | Scope & Identities Covered |
| :--- | :---: | :--- |
| `mba_basic.json` | **7** | Core linear MBA identities (`(x \| y) - (x & y) → x ^ y`, `(x & y) + (x \| y) → x + y`, etc.) |
| `mba_hackers_delight.json` | **16** | Bitwise idioms from *Hacker's Delight* (`abs`, `min`, `max`, average without overflow, De Morgan) |
| `mba_ollvm.json` | **10** | Canonical OLLVM / Hikari `-mllvm -sub` instruction substitution patterns |
| `mba_constant_folding.json` | **10** | Algebraic zero/one/idempotent identities and bitmask folding |
| `mba_advanced.json` | **28** | Multi-variable, higher-degree, and nested polynomial/bitwise MBA forms |
| `mba_chains.json` | **25** | Multi-step intermediate rewrite rules enabling deep fixpoint convergence |

Add custom rules anytime by dropping a JSON file into `data/rules/` or saving verified rules from `python -m d810g_engine cli interactive`.

---

## Building & Testing from Source

CI continuously validates both the **Ghidra 11.3 Java Extension build** (JDK 17) and the **398-test Python engine matrix** across Python 3.11, 3.12, and 3.13:

```bash
pip install -r requirements-dev.txt
PYTHONPATH=python python -m pytest test/ -v
```

<p align="center">
  <img src="docs/assets/recordings/tests.svg" alt="D810G 398-Test Suite Demo" width="800">
</p>

---

## Project Structure

```text
D810G/
├── src/main/java/d810g/         # Ghidra 11.x Extension (Java 17)
│   ├── D810GPlugin.java         # Interactive GUI plugin entry point
│   ├── D810GAnalyzer.java       # Automatic background Ghidra Analyzer
│   ├── actions/                 # Context menu actions (DeobfuscateFunctionAction)
│   ├── core/                    # DeobfuscationOrchestrator, PatchManager, PcodeUtils
│   ├── engine/                  # Python subprocess lifecycle & stdio JSON-RPC client
│   └── ui/                      # Dockable D810GProvider results table
├── python/d810g_engine/         # Deobfuscation & SMT/Emulation Engine (Python 3.11+)
│   ├── server.py & protocol.py  # Content-Length framed JSON-RPC server
│   ├── cli.py & interactive.py  # Standalone CLI & Z3 rule editor REPL
│   ├── deflattener/             # OLLVM & Tigress CFF recovery (Unicorn + symbolic helpers)
│   ├── mba/                     # 96-rule AST matcher, multi-pass engine & Z3 verifier
│   ├── opaque/                  # Bitvector SAT & advanced number-theoretic predicates
│   ├── bcf/                     # Bogus Control Flow detector & branch stripper
│   ├── dce/                     # BFS reachability & multi-arch NOP dead code eliminator
│   ├── strings/                 # XOR, multi-byte XOR, RC4, ROT-N & table decryptors
│   ├── virtualization/          # Tigress VM dispatcher analyzer, disassembler & tracer
│   └── pipeline/                # 7-pass fixpoint orchestrator
├── data/rules/                  # 6 modular JSON rule packs (96 Z3-verified MBA rules)
├── demo/                        # 8 self-contained interactive module demos
├── scripts/                     # Ghidra analyzeHeadless post-scripts
├── docs/                        # Bilingual documentation site (EN + 中文) & SVG recordings
└── test/                        # 398 automated unit & binary integration tests
```

---

## Related Reverse-Engineering & Security AI Ecosystem

Explore sibling open-source tools by [@overkazaf](https://github.com/overkazaf):

| Project | Domain | Description |
| :--- | :--- | :--- |
| **[D810G](https://github.com/overkazaf/D810G)** | Binary Deobfuscation | OLLVM / Tigress / MBA / VM deobfuscation framework for Ghidra 11.x & standalone CLI |
| **[unpack](https://github.com/overkazaf/unpack)** | Android Unpacking & RE | 30-packer detector, 3-engine auto-unpacker (Memory / Frida / eBPF), 10-step DEX repair & Web Studio |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** | Security AI Distillation | Distilling `.so` ELF Static Contract Analysis + Frida 17 Dynamic Observability from `GLM-5.4` (754B) into `Qwen4-35B-A3B` |
| **[cap](https://github.com/overkazaf/cap)** | Binary Capability Analysis | Fast binary capability & behavioral reverse-engineering toolkit |
| **[re-agent](https://github.com/overkazaf/re-agent)** | Autonomous RE Agent | AI-assisted reverse-engineering workflow automation agent |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** · **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** · **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** · **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)** | `*4Ghidra` Suite | Symbolic taint/execution, automated struct recovery, vulnerability hunting & fuzz-harness synthesis for Ghidra |

---

## Credits & License

Inspired by [eShard D-810](https://gitlab.com/eshard/d810) and [D-810-ng](https://github.com/nickcano/D-810-ng), re-architected from the ground up for Ghidra 11.x and standalone multi-architecture reverse engineering.

Licensed under the **Apache License 2.0**. See [LICENSE](./LICENSE) for details.
