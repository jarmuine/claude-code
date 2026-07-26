# JSON-RPC Interface Reference

## Protocol

- **Version**: JSON-RPC 2.0
- **Transport**: stdio (default), Unix Domain Socket (optional)
- **Encoding**: UTF-8 JSON

---

## Methods

### `tool.execute`

**Direction**: TypeScript → Rust

**Params**:
```json
{
  "tool": "Bash",
  "input": { "command": "ls -la", "timeout": 30000 },
  "permissionContext": { "mode": "default", "sessionId": "..." }
}
```

**Result**:
```json
{
  "output": "...",
  "exitCode": 0,
  "durationMs": 42,
  "sandboxViolations": []
}
```

---

### `tool.list`

Returns all registered tools with their schemas and permission models.

---

### `permission.request`

**Direction**: Rust → TypeScript

Used when the kernel needs user consent.

---

### `state.update`

Pushes state machine events from Rust to TypeScript.

---

## Error Codes

| Code     | Meaning                          |
|----------|----------------------------------|
| -32000   | Sandbox violation                |
| -32001   | Capability denied                |
| -32002   | Tool not found                   |
| -32600   | Invalid request                  |

---

*Full schema and examples are in the generated TypeScript bindings.*