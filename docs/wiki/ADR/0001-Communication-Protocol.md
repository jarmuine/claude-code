# ADR-001: Communication Protocol Between TypeScript and Rust

**Status**: Accepted  
**Date**: 2026-07-26  
**Deciders**: Architecture Team

---

## Context

We need a reliable, typed, and reasonably fast way for the TypeScript runtime to communicate with the Rust kernel.

---

## Decision

We will use **JSON-RPC 2.0 over stdio** as the primary communication protocol, with the following options for future optimization:

- Unix Domain Sockets for lower latency in bridge scenarios
- Shared memory for high-frequency streaming (future)

---

## Rationale

- JSON-RPC is language-agnostic and has excellent tooling in both ecosystems
- stdio is simple, portable, and works inside sandboxes
- Easy to debug and log
- Strong typing can be achieved via generated schemas (`ts-rs` / `specta`)

---

## Consequences

- We must maintain a formal method catalog (see [JSON-RPC Reference](../API-Reference/JSON-RPC.md))
- Error handling must be consistent across both sides
- Performance-sensitive paths may later move to shared memory

---

## Alternatives Considered

| Alternative              | Pros                              | Cons                                   | Rejected Because          |
|--------------------------|-----------------------------------|----------------------------------------|---------------------------|
| gRPC / tonic             | High performance, strong typing   | Heavy dependency, harder in sandboxes  | Complexity                |
| MessagePack over UDS     | Faster than JSON                  | Less debuggable                        | JSON-RPC sufficient       |
| In-process FFI (via NAPI)| Lowest latency                    | Complex build, unsafe boundary         | Safety concerns           |

---

*This ADR is the foundation for all inter-layer communication.*