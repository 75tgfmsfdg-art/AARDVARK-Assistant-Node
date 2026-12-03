# AARDVARK Home-Server OS and Installer Plan

**Status:** design only. No installer has been built and no target disk has been changed.

## Historical hardware baseline

The latest saved audit is dated 2026-11-27, so it is not a current live report. It identifies a Dell Inspiron 3138 with a 64-bit Intel Celeron N2815 (2 cores), about 4 GiB RAM, a 500 GB 2.5-inch SATA hard drive, Dell Wireless 1705 Wi-Fi, gigabit Ethernet, and BIOS A11. Windows 10 Home 22H2 was installed. That report could not establish whether the machine was booted in UEFI or Legacy BIOS mode, while a later owner report said UEFI. Resolve that discrepancy in the one remaining read-only audit before building media.

If the internal drive changes before installation, perform that change before the final audit so the installer can be matched to the final target.

## OS recommendation

Use the current Debian stable amd64 release with a minimal, headless server selection. The official Debian media page currently lists 13.7.0; check the stable version and installer errata again on build day. Avoid a desktop environment, heavyweight container stack, and local language model by default.

Dell documents one 2.5-inch SATA 6 Gb/s drive and gigabit Ethernet for this model. A compatible SATA SSD would remove the old hard drive as a major storage bottleneck if chosen by the owner. The 2-core CPU and 4 GiB RAM remain limiting for local model inference; use the machine to host Persona’s service and project tools, and keep model inference on a better-equipped host or owner-configured cloud provider.

## Intended server role

- Install a minimal Debian base, SSH, security updates, time synchronization, disk-health reporting, Python virtual environments, and Git.
- Connect the server by wired Ethernet to the isolated lab subnet only after router links and firewall rules are verified. Do not bridge the lab and production LANs.
- Deploy the published Persona source as a non-root system service. Bind locally by default; enable private-network access only after owner authentication and HTTPS are configured.
- Stage only curated public project guides and source references with a manifest. Do not include conversations, raw audits, household identifiers, account data, API keys, private keys, or recovery codes.
- Codex CLI may be installed as an optional Linux coding client. The owner must sign in after installation; the installer will not include account credentials.
- Tailscale can be prepared from its verified package source, but the owner must authorize the new node. Do not embed reusable authentication keys.

## One remaining audit, then build

The USB audit launcher is read-only and collects baseline, storage/network, and home-lab reachability reports. Its follow-up collector has been extended to capture firmware boot mode, Secure Boot, disk partition style and health, and network hardware IDs. Run the launcher once on the target and preserve the timestamped reports. The final audit must confirm:

1. Exact model, CPU, memory, current operating-system build, firmware boot mode, Secure Boot state, and disk partition style.
2. Internal disk model, capacity, health, and which device is the removable installer USB.
3. Wi-Fi and Ethernet hardware IDs, driver/link state, and current network route.
4. Hardware errors relevant to a Debian server.

After that single capture, build the USB installer without another audit run. Record the official ISO version, signature/hash validation, package/script manifest, media hash, and what was actually tested.

## Destructive-install safeguards

Installing the new OS will erase the selected internal disk and may erase every personal file on it. No backup has been verified by this plan. Preserve the audit kit and reports before reusing any USB drive.

Unattended partitioning must identify the intended internal disk using the final audit’s model, capacity, and non-removable status. Stop before partitioning if the target is absent, ambiguous, removable, or inconsistent with the machine profile. Keep the installer USB and target disk distinct, and use the boot mode confirmed by the final audit.

## Sources

- [Debian stable release information](https://www.debian.org/releases/index)
- [Debian amd64 installation guide](https://www.debian.org/releases/stable/amd64/)
- [Debian installer preseeding](https://www.debian.org/releases/trixie/amd64/apb)
- [Debian installer firmware support](https://www.debian.org/releases/stable/amd64/ch06s04)
- [Dell Inspiron 3138 reference guide](https://dl.dell.com/manuals/all-products/esuprt_laptop/esuprt_inspiron_laptop/inspiron-11-3138_reference%20guide_en-us.pdf)
- [Using Codex with a ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
