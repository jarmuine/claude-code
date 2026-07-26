# TypeScript Runtime Subsystems

## 1. CLI Orchestrator

**Location**: `main.tsx`, `run()`, `interactiveHelpers.tsx`

**Responsibilities**:
- Commander.js flag parsing
- Early environment setup (MDM, keychain, GrowthBook)
- Lifecycle management (migrations, trust dialog, onboarding)
- Delegation of heavy work to Rust kernel

---

## 2. Ink UI Layer

**Location**: `components/`, `ink/`, `screens/`

**Key Components**:
- REPL input & message rendering
- Permission request dialogs
- Setup screens (trust, login, resume)
- Status bars, spinners, structured diffs

**Communication**: Consumes events from the Rust kernel via the `RustBridge`.

---

## 3. Plugin & Skill System

**Location**: `plugins/`, `skills/`, `utils/plugins/`, `utils/skills/`

**Responsibilities**:
- Dynamic loading of bundled and third-party plugins
- Skill registration and execution
- Hot-reload during development

**Integration with Rust**:
Plugins register tool descriptors that are forwarded to the Rust `ToolRegistry`.

---

## 4. Bridge Service

**Location**: `bridge/`

**Purpose**: Enables IDE extensions and remote control sessions.

**Future Direction**:
Bridge will increasingly delegate session state and tool execution to the Rust kernel while retaining TypeScript for presentation.

---

## 5. Analytics & Feature Flags

**Location**: `services/analytics/`

**Technologies**:
- GrowthBook for feature flags
- Statsig / custom telemetry sink

**Role in Hybrid System**:
Feature flags control gradual rollout of Rust kernel usage (`RUST_KERNEL_ENABLED`).

---

## 6. Context & Memory

**Location**: `context.ts`, `memdir/`, `utils/memory/`

**Future State**:
Persistent memory and context management will gradually move into the Rust kernel for durability and performance.

---

## 7. RustBridge Service (New)

**Purpose**: The primary integration point between TypeScript and Rust.

**Responsibilities**:
- Spawn and manage the Rust kernel process
- Serialize/deserialize JSON-RPC messages
- Handle permission prompt delegation
- Forward telemetry events to the analytics layer

**Location** (planned): `services/rust-bridge/`

---

*TypeScript remains the home of dynamic behavior and user experience while delegating execution safety to Rust.*