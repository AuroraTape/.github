# AuroraTape

## About

The [LinearTapeFileSystem](https://github.com/LinearTapeFileSystem/ltfs) project has abandoned open-source governance. In January 2026, all Owners and Members were removed without notice — except two IBM employees. The [full story is here](BACKGROUND.md).

LTFS was built by five original developers, all of whom have since left IBM. None of them are involved in the current management of the LinearTapeFileSystem repository. The codebase they built, and the LTFS format specification it implements, are too valuable to leave in hands that have shown no commitment to open-source governance.

AuroraTape exists to carry this work forward — properly.

## What we do

AuroraTape is an open-source organization focused on tape storage software. Our projects include:

### LTFS — Continued development

Maintaining and improving the Linear Tape File System. LTFS allows tape cartridges to be mounted as standard filesystems, making tape storage accessible without proprietary software.

- Bug fixes, stability improvements, and ongoing maintenance
- Implementation of LTFS Format Specification 2.5
- Community-driven governance with transparent decision-making

### Tape library support

Extending LTFS and related tools to work with tape libraries — automated systems that manage multiple tape cartridges. This enables large-scale tape storage workflows.

### HSM — Hierarchical Storage Management

Developing a system that bridges disk and tape storage, automatically moving data between tiers based on access patterns and policies.

### Remote tape device access

Providing access to tape devices attached to remote machines — across Docker containers, across architectures. Making it possible to use tape drives without requiring local physical access.

### Tape device utilities

Building libraries and tools for tape device inspection, diagnostics, and debugging. Useful for developers, system administrators, and anyone troubleshooting tape hardware.

### True Windows support

Delivering genuine Windows support as a first-class open-source citizen — not as a side effect of proprietary product needs, but as a platform that builds, runs, and is tested in the open.

## Contributing

We welcome contributions in any form:

- **Development** — Code contributions, testing, documentation
- **Hardware access** — Tape drives, tape libraries, HBAs, remote access to test environments, or donation of retired equipment
- **Sponsorship** — Financial support to sustain development

<!-- TODO: Add links to contribution guidelines, governance docs, and sponsor page when ready -->
