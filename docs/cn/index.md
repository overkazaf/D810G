---
layout: default
title: D810G — 面向 Ghidra 11.x 与独立 CLI 的工业级二进制反混淆框架
---

<div class="p5-terminal">
  <div class="p5-term-bar">
    <span class="p5-dot"></span><span class="p5-dot"></span><span class="p5-dot"></span>
    <span class="p5-term-title">+5@research: ~/D810G — zsh (Ghidra 11.x + Z3/Unicorn CLI)</span>
    <span class="p5-term-status">[398 项测试通过 · 96 条 Z3 规则]</span>
  </div>
  <div class="p5-term-body">
    <div class="p5-line"><span class="p5-prompt">+5@research</span>:<span class="p5-path">~/D810G</span>$ <span class="p5-cmd">d810g --about --lang zh</span></div>
    <h1>D810G // Ghidra 11.x 与独立 Z3 二进制反混淆引擎</h1>
    <div class="p5-line p5-out">将 IDA Pro D-810 级别的控制流重构与代数化简能力 —— 外加 Tigress 虚拟机反虚拟化（VM Devirtualization）与免 Ghidra 独立 Z3 命令行引擎 —— 完整带入开源 Ghidra 11.x 逆向生态。</div>
    <div class="p5-line" style="margin-top:10px;"><span class="p5-prompt">+5@research</span>:<span class="p5-path">~/D810G</span>$ <span class="p5-cmd">PYTHONPATH=python python -m d810g_engine cli pipeline --target libollvm_vmp.so --arch arm64 --verify-z3</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 1/7]</span> deflat_ollvm    :: Unicorn 模拟 + Keystone 重建 14 个 OLLVM 状态机基本块</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 2/7]</span> deflat_tigress  :: 还原 6 处 Tigress 间接跳转分发器 -&gt; 直接控制流边</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 3/7]</span> bcf             :: 自动剥离 19 条虚假控制流（BCF）伪分支</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 4/7]</span> opaque          :: 消除 23 个不透明谓词 <span class="p5-path">[Z3 BitVec64 UNSAT 形式化证明]</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 5/7]</span> mba             :: 基于 6 大规则集 96 条规则化简 41 处嵌套 MBA <span class="p5-path">[fixpoint=3, Z3 EQUIV]</span></div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 6/7]</span> dce             :: BFS 可达性清理 312 字节死代码 -&gt; ARM64 NOP (<code>0xd503201f</code>)</div>
    <div class="p5-line p5-out"><span class="p5-hl">[pass 7/7]</span> strings         :: 自动解密 28 处 XOR / RC4 / ROT-N / 替换表加密字符串</div>
    <div class="p5-line"><span class="p5-hl">[fixpoint]</span> 2 轮全局收敛 · 0 未验证改写 · 可直接导入 Ghidra 11.x / analyzeHeadless <span class="p5-cursor"></span></div>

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
      <a class="p5-btn" href="modules/pipeline">./7趟不动点管线</a>
      <a class="p5-btn" href="modules/mba">./MBA-96规则</a>
      <a class="p5-btn" href="tutorial">./实战教程</a>
      <a class="p5-btn" href="../">[English]</a>
      <a class="p5-btn" href="https://github.com/overkazaf/D810G" target="_blank" rel="noopener">git clone D810G</a>
    </div>
  </div>
</div>

<div class="p5-metrics">
  <div class="p5-metric">
    <div class="p5-metric-val">398</div>
    <div class="p5-metric-label">单元与二进制集成测试</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">96</div>
    <div class="p5-metric-label">Z3 等价验证 MBA 规则</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">7-Pass</div>
    <div class="p5-metric-label">自动不动点反混淆管线</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">3 Arch</div>
    <div class="p5-metric-label">x86_64 · ARM64 · ARM32</div>
  </div>
  <div class="p5-metric">
    <div class="p5-metric-val">$0</div>
    <div class="p5-metric-label">Apache-2.0 完全开源</div>
  </div>
</div>

<div class="p5-insight">
  <div class="p5-insight-head">
    <span class="p5-insight-tag">[启发时刻]</span>
    <span class="p5-insight-title">为什么单趟模式匹配在复合 OLLVM + Tigress 样本面前必然失效？</span>
  </div>
  <p>高强度商业混淆器会将控制流平坦化（CFF）状态机更新表达式套入多层混合布尔算术（MBA），并在分发块前织入数论不透明谓词：不先折叠嵌套 MBA 就无法求解真实后继状态，不经 Z3 证明不可达就无法安全抹除伪分支。D810G 将 <strong>7 个正交还原阶段编排为多轮不动点（Fixpoint）闭环</strong>，并对每一步代数重写强制执行 <strong>Z3 BitVec 位向量等价性证明</strong>。</p>
