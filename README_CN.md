<div align="center">

# D810G

**面向 Ghidra 11.x 与独立 CLI 的工业级二进制反混淆框架**

*控制流平坦化还原 · 96 条 Z3 形式化验证 MBA 规则 · 不透明谓词与虚假控制流消除 · 字符串解密 · Tigress VM 反虚拟化*

**[English](./README.md) | [简体中文](./README_CN.md)** · **[🌐 Live Documentation & Showcase](https://overkazaf.github.io/D810G/)**

[![Stars](https://img.shields.io/github/stars/overkazaf/D810G?style=flat-square&color=22d3ee)](https://github.com/overkazaf/D810G/stargazers)
[![Live Docs](https://img.shields.io/badge/Docs-GitHub_Pages-22d3ee?style=flat-square&logo=github)](https://overkazaf.github.io/D810G/cn/)
[![Ghidra](https://img.shields.io/badge/Ghidra-11.x_Plugin_%2B_Analyzer-bf360c?style=flat-square)](https://github.com/NationalSecurityAgency/ghidra)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![MBA Rules](https://img.shields.io/badge/MBA_Rules-96_Z3_Verified-38bdf8?style=flat-square)](#mba-规则集)
[![Tests](https://img.shields.io/badge/Tests-398_Passing-10b981?style=flat-square)](#从源码构建与测试)
[![Arch](https://img.shields.io/badge/Arch-x86__64_%7C_ARM64_%7C_ARM32-f59e0b?style=flat-square)](#目标架构支持)
[![License](https://img.shields.io/badge/License-Apache_2.0-8b5cf6?style=flat-square)](./LICENSE)

<br>

<img src="docs/assets/mockups/ghidra_comparison.svg" alt="D810G 在 Ghidra 中的反混淆前后对比" width="96%">

</div>

---

## 项目简介

**D810G** 将 [IDA Pro D-810](https://gitlab.com/eshard/d810) 级别的控制流重构与代数化简能力——外加 **Tigress 虚拟机反虚拟化（VM Devirtualization）** 与 **免 Ghidra 独立命令行引擎**——全面带入开源 Ghidra 逆向工程生态。

现代编译器级混淆器（**OLLVM**、**Hikari**、**Armariris**、**Tigress**）通常叠加控制流平坦化（CFF）、混合布尔算术（MBA）表达式、不透明谓词、虚假控制流（BCF）、加密字符串与自定义字节码虚拟机（VM），令静态反编译器彻底失效。D810G 采用 **Java + Python 双层协同架构** 系统性击破上述保护：

- **Ghidra Java 扩展层（`src/main/java/d810g/`）**：提供右键交互式反混淆（`D810GPlugin`）、导入时一键自动扫描还原（`D810GAnalyzer`）、无头批量处理脚本（`headless_deobfuscate.py`）、P-code 基本块图提取与事务级安全二进制打补丁（`PatchManager`）。
- **Python 深度分析引擎（`python/d810g_engine/`）**：通过 stdio JSON-RPC 与 Ghidra 通信（亦可脱离 Ghidra 独立 CLI 运行），统一调度 **Z3** 形式化等价证明、**Unicorn** 指令集模拟执行、**Capstone** 反汇编与 **Keystone** 多架构汇编，在 **7 趟不动点（Fixpoint）流水线** 中自动收敛还原。

---

## 开源生态横向对标

D810G 与二进制能力画像工具（Mandiant `capa`、`OALabs` 分析脚本）形成「先画像定位、后主动重构」的互补闭环，同时在无需昂贵商业 IDA + Hex-Rays 授权的前提下，为 Ghidra 补齐了工业级多趟反混淆能力：

| 对比维度 | **D810G** | IDA `D-810` / `D-810-ng` | Mandiant `capa` / `OALabs` 工具集 | 原生 Ghidra 11.x |
| :--- | :--- | :--- | :--- | :--- |
| **核心定位** | **主动多趟反混淆重构与多架构二进制修补** | IDA Microcode 层 MBA 与控制流反混淆 | 二进制行为能力识别（`capa`）与家族针对性提取（`OALabs`） | 通用开源反编译器与反汇编平台 |
| **宿主平台与授权成本** | **Ghidra 11.x + 独立 CLI（100% 免费开源，Apache 2.0）** | 强依赖商业版 IDA Pro + Hex-Rays（$2,700+） | 独立 CLI / IDA & Ghidra 辅助脚本（免费开源） | Ghidra 11.x（免费开源，Apache 2.0） |
| **控制流平坦化还原 (CFF)** | **OLLVM 状态机 + Tigress 间接跳转表与 if 链（Unicorn 模拟 + Keystone 修补）** | 基于 Microcode 的 OLLVM 平坦化还原 | 仅规则识别（如 `capa` 标记存在平坦化特征，不改写二进制） | 需人工手写脚本分析 |
| **MBA 混合布尔算术化简** | **6 大规则包共 96 条规则 + 自底向上多轮不动点 + Z3 实时位宽等价证明** | 200+ 条 Hex-Rays Microcode 模式匹配规则 | 非目标场景 | 仅基础常量折叠 |
| **不透明谓词与虚假控制流** | **Z3 位向量 SAT + 整数算术/数论不变量回退 + 虚假分支自动剥离** | Microcode 不透明谓词规则消除 | 特征检测或单样本辅助脚本 | 伪分支直接污染反编译伪代码 |
| **死代码消除 (DCE)** | **CFG 广度优先（BFS）可达性分析 + 原生指令集 NOP 填充（`x86_64`/`ARM64`/`ARM32`）** | 依赖 Hex-Rays Microcode 优化阶段 | 非目标场景 | 仅局部 IR 死代码清理 |
| **字符串自动解密** | **单字节/多字节/索引 XOR、RC4 密钥搜索、ROT-N 与自定义替换表** | 需额外编写自定义钩子 | `FLOSS` / 家族定制解密脚本 | 需逐样本手写脚本 |
| **VM 虚拟机反虚拟化** | **Tigress VM 分发器检测、Handler 语义分类、字节码追踪与伪代码还原** | 不支持 | 仅特定样本手工研究脚本 | 不支持 |
| **无 GUI 独立 CLI 与 REPL** | **内置 `simplify`、`opaque`、`rules --verify`、`batch`、`interactive`、`pipeline`** | 强耦合 IDA SDK 环境 | `capa` CLI（静态识别，无重写能力） | 仅 `analyzeHeadless` |

---

## 系统架构与 7 趟不动点反混淆流水线

```mermaid
flowchart LR
    subgraph Host["Ghidra 11.x (Java 17) 或独立终端用户"]
        UI["D810GPlugin 插件<br/>右键交互式反混淆"]
        ANA["D810GAnalyzer<br/>导入时自动分析器"]
        HDL["无头批处理脚本<br/>analyzeHeadless"]
        CLI["独立 CLI 与交互式 REPL<br/>python -m d810g_engine cli"]
    end

    subgraph IPC["跨语言桥接层"]
        PM["PcodeUtils 与<br/>PatchManager"]
        RPC["JSON-RPC 服务端<br/>(stdio Content-Length)"]
    end

    subgraph Pipeline["d810g_engine · 7 趟不动点流水线 (Python 3.11+)"]
        direction LR
        P1["1. deflat_ollvm<br/>Unicorn 状态机追踪"] --> P2["2. deflat_tigress<br/>跳转表与 If 链还原"]
        P2 --> P3["3. bcf<br/>虚假控制流剥离"]
        P3 --> P4["4. opaque<br/>Z3 位向量与数论谓词"]
        P4 --> P5["5. mba<br/>96 规则多轮 Z3 化简"]
        P5 --> P6["6. dce<br/>BFS 可达性 + NOP 填充"]
        P6 --> P7["7. strings<br/>XOR / RC4 / ROT-N 解密"]
        P7 -. "产生新补丁 > 0<br/>(循环迭代至不动点)" .-> P1
    end

    subgraph VM["独立 VM 深度分析"]
        VMA["Tigress VM 分析器<br/>分发器识别 + Handler 分类 + 字节码追踪"]
    end

    UI & ANA & HDL --> PM <--> RPC --> Pipeline
    RPC --> VMA
    CLI --> Pipeline
    CLI --> VMA
```

<details>
<summary><b>展开查看详细架构图与流水线矢量图 (SVG)</b></summary>

<br>

![Architecture](docs/assets/architecture.svg)

![Pipeline](docs/assets/pipeline.svg)

</details>

---

## 核心功能矩阵

| 模块 | 核心技术亮点 | 底层技术栈 |
| :--- | :--- | :--- |
| **控制流平坦化还原 (CFF)** | 自动识别 OLLVM 状态变量分发器及 Tigress 间接跳转表 / 顺序 if 链，还原真实基本块后继边并生成补丁 | Unicorn + Keystone + Capstone |
| **MBA 表达式深度化简** | 6 大规则集共 **96 条规则**；支持子表达式递归匹配、`--deep` 多轮不动点迭代及 8/16/32/64 位 Z3 等价性证明 | AST 匹配器 + Z3 Solver |
| **不透明谓词消除** | 结合 Z3 位向量可满足性（SAT）与整数算术/数论不变量模型，精准判定 `ALWAYS_TRUE`、`ALWAYS_FALSE` 与 `DYNAMIC` | Z3 BitVec + 整数算术回退 |
| **虚假控制流移除 (BCF)** | 定位由不透明谓词保护的伪造条件跳转，剥离虚假分支并原地重写 CFG 基本块后继关系 | CFG 分析器 + Z3 |
| **死代码消除 (DCE)** | 在控制流重构后从函数入口执行 BFS 可达性遍历，对不可达孤立块按目标架构写入原生 NOP 指令 | CFG BFS + 多架构 NOP |
| **字符串自动解密** | 自动恢复单字节 XOR、多字节/带索引 XOR、RC4 密钥暴力搜索、ROT-N 与自定义查找替换表加密字符串 | 节区扫描器 + 多算法解密器 |
| **VM 虚拟机反虚拟化** | 自动定位 Tigress 虚拟化分发循环，分类算术/栈操作/跳转 Handler，模拟追踪字节码执行并生成可读伪代码 | Capstone + VM 字节码追踪器 |
| **7 趟不动点编排器** | 按最优顺序串联 `deflat_ollvm → deflat_tigress → bcf → opaque → mba → dce → strings`，动态演进图结构直至零补丁收敛 | `pipeline/orchestrator.py` |
| **交互式规则编辑器 REPL** | 终端实时测试规则（`test`）、多位宽 Z3 形式化验证（`verify`）、在线新增规则（`add`）并持久化保存（`save`） | `interactive.py` |
| **Ghidra 插件、分析器与无头模式** | 同时支持 GUI 右键菜单 + 结果面板、`Auto Analyze` 全自动后台扫描，以及 `analyzeHeadless` 批量后处理脚本 | Ghidra 11.x Extension API |

### 目标架构支持

| 指令集架构 | 控制流平坦化还原 | Keystone 二进制补丁生成 | 死代码原生 NOP 填充 |
| :--- | :---: | :---: | :---: |
| **`x86_64`** | ✅ | ✅ | ✅ |
| **`ARM64` (`AArch64`)** | ✅ | ✅ | ✅ |
| **`ARM32`** | ✅ | ✅ | ✅ |

---

## 安装与快速上手

### 方式一：独立 CLI 与规则引擎（无需安装 Ghidra）

```bash
git clone https://github.com/overkazaf/D810G.git
cd D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

#### 1. 单次与多轮深度（`--deep`）MBA 表达式化简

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
  <img src="docs/assets/recordings/mba.svg" alt="MBA 表达式化简演示" width="49%">
  <img src="docs/assets/recordings/deep_mba.svg" alt="多轮深度 MBA 化简演示" width="49%">
</p>

#### 2. 不透明谓词分类与判定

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
  <img src="docs/assets/recordings/opaque.svg" alt="不透明谓词检测演示" width="800">
</p>

#### 3. 交互式规则编辑器与 Z3 证明 REPL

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

#### 4. 独立 CLI 命令速查全表

```bash
PYTHONPATH=python python -m d810g_engine cli simplify "<expr>"                  # 单次 MBA 化简（默认附带 Z3 验证）
PYTHONPATH=python python -m d810g_engine cli simplify --deep "<expr>"           # 多轮迭代化简直至不动点收敛
PYTHONPATH=python python -m d810g_engine cli simplify --json "<expr>"           # 输出机器可读 JSON 结果
PYTHONPATH=python python -m d810g_engine cli opaque "<cond>" --bits 64          # 判定不透明谓词（支持 --unsigned）
PYTHONPATH=python python -m d810g_engine cli rules                              # 列出 6 个规则包中的全部 96 条规则
PYTHONPATH=python python -m d810g_engine cli rules --verify                     # 使用 Z3 对全部 96 条规则做形式化验证
PYTHONPATH=python python -m d810g_engine cli batch < exprs.txt                  # 从标准输入逐行批量化简表达式
PYTHONPATH=python python -m d810g_engine cli interactive                        # 启动交互式规则编辑与验证 REPL
PYTHONPATH=python python -m d810g_engine cli pipeline input.json                # 对基本块图 JSON 执行完整 7 趟流水线
PYTHONPATH=python python -m d810g_engine cli pipeline input.json --passes bcf opaque mba dce
```

---

### 方式二：一键体验内置 8 大模块交互演示脚本

```bash
# 一次性运行全部 8 个反混淆模块演示
PYTHONPATH=python python demo/demo_all.py

# 或按模块单独运行演示
PYTHONPATH=python python demo/demo_mba.py         # MBA 化简（7 个典型混淆式 + Z3 等价性证明表）
PYTHONPATH=python python demo/demo_deep_mba.py    # 多轮链式迭代深度化简推导过程
PYTHONPATH=python python demo/demo_opaque.py      # 不透明谓词识别（恒真 / 恒假 / 动态真实条件）
PYTHONPATH=python python demo/demo_bcf.py         # 3 层嵌套虚假控制流剥离与 ASCII 控制流对比图
PYTHONPATH=python python demo/demo_deflat.py      # OLLVM 控制流平坦化状态机自动还原
PYTHONPATH=python python demo/demo_strings.py     # 字符串解密（XOR / RC4 / 多字节 XOR / ROT-N）
PYTHONPATH=python python demo/demo_vm.py          # Tigress VM Handler 语义分类 + Fibonacci 字节码逆向还原
PYTHONPATH=python python demo/demo_pipeline.py    # 完整 7 趟反混淆流水线与不动点迭代收敛
```

---

### 方式三：Ghidra 11.x 扩展集成（GUI 插件、自动分析器与无头批处理）

```bash
# 1. 编译打包 Ghidra 11.x 扩展 ZIP（需 JDK 17+）
export GHIDRA_INSTALL_DIR=/path/to/ghidra_11.x
$GHIDRA_INSTALL_DIR/support/gradle/gradlew buildExtension

# 2. 在 Ghidra 中安装扩展：File > Install Extensions > Add extension（选择 dist/*.zip）
# 3. 在已安装的扩展目录内初始化 Python 虚拟环境：
cd <ghidra_extensions_dir>/D810G
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

- **交互式右键插件**：在反编译窗口或汇编列表中右键任意混淆函数 → **D810G > Deobfuscate Function**，在 **D810G Results** 面板实时查看各趟修补明细。
- **全自动 Analyzer**：打开 **Analysis > Auto Analyze**，勾选 **D810G Deobfuscation**，即可在导入二进制时自动扫描并还原可疑混淆函数。
- **无头模式（Headless）批量反混淆**：
  ```bash
  $GHIDRA_INSTALL_DIR/support/analyzeHeadless /path/to/project ProjectName \
      -import target_binary -postScript scripts/headless_deobfuscate.py
  ```

<details>
<summary><b>展开查看更多 Ghidra 插件工作流截图</b></summary>

<br>

**1. 反混淆前的 OLLVM 平坦化函数：**
<p align="center">
  <img src="docs/assets/mockups/ghidra_before.svg" alt="Ghidra 中的 OLLVM 混淆代码" width="800">
</p>

**2. 右键触发反混淆菜单（`D810G > Deobfuscate Function`）：**
<p align="center">
  <img src="docs/assets/mockups/ghidra_rightclick.svg" alt="D810G 右键菜单" width="800">
</p>

**3. 反混淆后的清晰控制流与 D810G 结果面板：**
<p align="center">
  <img src="docs/assets/mockups/ghidra_after.svg" alt="反混淆后的代码与 D810G 结果面板" width="800">
</p>

</details>

---

## MBA 规则集

D810G 在 `data/rules/` 目录下内置 **6 个模块化规则包、共 96 条经 Z3 验证的 MBA 化简规则**：

| 规则文件 | 规则数 | 覆盖范围与代数恒等式 |
| :--- | :---: | :--- |
| `mba_basic.json` | **7** | 基础线性 MBA 恒等式（如 `(x \| y) - (x & y) → x ^ y`、`(x & y) + (x \| y) → x + y`） |
| `mba_hackers_delight.json` | **16** | 《Hacker's Delight》经典位运算等价式（`abs`、`min`、`max`、无溢出均值、De Morgan 定律） |
| `mba_ollvm.json` | **10** | OLLVM / Hikari `-mllvm -sub` 标准指令替换混淆模式 |
| `mba_constant_folding.json` | **10** | 零元/幺元/幂等律与位掩码常量折叠 |
| `mba_advanced.json` | **28** | 多变量、高阶复合与深层嵌套多项式/位运算 MBA 模式 |
| `mba_chains.json` | **25** | 面向多轮迭代深度化简的链式中间重写规则 |

如需扩展自定义规则，只需在 `data/rules/` 下新增 JSON 规则文件，或在 `python -m d810g_engine cli interactive` 交互终端中在线验证并执行 `save`。

---

## 从源码构建与测试

GitHub Actions CI 持续在 **Ghidra 11.3 Java 17 扩展构建** 以及 **Python 3.11 / 3.12 / 3.13 矩阵（398 项自动化测试）** 上做全量验证：

```bash
pip install -r requirements-dev.txt
PYTHONPATH=python python -m pytest test/ -v
```

<p align="center">
  <img src="docs/assets/recordings/tests.svg" alt="D810G 398 项测试套件演示" width="800">
</p>

---

## 项目目录结构

```text
D810G/
├── src/main/java/d810g/         # Ghidra 11.x Java 扩展层 (JDK 17)
│   ├── D810GPlugin.java         # GUI 插件主入口
│   ├── D810GAnalyzer.java       # Ghidra 自动分析器集成
│   ├── actions/                 # 右键菜单动作 (DeobfuscateFunctionAction)
│   ├── core/                    # DeobfuscationOrchestrator, PatchManager, PcodeUtils
│   ├── engine/                  # Python 子进程生命周期管理与 stdio JSON-RPC 客户端
│   └── ui/                      # D810GProvider 可停靠结果面板
├── python/d810g_engine/         # Python 深度反混淆引擎 (Python 3.11+)
│   ├── server.py & protocol.py  # Content-Length 帧格式 JSON-RPC 服务端
│   ├── cli.py & interactive.py  # 独立 CLI 与交互式 Z3 规则编辑器 REPL
│   ├── deflattener/             # OLLVM 与 Tigress 平坦化还原 (Unicorn + 符号辅助)
│   ├── mba/                     # 96 规则 AST 匹配器、多轮迭代引擎与 Z3 验证器
│   ├── opaque/                  # Z3 位向量 SAT 与高级数论/整数算术谓词分析
│   ├── bcf/                     # 虚假控制流检测与伪分支剥离
│   ├── dce/                     # BFS 可达性分析与多架构 NOP 死代码消除
│   ├── strings/                 # XOR、多字节 XOR、RC4、ROT-N 与替换表字符串解密
│   ├── virtualization/          # Tigress VM 分发器识别、反汇编与字节码追踪还原
│   └── pipeline/                # 7 趟不动点反混淆流水线编排器
├── data/rules/                  # 6 个模块化 JSON 规则包（共 96 条 Z3 验证规则）
├── demo/                        # 8 个开箱即用的模块演示脚本
├── scripts/                     # Ghidra analyzeHeadless 批量无头脚本
├── docs/                        # 中英双语在线文档站源码与终端录屏/架构 SVG
└── test/                        # 398 项单元与真实二进制集成测试
```

---

## 相关逆向工程与安全 AI 开源生态

欢迎探索 [@overkazaf](https://github.com/overkazaf) 维护的逆向工程与安全 AI 工具矩阵：

| 项目 | 领域 | 简介 |
| :--- | :--- | :--- |
| **[D810G](https://github.com/overkazaf/D810G)** | 二进制反混淆 | 面向 Ghidra 11.x 与独立 CLI 的 OLLVM / Tigress / MBA / VM 综合反混淆框架 |
| **[unpack](https://github.com/overkazaf/unpack)** | Android 脱壳与审计 | 30 家壳识别、Memory / Frida / eBPF 三引擎自动脱壳、10 步 DEX 修复与 Web Studio 工作台 |
| **[qwen4-distill-frida17](https://github.com/overkazaf/qwen4-distill-frida17)** | 安全 AI 模型蒸馏 | 将 `GLM-5.4` (754B) 的 `.so` 静态契约分析 + Frida 17 动态探针能力蒸馏至本地 `Qwen4-35B-A3B` |
| **[cap](https://github.com/overkazaf/cap)** | 二进制能力画像 | 高速二进制行为能力识别与逆向分诊工具集 |
| **[re-agent](https://github.com/overkazaf/re-agent)** | 自主逆向智能体 | AI 驱动的自动化逆向分析工作流智能体 |
| **[Ponce4Ghidra](https://github.com/overkazaf/Ponce4Ghidra)** · **[Structor4Ghidra](https://github.com/overkazaf/Structor4Ghidra)** · **[VulnHunter4Ghidra](https://github.com/overkazaf/VulnHunter4Ghidra)** · **[FuzzGen4Ghidra](https://github.com/overkazaf/FuzzGen4Ghidra)** | `*4Ghidra` 插件矩阵 | 面向 Ghidra 的符号污点执行、自动化结构体恢复、漏洞狩猎与 Fuzz Harness 生成套件 |

---

## 致谢与开源协议

本项目致敬 [eShard D-810](https://gitlab.com/eshard/d810) 与 [D-810-ng](https://github.com/nickcano/D-810-ng)，并针对 Ghidra 11.x 与多架构独立分析场景进行了全新架构设计与能力扩展。

基于 **Apache License 2.0** 开源发布，详见 [LICENSE](./LICENSE)。
