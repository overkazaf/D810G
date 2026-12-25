---
layout: default
title: D810G — 面向 Ghidra 11.x 与独立 CLI 的工业级二进制反混淆框架
---

[English](../) | **简体中文** · [GitHub 仓库](https://github.com/overkazaf/D810G)

# D810G

**面向 Ghidra 11.x 与独立 Z3/Unicorn CLI 的工业级开源二进制反混淆框架。**

![Tests](https://img.shields.io/badge/Tests-398_Passing-10b981?style=flat-square)
![MBA Rules](https://img.shields.io/badge/MBA_Rules-96_Z3_Verified-22d3ee?style=flat-square)
![Ghidra](https://img.shields.io/badge/Ghidra-11.x_Plugin_%2B_Analyzer-bf360c?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square)
![Arch](https://img.shields.io/badge/Arch-x86__64_%7C_ARM64_%7C_ARM32-f59e0b?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-8b5cf6?style=flat-square)

D810G 将 IDA Pro D-810 级别的控制流重构与代数化简能力——外加 **Tigress 虚拟机反虚拟化（VM Devirtualization）** 与 **免 Ghidra 独立命令行引擎**——完整带入开源 Ghidra 逆向生态。

<p align="center">
  <img src="../assets/mockups/ghidra_comparison.svg" alt="D810G 在 Ghidra 中的反混淆前后对比" width="1000">
</p>

---

## 开源生态横向对标

| 能力维度 | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` | 原生 Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **控制流平坦化还原 (CFF)** | ✅ **OLLVM + Tigress (Unicorn + Keystone)** | ✅ OLLVM Microcode 还原 | ⚠️ 仅规则识别，无改写 | ❌ |
| **MBA 混合布尔算术化简** | ✅ **96 条规则（6 大规则集）+ 深度不动点 + Z3 证明** | ✅ 200+ 条 Microcode 规则 | ❌ | ❌ |
| **不透明谓词消除** | ✅ **Z3 位向量 SAT + 数论/整数算术不变量回退** | ✅ Microcode 规则 | ⚠️ 特征检测 / 单样本脚本 | ❌ |
| **虚假控制流移除 (BCF)** | ✅ **自动识别并剥离伪分支** | ✅ | ❌ | ❌ |
| **死代码消除 (DCE)** | ✅ **BFS 可达性分析 + 原生 NOP 填充 (`x86_64`/`ARM64`/`ARM32`)** | ✅ Hex-Rays 优化器 | ❌ | ⚠️ 局部 IR 清理 |
| **字符串自动解密** | ✅ **单/多字节/索引 XOR、RC4、ROT-N、替换表** | ⚠️ 需写自定义钩子 | ✅ `FLOSS` / 家族定制脚本 | ❌ |
| **VM 虚拟机反虚拟化** | ✅ **Tigress VM 分发器检测、Handler 分类与字节码追踪** | ❌ | ⚠️ 手工研究脚本 | ❌ |
| **多趟自动编排流水线** | ✅ **7 趟自动链式不动点（Fixpoint）迭代** | ✅ | ❌ | ❌ |
| **独立 CLI 与交互式 REPL** | ✅ **`simplify`、`opaque`、`rules`、`batch`、`interactive`、`pipeline`** | ❌ 强耦合 IDA | ✅ `capa` 静态画像 CLI | ❌ |
| **免费且完全开源** | ✅ **Apache 2.0 ($0)** | ❌ 需商业 IDA + Hex-Rays ($2,700+) | ✅ Apache 2.0 / MIT | ✅ Apache 2.0 |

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

<p align="center">
  <img src="../assets/recordings/deep_mba.svg" alt="深度 MBA 化简演示" width="820">
</p>

### 2. 不透明谓词分类判定

```console
$ PYTHONPATH=python python -m d810g_engine cli opaque "x == x"
  -> ALWAYS TRUE  -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "(x & 1) == 2" --bits 64
  -> ALWAYS FALSE -- opaque, can be eliminated

$ PYTHONPATH=python python -m d810g_engine cli opaque "x > 5"
  -> DYNAMIC      -- real condition, keep as-is
```

<p align="center">
  <img src="../assets/recordings/opaque.svg" alt="不透明谓词检测演示" width="820">
</p>

---

## 双层架构与 7 趟不动点反混淆流水线

![Architecture](../assets/architecture.svg)

### 7 趟反混淆流水线（`deflat_ollvm → deflat_tigress → bcf → opaque → mba → dce → strings`）

![Pipeline](../assets/pipeline.svg)

### MBA 表达式化简与 Z3 形式化验证流程

![MBA Flow](../assets/mba-flow.svg)

---

## 60 秒快速上手

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 独立 CLI 核心命令
PYTHONPATH=python python -m d810g_engine cli simplify "(x | y) - (x & y)"
PYTHONPATH=python python -m d810g_engine cli rules --verify
PYTHONPATH=python python -m d810g_engine cli interactive

# 一键运行内置 8 大模块交互演示
PYTHONPATH=python python demo/demo_all.py
```

---

## 模块技术详解

- **[控制流平坦化还原](modules/deflattening)** — 基于 Unicorn 模拟执行与 Keystone 修补的 OLLVM 状态机及 Tigress 间接跳转/if 链还原
- **[MBA 表达式化简](modules/mba)** — 6 大规则集共 96 条规则（`basic`、`hackers_delight`、`ollvm`、`constant_folding`、`advanced`、`chains`）与 Z3 等价性证明
- **[不透明谓词与虚假控制流](modules/opaque)** — Z3 位向量可满足性 + 高级整数算术/数论不变量 + 虚假分支剥离
- **[字符串自动解密](modules/strings)** — 单字节/多字节/带索引 XOR、RC4 密钥搜索、ROT-N 与自定义替换表解密
- **[VM 虚拟机反虚拟化](modules/virtualization)** — Tigress VM 分发器识别、Handler 语义分类与字节码执行追踪还原
- **[7 趟不动点管线](modules/pipeline)** — 多趟 CFG 状态演进，自动迭代至零新补丁收敛
- **[实战上手教程](tutorial)** — 从独立 CLI 到 Ghidra 11.x 插件与 `analyzeHeadless` 批量分析完整指南

---

## 核心工程指标

- **398** 项自动化单元与二进制集成测试（GitHub Actions Python 3.11 / 3.12 / 3.13 + Ghidra 11.3 JDK 17 构建）
- **96** 条经 Z3 验证的 MBA 化简规则（分布于 **6** 个模块化 JSON 规则文件）
- **7** 个链式反混淆阶段，支持自动不动点（Fixpoint）收敛
- **8** 个开箱即用的交互式演示脚本（`demo/demo_*.py`）
- **3** 大二进制修补目标架构（`x86_64`、`ARM64`、`ARM32`）

---

## 相关逆向与安全 AI 生态

- **[unpack](https://github.com/overkazaf/unpack)** — Android APK 查壳（30 家厂商）、Memory / Frida / eBPF 三引擎自动脱壳、10 步 DEX 修复与 Web Studio 工作台
- **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** — 将 `GLM-5.4` (754B) 的 `.so` 静态契约分析 + Frida 17 动态探针能力蒸馏至本地 `Qwen4-35B-A3B`
- **[cap](https://github.com/overkazaf/cap)** · **[re-agent](https://github.com/overkazaf/re-agent)** · **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** · **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** · **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** · **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)**
