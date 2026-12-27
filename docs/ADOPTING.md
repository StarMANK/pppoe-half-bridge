# Adopting PPPoE Half-Bridge into a Device

This page shows what a firmware project or a person does to put
PPPoE Half-Bridge into the firmware of a device: the GPL obligations and the
credits.

## 1. License

The code is GPL-2.0-only ([LICENSE](../LICENSE)). The SPDX line at the top of
each file is its license.

| Obligation (GPL-2.0) | What to do |
|---|---|
| Section 1: keep the notices | Keep the SPDX lines, the `SPDX-FileCopyrightText` and `SPDX-FileContributor` lines, the "Credits are required" lines and the [NOTICE](../NOTICE) file in every copy. |
| Section 2(a): mark the changes | A changed file gets a line: `Modified <date> for <project>: <what>`. The files taken from NijikaWrt and the RemixWrt IIDX ONT carry such lines for this project. |
| Section 2(b): the license of the whole | A work that contains or is derived from this code is licensed as a whole under GPL-2.0-only. |
| Section 3: the source | A firmware image with `nbdhcpd`, `nbdhcp6d` or the scripts is a distribution: give the complete source of the version in the image (this repository at its commit, with your changes), or a written offer for it. |
| Compatibility | Apache-2.0 code (LuCI apps, themes) does not go into a GPL-2.0-only file, and the other way. Keep them in separate packages, as `luci-app-halfbridge` (Apache-2.0) and `halfbridge` (GPL-2.0-only) are. |

## 2. Credits

Show this line in the firmware, in readable text, where the device has the
surface: the login banner on the serial console (UART) and on SSH, the WebGUI
login page and the WebGUI status page (`luci-app-halfbridge` shows it under
the lease tables of its page):

```
PPPoE Half-Bridge, starmankshit
```

Keep the full credit in the README and NOTICE of the firmware project:

```
PPPoE Half-Bridge, a project of the starmankshit
Members: Peter-PON, rtk-pon, NijikaWrt, RemixWrt, RemixWrt IIDX ONT
https://github.com/starmankshit/pppoe-half-bridge
```

* Name this project, and NijikaWrt or the RemixWrt IIDX ONT where their code
  is used, in the commit or pull request that brings the code in.
* Do not remove, hide, shorten or reword a credit: no CSS that hides it, no
  build option that strips it, no rebrand that takes it with it.
* A port to new hardware comes back to this repository as a pull request
  (a new platform adapter, [PLATFORM.md](PLATFORM.md)), with its findings.

## 3. Checklist

- [ ] SPDX, copyright and contributor lines kept in every file
- [ ] Changed files marked with the date and the change
- [ ] NOTICE in the firmware source, the credit line on UART, SSH and WebGUI
- [ ] Complete source of the version in the image published, or a written offer
- [ ] No vendor code in the source tree
- [ ] `tests/run.sh` passes; device tests named with the UART log
