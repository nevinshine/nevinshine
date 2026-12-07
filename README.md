# Nevin Shine

**Computer Science & Engineering student · Linux Kernel & Operating System Security**

I build and investigate low-level systems software. My current direction is focused on **Linux kernel and operating-system security**, particularly memory safety, kernel security interfaces, and isolation boundaries.

## Current technical focus

- **Linux kernel internals:** memory management, concurrency, process and device abstractions
- **Kernel security:** Linux Security Modules (LSM), eBPF, syscall boundaries, and privilege separation
- **Rust for Linux:** safe abstractions, `unsafe` contracts, and Rust/C interfaces
- **Virtualization and confidential execution:** KVM, AMD SEV-SNP, and SVSM as adjacent research areas

I am currently consolidating my research direction and investigating concrete kernel-security problems. This is a direction of study, not a claim that I have already made upstream kernel contributions or completed a publishable result.

## Selected systems work

These are separate projects and experiments with different scopes and maturity levels; they are **not one integrated security platform**.

| Project | Scope | Status |
|---|---|---|
| [Sentinel Runtime](https://github.com/nevinshine/sentinel-runtime) | Linux host-security prototype using seccomp and eBPF-LSM mechanisms | Prototype / research |
| [Hyperion XDP](https://github.com/nevinshine/hyperion-xdp) | eBPF/XDP and AF_XDP network dataplane experiments | Engineering project |
| [Atlas](https://github.com/nevinshine/atlas) | Experimental 32-bit operating-system kernel | Foundational OS project |
| [Sentinel-CC](https://github.com/nevinshine/sentinel-cc) | LLVM-based security analysis and enforcement experiments | Research prototype |
| [Sentinel-KV](https://github.com/nevinshine/sentinel-kv) | LLVM IR analysis and policy experiments | Experimental |
| [Sentinel VMI](https://github.com/nevinshine/sentinel-vmi) | KVM-backed virtual-machine introspection prototype | Experimental; separate trusted-hypervisor threat model |

Earlier work in runtime security, compilers, virtualization, networking, and hardware remains available in the repositories. Some projects are paused or preserved as foundations while I focus my effort.

## Engineering approach

- Work from explicit threat models and documented assumptions.
- Prefer small, reviewable changes over broad rewrites.
- Test in isolated virtual machines before touching the host.
- Keep build instructions, configurations, and results reproducible.
- Distinguish measured results from hypotheses and intended guarantees.

## Toolchain

`C` · `Rust` · `Linux` · `QEMU/KVM` · `LLVM` · `eBPF` · `Git`

## Links

- **GitHub:** [@nevinshine](https://github.com/nevinshine)
- **Website:** [nevinshine.codeberg.page](https://nevinshine.codeberg.page)
- **Email:** nevinshine05@outlook.com

---

*Current direction: Linux Kernel & Operating System Security. Last updated: December 2026.*
