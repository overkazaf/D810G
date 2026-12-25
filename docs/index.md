---
layout: default
title: D810G — Industrial-Grade Ghidra Deobfuscation Framework & Z3 CLI
---

<div class="p5-terminal">
  <div class="p5-term-bar">
    <span class="p5-dot"></span><span class="p5-dot"></span><span class="p5-dot"></span>
    <span class="p5-term-title">+5@research: ~/D810G — zsh (Ghidra 11.x + Z3/Unicorn CLI)</span>
    <span class="p5-term-status">[398 tests PASS · 96 Z3 rules]</span>
  </div>
  <div class="p5-term-body">
    <div class="p5-line"><span class="p5-prompt">+5@research</span>:<span class="p5-path">~/D810G</span>$ <span class="p5-cmd">d810g --about</span></div>
    <h1>D810G // Ghidra 11.x &amp; Z3 Deobfuscation Engine</h1>
    <div class="p5-line p5-out">Industrial-grade structural &amp; algebraic binary deobfuscation — bringing IDA D-810 level MBA rewriting, OLLVM/Tigress CFG deflattening, VM devirtualization, and a zero-Ghidra Z3 CLI to open-source reverse engineering.</div>
    <div class="p5-line" style="margin-top:10px;"><span class="p5-prompt">+5@research</span>:<span class="p5-path">~/D810G</span>$ <span class="p5-cmd">PYTHONPATH=python python -m d810g_engine cli pipeline --target libollvm_vmp.so --arch arm64 --verify-z3</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 1/7]</span> deflat_ollvm    :: emulated 14 switch state-machine blocks via Unicorn + Keystone</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 2/7]</span> deflat_tigress  :: lifted 6 indirect jump dispatchers -&gt; direct CFG edges</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 3/7]</span> bcf             :: stripped 19 bogus control-flow branches</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 4/7]</span> opaque          :: eliminated 23 opaque predicates <span class="p5-path">[Z3 BitVec64 UNSAT proven]</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 5/7]</span> mba             :: simplified 41 nested MBA exprs across 96 rules <span class="p5-path">[fixpoint=3, Z3 EQUIV]</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 6/7]</span> dce             :: patched 312 unreachable bytes -&gt; ARM64 NOP (<code>0xd503201f</code>)</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 7/7]</span> strings         :: decrypted 28 XOR / RC4 / ROT-N / Table payloads into symbols</div>
    <div class="p5-line"><span class="p5-hl">[fixpoint]</span> converged in 2 rounds · 0 unverified rewrites · ready for Ghidra 11.x / analyzeHeadless <span class="p5-cursor"></span></div>

    <div class="p5-tags">
      <span class="p5-tag">ghidra-11.x</span>
      <span class="p5-tag">z3-bitvec</span>
      <span class="p5-tag">mba-96-rules</span>
      <span class="p5-tag">ollvm-tigress</span>
      <span class="p5-tag">vm-devirt</span>
      <span class="p5-tag">x86_64-arm64-arm32</span>
      <span class="p5-tag">apache-2.0</span>
    </div>

    <div class="p5-actions">
      <a class="p5-btn p5-btn-primary" href="#quickstart">&gt; ./quickstart</a>
      <a class="p5-btn" href="modules/pipeline">./7-pass-pipeline</a>
      <a class="p5-btn" href="modules/mba">./mba-96-rules</a>
      <a class="p5-btn" href="tutorial">./tutorial</a>
      <a class="p5-btn" href="cn/">[切换中文]</a>
      <a class="p5-btn" href="https://github.com/overkazaf/D810G" target="_blank" rel="noopener">git clone D810G</a>
    </div>
  </div>
</div>

<div class="p5-metrics">
  <div class="p5-metric">
    <div class="p5-metric-val">398</div>
    <div class="p5-metric-label">pytest unit + binary CI</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">96</div>
    <div class="p5-metric-label">Z3-verified MBA rules</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">7-Pass</div>
    <div class="p5-metric-label">auto-fixpoint pipeline</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">3 Arch</div>
    <div class="p5-metric-label">x86_64 · ARM64 · ARM32</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">$0</div>
    <div class="p5-metric-label">Apache-2.0 open source</div>
  </div>
</div>

