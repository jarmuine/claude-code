# Session State Machine

## Overview

The Rust kernel uses a deterministic finite state machine to manage the lifecycle of every session. This ensures predictable behavior, safe transitions, and clear audit trails.

---

## State Diagram

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Idle
    Idle --> Authenticating: start_session()
    Authenticating --> Ready: auth_success
    Authenticating --> [*]: auth_failure

    Ready --> Thinking: user_message_received
    Thinking --> ToolCalling: llm_requests_tool
    Thinking --> Ready: final_response

    ToolCalling --> Executing: permission_granted
    ToolCalling --> Ready: permission_denied

    Executing --> ToolCalling: tool_result_received
    Executing --> Thinking: tool_result_received

    ToolCalling --> Ready: no_more_tools

    Ready --> [*]: end_session

    note right of Executing
        SandboxContext is active
        Capability tokens validated
    end note
```

---

## State Descriptions

| State          | Description                                      | Allowed Transitions                  |
|----------------|--------------------------------------------------|--------------------------------------|
| `Idle`         | Session not yet started                          | → Authenticating                     |
| `Authenticating` | Verifying credentials / trust dialog           | → Ready, [*]                         |
| `Ready`        | Waiting for user input                           | → Thinking, [*]                      |
| `Thinking`     | LLM is processing the prompt                     | → ToolCalling, Ready                 |
| `ToolCalling`  | Deciding which tools to call + permission check  | → Executing, Ready                   |
| `Executing`    | Tool is running inside sandbox                   | → ToolCalling, Thinking              |

---

## Events That Trigger Transitions

- `user_message`
- `llm_stream_chunk`
- `tool_call_request`
- `permission_granted` / `permission_denied`
- `tool_result`
- `session_end`

All events are logged with trace IDs for observability.

---

## Implementation Notes

- Implemented using Rust enums + `match` for exhaustiveness
- Persisted to disk on every transition (for resume)
- Supports rewind / fork via state snapshots

---

*See also: [Rust Kernel Subsystems](Rust-Kernel.md) and the Execution Engine.*