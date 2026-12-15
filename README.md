<p align="center">
  <a href="https://zachbohl.com">
    <img src="./assets/hero.svg" width="100%" alt="Zach Bohl — systems, quantum, AI" />
  </a>
</p>

<p align="center">
  <a href="https://zachbohl.com"><img src="https://img.shields.io/badge/ENTER_THE_SYSTEM-00E5FF?style=for-the-badge&logo=safari&logoColor=08090D" alt="zachbohl.com" /></a>
  <a href="https://buymeacoffee.com/zachbohl"><img src="https://img.shields.io/badge/FUEL_THE_BUILD-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=08090D" alt="Buy Me a Coffee" /></a>
</p>

~~~text
┌─ IDENTITY ───────────────────────────────────────────────────────────────┐
│  systems programmer  ·  senior web developer  ·  quantum obsessive      │
│  Austin, TX           ·  MSc Computer Science, SMU                      │
└──────────────────────────────────────────────────────────────────────────┘
~~~

I write code close to the machine—**compilers, kernels, allocators, emulators, runtimes, and quantum circuits**. I care about the layers where abstractions stop being free and correctness starts costing real cycles.

**Web is where I ship. Systems is where I think. Quantum is the long game.**

<br>

### <code>01 // PRIMARY SIGNAL — QUANTUM COMPILERS</code>

<table>
<tr>
<td width="62%" valign="top">

#### [route-or-cut-lightsabre](https://github.com/zach1020/route-or-cut-lightsabre)

A divide-and-conquer NISQ compiler unifying **heavy-hex SWAP routing** and **pre-decomposition Quasiprobability Decomposition (QPD) circuit cutting**.

Prices hardware SWAP infidelity and QPD shot overhead in one additive log-space currency, uses **Stoer-Wagner min-cut + Fiedler spectral sweeps** to cut weak bridges *before* native `{cz, ecr}` lowering, and compiles islands onto strictly physically disjoint IBM heavy-hex patches.

~~~text
Pre-decomp IR ──▶ LightSABRE blame ──▶ min-cut QPD
              ──▶ disjoint patches ──▶ recombine
~~~

</td>
<td width="38%" valign="top">

~~~text
FAKETORINO // 133Q HERON
────────────────────────────
QPD shots   1,721× savings
            (3.81× vs 6,561×)
native CZ   188 → 157 (-16.5%)
2Q depth    71 → 63   (-11.3%)
fidelity    1.86× (15.9→29.5%)
RMSE        1.37× lower (L3)
~~~

</td>
</tr>
<tr>
<td width="62%" valign="top">

#### [qasm-rs](https://github.com/zach1020/qasm-rs)

An OpenQASM 3 compiler in Rust with **compile-time qubit linearity enforcement** and a **HIR / circuit-DAG optimizer**.

Treats qubits as linear resources—the quantum analogue of Rust ownership—catching use-after-measure bugs conservatively across `if`/`else`, `for`, and `while`, then running fixed-point inverse/commuting cancellation and opt-in `{rz, sx, cx}` basis decomposition.

~~~qasm
qubit q;
bit c;

c = measure q;
h q; // error: quantum state already collapsed
~~~

</td>
<td width="38%" valign="top">

~~~text
PIPELINE
────────────────────────
source.qasm
    ↓
logos lexer
    ↓
Pratt parser + AST
    ↓
sema + qubit linearity
    ↓
HIR / circuit DAG
    ↓
fixed-point DAG opt
    ↓
{rz, sx, cx} / QASM 3
~~~

</td>
</tr>
</table>

<br>

### <code>02 // FIELD WORK</code>

| signal | transmission |
|---|---|
| [<code>orbtrace</code>](https://github.com/zach1020/orbtrace) | Native macOS 3D orthographic globe and WidgetKit extension for live outbound TCP telemetry (`lsof`) and streaming traceroutes, with Natural Earth coastlines and great-circle arcs. |
| [<code>odette-stream</code>](https://github.com/zach1020/odette-stream) | Local-first Apple Silicon voice co-host for OBS and Twitch uniting bundled Kokoro TTS, `faster-whisper` STT, local Ollama inference, OBS WebSockets, and Swift global hotkeys. |
| [<code>Orchard</code>](https://github.com/zach1020/Orchard) | Native SwiftUI chat runtime for Apple on-device Foundation Models wired to the official MCP Swift SDK with stdio/HTTP transports and per-call tool approval. |
| [<code>StutterCappy</code>](https://github.com/zach1020/StutterCappy) | Native C++ Audio Unit v2 DSP plug-in for Logic Pro with real-time history-buffer capture, tempo-synced slicing, and accelerating ratchet curves. |
| [<code>Habitat</code>](https://github.com/zach1020/Habitat) | Open-source, local-first UI design canvas for humans and coding agents backed by a diffable `.habitat.json` intent schema and React/Tailwind code export. |
| [<code>sunshine-in-miniature</code>](https://github.com/zach1020/sunshine-in-miniature) | Custom screen-space GLSL post-processing shaders for Dolphin Emulator implementing tilt-shift focus bands, cascading sunlight rays, bloom, and filmic grading. |
| [<code>Rust-Slab-Allocator</code>](https://github.com/zach1020/Rust-Slab-Allocator) | From-scratch `GlobalAlloc` slab allocator in Rust with 4 KB size-class pages, intrusive free lists, and O(1) allocation and deallocation. |
| [<code>RustybaraOS</code>](https://github.com/zach1020/RustybaraOS) | Bare-metal hobby operating system in Rust—built to understand the machine by removing its safety rails. |

<br>

### <code>03 // TOOLCHAIN</code>

~~~text
SYSTEMS      Rust · C · C++ · Swift · x86 ASM · GLSL · Core Audio / AUv2
QUANTUM      OpenQASM 3 · Qiskit · LightSABRE · QPD circuit cutting · IBM Heron
COMPILERS    lexing · Pratt parsing · linear types · HIR/DAG · basis decomposition
AI / ML      Python · PyTorch · MCP · Apple Foundation Models · local voice/LLMs
WEB          TypeScript · React · Next.js · Node.js · APIs
~~~

<br>

### <code>04 // OPERATING PRINCIPLES</code>

~~~diff
+ make invalid states unrepresentable
+ measure before optimizing
+ keep the sharp edges visible
+ ship the useful thing
- mystery abstractions
- correctness by coincidence
~~~

Outside the terminal, I produce and DJ electronic music as **Capybara Watanabe**. The signal chain changes; the obsession with systems does not.

---

<p align="center">
  <code>STATUS: BUILDING</code>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://zachbohl.com"><strong>zachbohl.com</strong></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://buymeacoffee.com/zachbohl"><strong>buy me a coffee</strong></a>
</p>

<p align="center">
  <sub>If you're building something difficult near the hardware boundary, I want to hear about it.</sub>
</p>
