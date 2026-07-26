# Glossary

This glossary defines key terms used throughout the CC-RS refactoring project.

---

## A

**Agent Loop**  
The core execution cycle where the LLM receives context, decides on tool calls, executes them, and repeats until a final answer is produced.

**Audit Mode**  
A sandbox policy mode that logs all decisions without enforcing restrictions (used during rollout).

---

## B

**Bridge**  
The integration layer (`RustBridge`) that allows the TypeScript runtime to communicate with the Rust kernel.

---

## C

**Capability**  
A fine-grained permission (e.g., `FsRead`, `ProcSpawn`) that tools must request before execution.

**Capability Token**  
A time- and scope-limited token issued by the `PermissionKernel` that grants a tool the right to perform an action inside the sandbox.

---

## E

**Execution Engine**  
The central Rust component responsible for running the agentic loop, managing state transitions, and orchestrating tool calls.

---

## F

**Feature Flag**  
A runtime toggle (e.g., `RUST_KERNEL_ENABLED`) used to gradually roll out new functionality.

---

## K

**Kernel**  
The Rust-based deterministic execution engine that handles tool execution, sandboxing, and the agent loop.

---

## L

**Landlock**  
A Linux kernel security module that allows fine-grained filesystem access control from userspace.

---

## M

**MCP**  
Model Context Protocol — a standard for connecting AI agents to external tools and resources.

---

## P

**PermissionKernel**  
The Rust component responsible for validating and issuing capability tokens.

**Policy-as-Code**  
Security and permission rules expressed as code rather than configuration files.

---

## R

**RustBridge**  
The TypeScript service that spawns and communicates with the Rust kernel process.

---

## S

**SandboxManager**  
The component that enforces OS-level isolation using Landlock, seccomp, namespaces, and cgroups.

**seccomp-bpf**  
A Linux kernel feature that filters system calls using Berkeley Packet Filter programs.

**State Machine**  
The deterministic finite state machine that governs session lifecycle transitions.

---

## T

**Tool**  
A self-contained unit of work (e.g., `Bash`, `FileEdit`) that the agent can invoke.

**Tool Context**  
The execution environment passed to a tool, including sandbox policies and permission tokens.

---

## W

**WASM Plugin Host**  
A future capability allowing third-party plugins to run safely inside the Rust kernel using WebAssembly.

---

*This glossary is maintained as part of the official wiki.*