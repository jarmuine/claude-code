# Capability-Based Permissions

## Overview

The Rust kernel uses a **capability-based security model**. Instead of broad permission modes, tools request fine-grained capabilities that are validated and issued as tokens.

---

## Capability Enum (Rust)

```rust
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum Capability {
    /// Read access to specific paths (or prefixes)
    FsRead { paths: Vec<PathBuf> },

    /// Write / create / delete access
    FsWrite { paths: Vec<PathBuf> },

    /// Execute specific commands or command prefixes
    ProcSpawn { commands: Vec<String> },

    /// Outbound network access to hosts
    NetOutbound { hosts: Vec<String> },

    /// Access to Language Server Protocol
    LspAccess,

    /// Connect to MCP servers
    McpAccess { servers: Vec<String> },

    /// Read secrets from secure storage
    SecretRead { keys: Vec<String> },
}
```

---

## Token Lifecycle

1. **Declaration** — Tool registers its required capabilities
2. **Request** — During execution, tool requests a token for the current context
3. **Validation** — `PermissionKernel` checks against policy and user settings
4. **Issuance** — Token is issued with expiration and scope
5. **Presentation** — Token is presented to `SandboxManager` at execution time
6. **Revocation** — Tokens can be revoked on policy change or user action

---

## Example: Bash Tool

```rust
impl Tool for BashTool {
    fn permission_model(&self) -> PermissionModel {
        PermissionModel::Requires(vec![
            Capability::ProcSpawn { commands: vec!["*".into()] },
            Capability::FsRead { paths: vec!["/".into()] },
        ])
    }
}
```

---

## User Experience

When a capability cannot be automatically granted, the TypeScript layer shows a permission dialog. The user decision is recorded and can be persisted in project or user settings.

---

## Future Enhancements

- Time-bound and one-time-use tokens
- Capability delegation between agents
- Cryptographic signing of tokens for remote sessions

---

*Next*: [[Sandbox|Security/Sandbox]] enforcement details.