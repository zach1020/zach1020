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

### <code>01 // PRIMARY SIGNAL</code>

<table>
<tr>
<td width="62%" valign="top">

#### [qasm-rs](https://github.com/zach1020/qasm-rs)

An OpenQASM 3 compiler in Rust with **compile-time qubit linearity enforcement**.

It treats qubits as linear resources—the quantum analogue of Rust ownership—so use-after-measure errors die in the compiler instead of wasting hardware time.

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
──────────────
source.qasm
    ↓
lexer
    ↓
parser + AST
    ↓
semantic analysis
    ↓
HIR / circuit DAG
    ↓
optimization
    ↓
OpenQASM 3
~~~

</td>
</tr>
</table>

<br>

### <code>02 // FIELD WORK</code>

| signal | transmission |
|---|---|
| [<code>CappyDisk</code>](https://github.com/zach1020/CappyDisk) | Native SwiftUI disk visualizer with safety-aware cleanup, a radial map, and explicit metadata-only AI inspection. |
| [<code>zSprite</code>](https://github.com/zach1020/zSprite) | Local-first pipeline that converts short AI animation videos into game-ready transparent sprite sheets. |
| [<code>RustybaraOS</code>](https://github.com/zach1020/RustybaraOS) | A small operating system in Rust, because the best way to understand the machine is to remove the machine's safety rails. |
| [<code>Chip-8-Emulator</code>](https://github.com/zach1020/Chip-8-Emulator) | A C++ emulator built to make fetch → decode → execute tangible. |
| [<code>veryrandom</code>](https://github.com/zach1020/veryrandom) | A quantum random-number generator that runs Hadamards and measurements through IBM Qiskit. |
| [<code>ZPT2</code>](https://github.com/zach1020/ZPT2) | A GPT-2 implementation built for learning the machinery behind language models. |

<br>

### <code>03 // TOOLCHAIN</code>

~~~text
SYSTEMS      Rust · C · C++ · x86 ASM · Linux · Swift
QUANTUM      OpenQASM 3 · Qiskit · IBM Quantum · linear types
COMPILERS    lexing · parsing · semantic analysis · IR · DAG optimization
AI / ML      Python · PyTorch · MCP · model-backed developer tools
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