<div class="p5-insight">
  <div class="p5-insight-head">
    <span class="p5-insight-tag">[INSIGHT]</span>
    <span class="p5-insight-title">Why Single-Pass Pattern Matching Fails on Layered OLLVM + Tigress Binaries</span>
  </div>
  <p>Production protectors interleave control-flow flattening with Mixed Boolean-Arithmetic (MBA) state updates and number-theoretic opaque predicates: a switch dispatcher variable cannot be resolved until nested MBA arithmetic collapses, and dead bogus blocks cannot be NOP-patched until Z3 proves branch infeasibility. D810G chains <strong>7 mutually reinforcing passes</strong> to a global fixpoint while verifying every algebraic rewrite via <strong>Z3 BitVec SMT equivalence</strong>.</p>
</div>

<div class="p5-diagram">
  <img src="assets/mockups/ghidra_comparison.svg" alt="Before and After D810G Deobfuscation in Ghidra" width="1000">
</div>

---

## Open-Source Benchmark Matrix

| Capability | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` | Stock Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **Control Flow Deflattening** | **YES — OLLVM + Tigress (Unicorn + Keystone)** | YES — OLLVM microcode | Partial — detection rules only | NO |
| **MBA Simplification** | **YES — 96 rules (6 packs) + Deep Fixpoint + Z3 Proof** | YES — 200+ microcode rules | NO | NO |
| **Opaque Predicates** | **YES — Z3 BitVec SAT + Number Theory / Int Fallback** | YES — Microcode rules | Partial — single scripts | NO |
| **Bogus Control Flow (BCF)** | **YES — Automated fake branch stripping** | YES | NO | NO |
| **Dead Code Elimination** | **YES — BFS reachability + NOP patch (`x86_64`/`ARM64`/`ARM32`)** | YES — Hex-Rays optimizer | NO | Partial IR |
| **String Decryption** | **YES — XOR, multi-byte/index XOR, RC4, ROT-N, Table** | Partial — custom hooks | YES — `FLOSS` / family scripts | NO |
| **VM Devirtualization** | **YES — Tigress VM dispatcher, handler classify & trace** | NO | Partial — manual scripts | NO |
| **Multi-Pass Pipeline** | **YES — 7-pass auto-chaining fixpoint orchestrator** | YES | NO | NO |
| **Standalone CLI & REPL** | **YES — `simplify`, `opaque`, `rules`, `batch`, `interactive`, `pipeline`** | NO — coupled to IDA | YES — `capa` triage CLI | NO |
| **Free & Open Source** | **YES — Apache 2.0 ($0)** | NO — IDA + Hex-Rays ($2,700+) | YES — Apache 2.0 / MIT | YES — Apache 2.0 |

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

<div class="p5-diagram">
  <img src="assets/recordings/deep_mba.svg" alt="Deep MBA Simplification Terminal Recording" width="820">
</div>

### 2. Opaque Predicate Classification

```console
$ PYTHONPATH=python python -m d810g_engine cli opaque "x == x"
  -> ALWAYS TRUE  -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "(x & 1) == 2" --bits 64
  -> ALWAYS FALSE -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "x > 5"
  -> DYNAMIC      -- real condition, keep as-is
```

<div class="p5-diagram">
  <img src="assets/recordings/opaque.svg" alt="Opaque Predicate Classification Terminal Recording" width="820">
</div>

### 3. Automated Verification Suite (`398` Tests)

<div class="p5-diagram">
  <img src="assets/recordings/tests.svg" alt="D810G Automated Pytest Suite Recording" width="820">
</div>

---

## Hybrid Architecture & 7-Pass Fixpoint Pipeline

<div class="p5-diagram">
  <img src="assets/architecture.svg" alt="D810G Hybrid Ghidra + Python Z3 Engine Architecture">
</div>

### 7-Pass Deobfuscation Pipeline (`deflat_ollvm -> deflat_tigress -> bcf -> opaque -> mba -> dce -> strings`)

<div class="p5-diagram">
  <img src="assets/pipeline.svg" alt="D810G 7-Pass Deobfuscation Fixpoint Pipeline">
</div>

### MBA Simplification & Z3 Equivalence Proof Flow

<div class="p5-diagram">
  <img src="assets/mba-flow.svg" alt="MBA Simplification and Z3 Formal Equivalence Flow">
</div>

---

## Get Started in 60 Seconds {#quickstart}

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Standalone CLI commands (zero Ghidra dependency)
PYTHONPATH=python python -m d810g_engine cli simplify "(x | y) - (x & y)"
PYTHONPATH=python python -m d810g_engine cli rules --verify
PYTHONPATH=python python -m d810g_engine cli interactive

# Run all 8 interactive module demos
PYTHONPATH=python python demo/demo_all.py
```

