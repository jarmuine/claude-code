# Frequently Asked Questions (FAQ)

## General

**Q: Why are we rewriting parts of Claude Code in Rust?**  
A: To gain memory safety, dramatically better performance on hot paths, and strong OS-level sandboxing that is difficult to achieve reliably in JavaScript.

**Q: Will the user experience change?**  
A: No. The React + Ink UI remains the same. The refactoring is mostly under the hood.

**Q: Can I still write plugins in TypeScript?**  
A: Yes. The plugin system stays in TypeScript. Plugins can register tools that execute in the Rust kernel.

---

## Migration

**Q: Will there be a big-bang rewrite?**  
A: No. We are using a phased approach with feature flags and coexistence.

**Q: How do I opt into the Rust kernel during development?**  
A: Use the `--rust-kernel` flag or set the `RUST_KERNEL_ENABLED` environment variable.

**Q: What happens if the Rust kernel crashes?**  
A: The `RustBridge` will automatically restart it and fall back to the TypeScript implementation when possible.

---

## Security

**Q: How does the new sandboxing work?**  
A: The Rust kernel uses Landlock (filesystem), seccomp-bpf (syscalls), and user namespaces to isolate every external operation.

**Q: Can malicious plugins bypass the sandbox?**  
A: No. All tool execution goes through the `SandboxManager`, regardless of whether the tool was written in Rust or TypeScript.

---

## Performance

**Q: How much faster will it be?**  
A: We are targeting 5–12× improvements on file I/O, search, and process execution, and 3–4× overall turn latency.

**Q: Will the first response feel faster?**  
A: Yes. Cold start time is expected to drop from ~1.8s to under 600ms.

---

## Development

**Q: Where is the documentation?**  
A: All documentation lives in the [official wiki](Home.md).

**Q: How do I contribute?**  
A: See the [Contributing Guidelines](../Development/Contributing.md) and the root [CONTRIBUTING.md](../../CONTRIBUTING.md).

**Q: Do I need to know Rust to contribute?**  
A: Not necessarily. Many contributions (UI, plugins, documentation, testing) can be done in TypeScript or Markdown.

---

*Last updated: 2026-07-26*