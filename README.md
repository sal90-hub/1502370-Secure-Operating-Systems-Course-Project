# Memory Protection Mechanism 🛡️

The primary objective of this project is the development of a custom-engineered memory protection system: a low-level implementation utilizing the C++ programming language on Linux. This project aims to translate the theoretical mechanics of stack frame layouts and return address verification into a functional software architecture.

In addition to protecting data, the goal is to show how separate protection modules; specifically, those detecting buffer overflows and those mitigating Return-Oriented Programming (ROP) come together to create a robust defense-in-depth system. 💻

---

## Why This Project Exists

In low-level languages like C and C++, programs manage function calls and local variables using a region of memory called the **call stack**. A **buffer overflow** happens when a program writes more data into a fixed-size buffer than it can hold, potentially overwriting adjacent data on the stack, including a function's **return address** (which tells the CPU where to jump back after a function finishes).

Attackers can exploit corrupted control flow to hijack execution, including chaining existing code snippets together in **Return-Oriented Programming (ROP)** attacks. This project explores how stack-based defenses and return-address protection mechanisms work at a low level on Linux.

---

## Repository Files

* `Vulnerable.cpp` — Demonstrates a vulnerable program/scenario used to study memory corruption / buffer overflow behavior.
* `Canary.cpp` — Focuses on stack canary-style detection for buffer overflows before control flow is hijacked.
* `Shadow.cpp` — Focuses on shadow-stack-style return address verification/protection to help mitigate ROP/control-flow tampering.
* `Combined.cpp` — Brings the protection mechanisms together into a combined defense-in-depth example.

---

## How the Concepts Fit Together

* **Buffer Overflow Detection:** Helps catch when data overflows a stack buffer and threatens adjacent stack state or return addresses.
* **Return Address Verification (ROP Mitigation):** Checks return targets against expected values so redirected or tampered return addresses can be spotted rather than blindly followed.
* **Defense-in-Depth (`Combined.cpp`):** Combines multiple protective layers rather than relying on a single safeguard, so if one check is bypassed or tested separately, another layer still contributes to security.

---

## Requirements

* **Operating System:** Linux (for low-level C++ compilation and execution).
* **Compiler:** A C++ compiler such as `g++` (`g++ --version`).
---

## Building & Running

Compile the source files with `g++`:

```bash
g++ -std=c++17 Vulnerable.cpp -o vulnerable
g++ -std=c++17 Canary.cpp -o canary
g++ -std=c++17 Shadow.cpp -o shadow
g++ -std=c++17 Combined.cpp -o combined
```
---

## Scope & Limitations
Educational Prototype: Built to illustrate core memory corruption and stack/return-address defense concepts rather than serve as a production compiler runtime or full OS kernel hardening solution.

Architecture & Compiler Dependent: Stack layouts, calling conventions, and compiler optimizations vary across architectures and compiler versions.

---

## Disclaimer
This project was created for educational and authorized security experimentation. Only test vulnerability demonstrations and memory exploitation concepts in safe, isolated environments that you own or have explicit permission to use.

---