</div>

<div class="p5-diagram">
  <img src="../assets/mockups/ghidra_comparison.svg" alt="D810G 在 Ghidra 中的反混淆前后对比" width="1000">
</div>

---

## 开源生态横向对标

| 能力维度 | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` | 原生 Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **控制流平坦化还原 (CFF)** | **支持 — OLLVM + Tigress (Unicorn + Keystone)** | 支持 — OLLVM Microcode | 仅规则识别，无改写 | 不支持 |
| **MBA 混合布尔算术化简** | **支持 — 96 条规则（6 大规则集）+ 深度不动点 + Z3 证明** | 支持 — 200+ 条 Microcode 规则 | 不支持 | 不支持 |
| **不透明谓词消除** | **支持 — Z3 位向量 SAT + 数论/整数算术不变量回退** | 支持 — Microcode 规则 | 特征检测 / 单样本脚本 | 不支持 |
| **虚假控制流移除 (BCF)** | **支持 — 自动识别并剥离伪分支** | 支持 | 不支持 | 不支持 |
| **死代码消除 (DCE)** | **支持 — BFS 可达性分析 + 原生 NOP 填充 (`x86_64`/`ARM64`/`ARM32`)** | 支持 — Hex-Rays 优化器 | 不支持 | 局部 IR 清理 |
| **字符串自动解密** | **支持 — 单/多字节/索引 XOR、RC4、ROT-N、替换表** | 需写自定义钩子 | 支持 — `FLOSS` / 家族脚本 | 不支持 |
| **VM 虚拟机反虚拟化** | **支持 — Tigress VM 分发器检测、Handler 分类与字节码追踪** | 不支持 | 手工研究脚本 | 不支持 |
| **多趟自动编排流水线** | **支持 — 7 趟自动链式不动点（Fixpoint）迭代** | 支持 | 不支持 | 不支持 |
| **独立 CLI 与交互式 REPL** | **支持 — `simplify`、`opaque`、`rules`、`batch`、`interactive`、`pipeline`** | 强耦合 IDA | 支持 — `capa` 静态画像 CLI | 不支持 |
| **免费且完全开源** | **支持 — Apache 2.0 ($0)** | 需商业 IDA + Hex-Rays ($2,700+) | 支持 — Apache 2.0 / MIT | 支持 — Apache 2.0 |

---

## 快速演示（无需安装 Ghidra）

### 1. 多轮深度 MBA 表达式化简（`--deep`）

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
  <img src="../assets/recordings/deep_mba.svg" alt="深度 MBA 化简终端实录" width="820">
</div>

### 2. 不透明谓词分类判定

```console
$ PYTHONPATH=python python -m d810g_engine cli opaque "x == x"
  -> ALWAYS TRUE  -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "(x & 1) == 2" --bits 64
  -> ALWAYS FALSE -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "x > 5"
  -> DYNAMIC      -- real condition, keep as-is
```

<div class="p5-diagram">
  <img src="../assets/recordings/opaque.svg" alt="不透明谓词检测终端实录" width="820">
</div>

### 3. 自动化测试验证套件（`398` 项测试）

<div class="p5-diagram">
  <img src="../assets/recordings/tests.svg" alt="D810G 自动化测试终端实录" width="820">
</div>

---

## 双层架构与 7 趟不动点反混淆流水线

<div class="p5-diagram">
  <img src="../assets/architecture.svg" alt="D810G Ghidra + Python Z3 双层引擎架构">
</div>

### 7 趟反混淆流水线（`deflat_ollvm -> deflat_tigress -> bcf -> opaque -> mba -> dce -> strings`）

<div class="p5-diagram">
  <img src="../assets/pipeline.svg" alt="D810G 7 趟不动点反混淆流水线">
</div>

### MBA 表达式化简与 Z3 形式化验证流程

<div class="p5-diagram">
  <img src="../assets/mba-flow.svg" alt="MBA 表达式化简与 Z3 形式化验证流程">
</div>

---

## 60 秒快速上手 {#quickstart}

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 独立 CLI 核心命令（无需启动 Ghidra）
PYTHONPATH=python python -m d810g_engine cli simplify "(x | y) - (x & y)"
PYTHONPATH=python python -m d810g_engine cli rules --verify
PYTHONPATH=python python -m d810g_engine cli interactive

# 一键运行内置 8 大模块交互演示
PYTHONPATH=python python demo/demo_all.py
```

---

