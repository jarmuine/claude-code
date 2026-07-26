# Audit & Compliance

## Structured Logging

All security-relevant events are emitted as structured JSON with trace correlation:

- `permission.requested`
- `capability.issued`
- `sandbox.decision`
- `sandbox.violation`
- `tool.executed`

---

## Tamper-Evident Audit Trail

- Events are signed with a rotating key
- Logs are shipped to an immutable store (S3 + Glacier, or equivalent)
- Retention policy: 90 days hot, 7 years cold

---

## Compliance Mapping

| Requirement       | How the System Addresses It                          |
|-------------------|------------------------------------------------------|
| SOC 2 CC6.1       | Capability model + sandbox enforcement               |
| ISO 27001 A.13    | Audit logging + access control                       |
| FedRAMP           | Policy-as-code + continuous monitoring               |

---

## Dashboards

- Real-time sandbox violation rate
- Capability issuance trends
- Tool execution by permission mode

---

*Security is observable, auditable, and continuously improved.*