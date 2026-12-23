# Security policy

This is the default security policy for every [m5stack-lab](https://github.com/m5stack-lab) repository that doesn't have its own. m5stack-lab is my personal space for ESP32 firmware and tools for M5Stack hardware. It is not affiliated with M5Stack.

Only the latest release, or the current `main` branch where a project has no releases, is supported. Fixes ship there.

## Reporting a vulnerability

Please report privately through GitHub: open the repository's **Security** tab and choose **Report a vulnerability**. Don't open a public issue for anything that could be abused.

Helpful to include: the project and device, the firmware version or commit, how to reproduce it, and what an attacker could do with it.

You can expect an acknowledgement from me within a few days. Once a fix is out you'll be credited in the advisory, unless you'd rather not be.

## In scope

- Firmware: anything reachable over WiFi, Bluetooth, LoRa or USB that lets someone run code on the device, read data they shouldn't, or take control of it (for example the browser mirrors' web and WebSocket servers).
- Companion tools and pages in these repositories.
- The repositories' workflows: anything that lets a pull request or issue run code with write access.

## Out of scope

- Problems in M5Stack's own hardware, bootloaders or libraries: please report those to M5Stack or the library's maintainers.
- Findings that need physical access to an unlocked device, or a compromised computer.
- Radio tools doing what they are documented to do.