## 模块技术详解

<div class="p5-grid">
  <a class="p5-entry" href="modules/deflattening">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">控制流平坦化还原</div></div>
      <div class="p5-entry-body">基于 Unicorn 模拟执行与 Keystone 原生修补，精准还原 OLLVM switch 状态机及 Tigress 间接跳转/if 链平坦化。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/deflattening</span><span class="p5-hl">Unicorn + Keystone</span></div>
  </a>

  <a class="p5-entry" href="modules/mba">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">MBA 表达式化简（96 规则）</div></div>
      <div class="p5-entry-body">涵盖 <code>basic</code>、<code>hackers_delight</code>、<code>ollvm</code>、<code>constant_folding</code>、<code>advanced</code>、<code>chains</code> 六大规则集与 Z3 等价性证明。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/mba</span><span class="p5-hl">Z3 SMT 证明</span></div>
  </a>

  <a class="p5-entry" href="modules/opaque">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">不透明谓词与虚假控制流</div></div>
      <div class="p5-entry-body">融合 Z3 位向量可满足性判定、高级整数算术/数论不变量回退与 BCF 伪分支自动剥离。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/opaque</span><span class="p5-hl">BitVec + Int SAT</span></div>
  </a>

  <a class="p5-entry" href="modules/strings">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">字符串自动解密</div></div>
      <div class="p5-entry-body">支持单字节/多字节/带索引 XOR、RC4 密钥自动搜索、ROT-N 与自定义替换表加密载荷恢复。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/strings</span><span class="p5-hl">XOR · RC4 · Table</span></div>
  </a>

  <a class="p5-entry" href="modules/virtualization">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">VM 虚拟机反虚拟化</div></div>
      <div class="p5-entry-body">Tigress VM 字节码分发器自动识别、Handler 语义分类与虚拟机执行轨迹提升还原。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/virtualization</span><span class="p5-hl">Tigress VM</span></div>
  </a>

  <a class="p5-entry" href="modules/pipeline">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">7 趟不动点管线</div></div>
      <div class="p5-entry-body">多趟 CFG 与代数表达式状态协同演进，自动循环迭代直至二进制补丁集合收敛为零。</div>
    </div>
    <div class="p5-entry-foot"><span>./modules/pipeline</span><span class="p5-hl">Auto-Fixpoint</span></div>
  </a>

  <a class="p5-entry" href="tutorial">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">实战上手教程</div></div>
      <div class="p5-entry-body">从免安装独立 CLI 与交互式规则编辑器，到 Ghidra 11.x GUI 插件与 <code>analyzeHeadless</code> 批量管线完整指南。</div>
    </div>
    <div class="p5-entry-foot"><span>./tutorial</span><span class="p5-hl">CLI -&gt; Ghidra 11.x</span></div>
  </a>
</div>

---

## 相关逆向与安全 AI 生态

<div class="p5-grid">
  <a class="p5-entry" href="https://overkazaf.github.io/unpack/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">~/unpack</div></div>
      <div class="p5-entry-body">商业级 Android APK 查壳（30 家壳 + 8 框架消歧）、Memory / Frida / eBPF 三引擎自动脱壳、10 步对抗级 DEX 修复与 Web Studio。</div>
    </div>
    <div class="p5-entry-foot"><span>overkazaf/unpack</span><span class="p5-hl">Android RE</span></div>
  </a>

  <a class="p5-entry" href="https://overkazaf.github.io/qwen4-distill-frida17/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">~/qwen4-distill-frida17</div></div>
      <div class="p5-entry-body">将 <code>GLM-5.4</code> (754B) 的 <code>.so</code> 静态 ABI 契约分析 + Frida 17 动态只读探针蒸馏至本地 <code>Qwen4-35B-A3B</code>（Colab L4 + M5）。</div>
    </div>
    <div class="p5-entry-foot"><span>overkazaf/qwen4-distill-frida17</span><span class="p5-hl">AI + Binary</span></div>
  </a>

  <a class="p5-entry" href="https://overkazaf.github.io/Ponce4Ghidra/">
    <div>
      <div class="p5-entry-head"><div class="p5-entry-title">*4Ghidra 安全插件矩阵</div></div>
      <div class="p5-entry-body">面向 Ghidra 的符号污点执行、结构体自动恢复、漏洞狩猎与 Fuzz 驱动生成套件（Ponce / Structor / VulnHunter / FuzzGen）。</div>
    </div>
    <div class="p5-entry-foot"><span>~/arsenal · ~/blogs</span><span class="p5-hl">Ghidra Suite</span></div>
  </a>
</div>
