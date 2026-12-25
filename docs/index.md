---
layout: default
title: D810G — Industrial-Grade Ghidra Deobfuscation Framework & Z3 CLI
---

**English** | [简体中文](cn/) · [GitHub Repository](https://github.com/overkazaf/D810G)

# D810G

**Industrial-Grade Deobfuscation Framework for Ghidra 11.x & Standalone Z3/Unicorn CLI Engine.**

![Tests](https://img.shields.io/badge/Tests-398_Passing-10b981?style=flat-square)
![MBA Rules](https://img.shields.io/badge/MBA_Rules-96_Z3_Verified-22d3ee?style=flat-square)
![Ghidra](https://img.shields.io/badge/Ghidra-11.x_Plugin_%2B_Analyzer-bf360c?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square)
![Arch](https://img.shields.io/badge/Arch-x86__64_%7C_ARM64_%7C_ARM32-f59e0b?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-8b5cf6?style=flat-square)

D810G brings IDA Pro D-810 level structural and algebraic deobfuscation — plus **Tigress VM devirtualization** and a **standalone zero-Ghidra CLI** — to the open-source Ghidra reverse-engineering platform.

<p align="center">
  <img src="assets/mockups/ghidra_comparison.svg" alt="Before and After D810G Deobfuscation in Ghidra" width="1000">
</p>

---

## Open-Source Benchmark Matrix

| Capability | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` | Stock Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **Control Flow Deflattening** | ✅ **OLLVM + Tigress (Unicorn + Keystone)** | ✅ OLLVM microcode | ⚠️ Detection rules only | ❌ |
| **MBA Simplification** | ✅ **96 rules (6 packs) + Deep Fixpoint + Z3 Proof** | ✅ 200+ microcode rules | ❌ | ❌ |
| **Opaque Predicates** | ✅ **Z3 BitVec SAT + Number Theory / Int Fallback** | ✅ Microcode rules | ⚠️ Detection / single scripts | ❌ |
| **Bogus Control Flow (BCF)** | ✅ **Automated fake branch stripping** | ✅ | ❌ | ❌ |
| **Dead Code Elimination** | ✅ **BFS reachability + NOP patch (`x86_64`/`ARM64`/`ARM32`)** | ✅ Hex-Rays optimizer | ❌ | ⚠️ Partial IR |
| **String Decryption** | ✅ **XOR, multi-byte/index XOR, RC4, ROT-N, Table** | ⚠️ Custom hooks | ✅ `FLOSS` / family scripts | ❌ |
| **VM Devirtualization** | ✅ **Tigress VM dispatcher, handler classify & trace** | ❌ | ⚠️ Manual scripts | ❌ |
| **Multi-Pass Pipeline** | ✅ **7-pass auto-chaining fixpoint orchestrator** | ✅ | ❌ | ❌ |
| **Standalone CLI & REPL** | ✅ **`simplify`, `opaque`, `rules`, `batch`, `interactive`, `pipeline`** | ❌ Coupled to IDA | ✅ `capa` triage CLI | ❌ |
| **Free & Open Source** | ✅ **Apache 2.0 ($0)** | ❌ Requires IDA + Hex-Rays ($2,700+) | ✅ Apache 2.0 / MIT | ✅ Apache 2.0 |

---

## Quick Demo (No Ghidra Required)

### 1. Multi-Pass Deep MBA Simplification (`--deep`)

```console
$ PYTHONPATH=python python -m d810g_engine cli simplify --deep "((x | y) - (x & y)) ^ ((x | y) - (x & y))"
  ((x | y) - (x & y)) ^ ((x | y) - (x & y))
  -> ((x ^ y) ^ ((x | y) - (x & y)))  (step 1, mba_xor_1)
  -> ((x ^ y) ^ (x ^ y))              (step 2, mba_xor_1)
  -> 0                                (step 3, mba_zero_1)
  Final: Z3 verified equivalent
  Iterations: 3, fixpoint: True
```

<p align="center">
  <img src="assets/recordings/deep_mba.svg" alt="Deep MBA Simplification Demo" width="820">
</p>

### 2. Opaque Predicate Classification

```console
$ PYTHONPATH=python python -m d810g_engine cli opaque "x == x"
  -> ALWAYS TRUE  -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "(x & 1) == 2" --bits 64
  -> ALWAYS FALSE -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "x > 5"
  -> DYNAMIC      -- real condition, keep as-is
```

<p align="center">
  <img src="assets/recordings/opaque.svg" alt="Opaque Predicate Demo" width="820">
</p>

---

## Hybrid Architecture & 7-Pass Fixpoint Pipeline

![Architecture](assets/architecture.svg)

### 7-Pass Deobfuscation Pipeline (`deflat_ollvm → deflat_tigress → bcf → opaque → mba → dce → strings`)

![Pipeline](assets/pipeline.svg)

### MBA Simplification & Z3 Equivalence Proof Flow

![MBA Flow](assets/mba-flow.svg)

---

## Get Started in 60 Seconds

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Standalone CLI commands
PYTHONPATH=python python -m d810g_engine cli simplify "(x | y) - (x & y)"
PYTHONPATH=python python -m d810g_engine cli rules --verify
PYTHONPATH=python python -m d810g_engine cli interactive

# Run all 8 interactive module demos
PYTHONPATH=python python demo/demo_all.py
```

---

## Deep-Dive Module Documentation

- **[Control Flow Deflattening](modules/deflattening)** — OLLVM switch state-machine & Tigress indirect-jump / if-chain recovery via Unicorn + Keystone
- **[MBA Simplification](modules/mba)** — 96 rules across 6 packs (`basic`, `hackers_delight`, `ollvm`, `constant_folding`, `advanced`, `chains`) + Z3 equivalence verification
- **[Opaque Predicates & BCF](modules/opaque)** — Bitvector SAT + advanced integer/number-theory invariants + bogus branch stripping
- **[String Decryption](modules/strings)** — Automated single/multi-byte/index XOR, RC4 brute-force, ROT-N & lookup-table recovery
- **[VM Devirtualization](modules/virtualization)** — Tigress VM dispatcher detection, handler semantic classification & bytecode trace lifting
- **[7-Pass Fixpoint Pipeline](modules/pipeline)** — Multi-pass CFG state mutation until zero new patches remain
- **[Step-by-Step Tutorial](tutorial)** — Hands-on walkthrough from standalone CLI to Ghidra 11.x Extension & `analyzeHeadless`

---

## Verified Project Metrics

- **398** automated pytest unit & binary integration tests (Python 3.11 / 3.12 / 3.13 CI + Ghidra 11.3 Java 17 build)
- **96** Z3-verified MBA simplification rules across **6** modular JSON packs
- **7** chained deobfuscation passes with automatic fixpoint convergence
- **8** runnable interactive demo scripts (`demo/demo_*.py`)
- **3** binary patching target architectures (`x86_64`, `ARM64`, `ARM32`)

---

## Related Ecosystem

- **[unpack](https://github.com/overkazaf/unpack)** — Commercial-grade Android APK unpacker (30 packers, Memory / Frida / eBPF engines, 10-step DEX repair & Web Studio)
- **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** — Distilling `.so` Static Contract Analysis + Frida 17 Dynamic Observability from `GLM-5.4` (754B) to `Qwen4-35B-A3B`
- **[cap](https://github.com/overkazaf/cap)** · **[re-agent](https://github.com/overkazaf/re-agent)** · **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** · **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** · **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** · **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)**
