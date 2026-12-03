# Project checklist

## Reproduce

- [ ] Record target platform/model and software version locally; redact identifiers before sharing.
- [ ] Install only official or provenance-verified host tools for the target platform.
- [ ] Run read-only inventory and save output locally.
- [ ] Compare candidate packages with exact model, region, build, architecture, and documented support.
- [ ] Record source URLs, versions, checksums/signatures, and license/provenance.
- [ ] Prepare backup and tested recovery/rollback route before modifying a device.
- [ ] Execute changes only through the relevant vendor-supported or owner-approved procedure.
- [ ] Verify the end result on the target device and record a redacted result.

## Home-server install gate

- [ ] Run the refreshed read-only audit on the target once; verify boot mode, internal disk health and identity, and network hardware.
- [ ] Build the unattended Debian stable amd64 USB only after that capture. Stop if the intended internal disk cannot be identified uniquely.
- [ ] Verify a backup before replacing the operating system; the install erases the selected disk.
- [ ] Keep Persona’s service unprivileged; do not package account credentials, API keys, or reusable tailnet keys.
- [ ] Owner sign-in is required after installation for Codex and tailnet access.

## Open items

- [ ] Import and redact latest audit into private workspace.
- [ ] Confirm hardware, supported OS, backup, UEFI/Secure Boot, and network.
- [ ] Prepare minimal deployment bundle after target connectivity is verified.
