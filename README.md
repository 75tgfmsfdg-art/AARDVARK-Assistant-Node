# AARDVARK: Lightweight Assistant Node

**Status:** Planning and audit integration; deployment depends on fresh device verification and private network state.

## Purpose

Prepare a secondary PC as a maintainable assistant and network node using read-only intake first, owner-reviewed OS selection, least-privilege services, and a narrowly scoped private connection to Persona. This generic repository contains no machine-specific audit.

## Supported platforms and limits

Windows 11 and Debian are candidates. Windows uses PowerShell and signed drivers; Debian uses apt and vendor-supported firmware tooling. Hardware and RAM determine fit. Do not expose remote administration to the public Internet.

## Current home-server plan

The current plan is a minimal, headless Debian stable amd64 server on the Dell Inspiron 3138, subject to one final read-only audit of boot mode and disk health. The historical 4 GiB RAM / two-core baseline is suitable for a small Persona service and network utilities, not demanding local model inference. See [the OS and installer plan](docs/OS-INSTALLER-PLAN.md).

## Reproducible workflow

Capture model, CPU/RAM/storage, UEFI/Secure Boot, network adapter, and OS. Back up owner data and record recovery media. Choose Windows maintenance vs Debian based on support and workload. Install vendor-signed drivers. Enable only needed services. Limit VPN access to selected endpoints. Verify updates, recovery, logs, and resource use.

## Privacy and safety

Keep device identifiers, personal reports, credentials, recovery keys, account data, and private network details local. Never upload raw audit output. Verify exact model, version, provenance, hashes/signatures, backup, and rollback before any device write. A guide, forum post, model response, or downloaded script is not authorization or proof of compatibility. This repository contains no firmware, ROM, installer image, personal audit data, or bypass instructions.

## Sources

- [Windows deployment documentation](https://learn.microsoft.com/windows/deployment/).
- [Debian installation guide](https://www.debian.org/releases/stable/installmanual).
- [Tailscale ACLs](https://tailscale.com/kb/1018/acls/).
- [NIST SP 800-123](https://csrc.nist.gov/pubs/sp/800/123/final).

## License

Original documentation is MIT licensed. Third-party projects and trademarks retain their own licenses.

## Project updates

Routine verified updates follow the [shared project publishing and improvement policy](https://github.com/75tgfmsfdg-art/Persona-Independent-AI/blob/main/docs/PROJECT-PUBLISHING-POLICY.md).
