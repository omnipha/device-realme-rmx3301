# Realme GT 2 Pro (`realme-rmx3301`)

This is the device-specific **contribution workspace**, not a firmware download.
[The canonical device record](https://github.com/omnipha/ports/blob/main/devices/realme-rmx3301/device.yaml) owns every Omnipha support and release claim; this README is a snapshot from provisioning and may become stale. Check the record before reporting status.

| Fact | Value at repository creation |
| --- | --- |
| Vendor / SoC | Realme / `sm8450` |
| Reported components | untested |
| Release | unreleased (check the canonical record for changes) |
| Kernel policy | [omnipha/linux-sm8450](https://github.com/omnipha/linux-sm8450) (`AGENTS.md`) |
| Packages | [ports/devices/realme-rmx3301](https://github.com/omnipha/ports/tree/main/devices/realme-rmx3301) |
| Image definition | [omnipha/images](https://github.com/omnipha/images/tree/main/devices/realme-rmx3301) (may not exist yet) |
| All phones | [ports/DEVICES.md](https://github.com/omnipha/ports/blob/main/DEVICES.md) |

## Can I install Omnipha?

`status.boot: works`, a kernel build, an APKBUILD or an `image.yaml` does **not** mean an Omnipha image exists. Only `release.status: testing` or `official` in the canonical device record indicates a public image with SHA-256, build manifest, verified physical boot and a reviewed device-specific flashing **and rollback** guide. If it says `unreleased` or no release record exists, there is no Omnipha download or safe public flash procedure for this phone. `flash: fastboot` is metadata, not instructions. Do not flash from this README or an issue.

## Reproduce a result or contribute

1. Find an existing issue here (if this repo is new, see linked bring-up work in `ports`) before filing another. Check the device variant and the canonical component status; `untested` is not `broken`.
2. On hardware already running a known test setup, report the exact image/kernel identity, variant, date, redacted logs, expected versus observed outcome, and a safe way to reproduce it. Do not distribute stock dumps, proprietary firmware, keys, or device identifiers. Physical writes require the operator's explicit authorization and verified rollback.
3. Link your issue or PR to the implementation repo: shared kernel work follows [omnipha/linux-sm8450](https://github.com/omnipha/linux-sm8450)'s source policy; device packages go to [ports](https://github.com/omnipha/ports); image build work goes to [images](https://github.com/omnipha/images). Leave a reverse link here.
4. After the implementation and public hardware evidence land, open a **separate linked ports PR** updating `devices/realme-rmx3301/device.yaml` and `status_evidence`. A PR cannot span repositories. Run the ports index and tests; do not claim a measured boot from CI alone. The release owner and tester review the published artifact and rollback before a status becomes `testing` or `official`.

## Ownership and retirement

This repo owns only device-specific issues, logs with sensitive data removed, and safe test plans. The ports device record owns facts. Creating a device repo neither enrolls it in the org-wide agent queue nor assigns a supervisor or release owner. Retire by archiving the repo after linking the history from ports; do not delete history or a shared SoC kernel repo.