---

## Deep-Dive Module Documentation

<div class="p5-grid">
  <a class="p5-entry" href="modules/deflattening">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">Control Flow Deflattening</div></div>
      <div class="p5-entry-body">OLLVM switch state-machine &amp; Tigress indirect-jump / if-chain recovery powered by Unicorn emulation and Keystone binary patching.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/deflattening</span><span class="p5-hl">Unicorn + Keystone</span></div>
  </a>

  <a class="p5-entry" href="modules/mba">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">MBA Simplification (96 Rules)</div></div>
      <div class="p5-entry-body">6 modular rule packs (<code>basic</code>, <code>hackers_delight</code>, <code>ollvm</code>, <code>constant_folding</code>, <code>advanced</code>, <code>chains</code>) with Z3 BitVec equivalence proofs.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/mba</span><span class="p5-hl">Z3 SMT Verified</span></div>
  </a>

  <a class="p5-entry" href="modules/opaque">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">Opaque Predicates &amp; BCF</div></div>
      <div class="p5-entry-body">Bitvector SAT checks + advanced integer/number-theory invariants + automated bogus control-flow branch stripping.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/opaque</span><span class="p5-hl">BitVec + Int SAT</span></div>
  </a>

  <a class="p5-entry" href="modules/strings">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">String Decryption</div></div>
      <div class="p5-entry-body">Automated single/multi-byte/index XOR, RC4 key search, ROT-N, and custom lookup-table payload recovery.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/strings</span><span class="p5-hl">XOR · RC4 · Table</span></div>
  </a>

  <a class="p5-entry" href="modules/virtualization">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">VM Devirtualization</div></div>
      <div class="p5-entry-body">Tigress VM bytecode dispatcher detection, handler semantic classification, and execution trace lifting.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/virtualization</span><span class="p5-hl">Tigress VM</span></div>
  </a>

  <a class="p5-entry" href="modules/pipeline">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">7-Pass Fixpoint Pipeline</div></div>
      <div class="p5-entry-body">Chained multi-pass CFG and expression state mutation iterating automatically until zero new binary patches remain.</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/pipeline</span><span class="p5-hl">Auto-Fixpoint</span></div>
  </a>

  <a class="p5-entry" href="tutorial">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">Step-by-Step Tutorial</div></div>
      <div class="p5-entry-body">Hands-on operational walkthrough from standalone Z3 CLI &amp; interactive REPL to Ghidra 11.x Extension &amp; <code>analyzeHeadless</code>.</div>
    </div>
    <div class="p5-entry-foot"><span>./tutorial</span><span class="p5-hl">CLI -&gt; Ghidra 11.x</span></div>
  </a>
</div>

---

## Related Security & RE Ecosystem

<div class="p5-grid">
  <a class="p5-entry" href="https://overkazaf.github.io/unpack/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">~/unpack</div></div>
      <div class="p5-entry-body">Commercial-grade Android APK unpacker: 30 packers + 8 frameworks, Memory / Frida / eBPF engines, 10-step adversarial DEX repair &amp; Web Studio.</div>
    </div>
    <div class="p5-entry-foot"><span>overkazaf/unpack</span><span class="p5-hl">Android RE</span></div>
  </a>

  <a class="p5-entry" href="https://overkazaf.github.io/qwen4-distill-frida17/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">~/qwen4-distill-frida17</div></div>
      <div class="p5-entry-body">Distilling <code>.so</code> static ABI contract analysis + Frida 17 dynamic observability from GLM-5.4 (754B) into Qwen4-35B-A3B on Colab L4 &amp; M5.</div>
    </div>
    <div class="p5-entry-foot"><span>overkazaf/qwen4-distill-frida17</span><span class="p5-hl">AI + Binary</span></div>
  </a>

  <a class="p5-entry" href="https://overkazaf.github.io/Ponce4Ghidra/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">*4Ghidra Security Suite</div></div>
      <div class="p5-entry-body">Symbolic taint &amp; solver suite for Ghidra: Ponce4Ghidra, Structor4Ghidra, VulnHunter4Ghidra, and FuzzGen4Ghidra.</div>
    </div>
    <div class="p5-entry-foot"><span>~/arsenal · ~/blogs</span><span class="p5-hl">Ghidra Suite</span></div>
  </a>
</div>
