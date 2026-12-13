# GuppyScreen – Creality Development

Development repository for the Creality K1C 2025/2026 adaptation of GuppyScreen. It contains the source code, build setup, and notes for developing and testing the K1C version.

> **This is a development repository.**
>
> It is **not** an installer or an end-user release.
>
> **Important:** This repository is intended to be cloned and developed on a **development PC**, not directly on the Creality printer. The printer is the **target test device**, not the development environment.

---

## Development PC vs. Target Printer

This repository should be cloned to your **development computer**.

**Do not clone this repository directly onto the Creality printer.**

The normal workflow is:

    Development PC
        |
        +-- Clone repository
        |
        +-- Modify source code
        |
        +-- Build / cross-compile
        |
        +-- Test the resulting build
        |
        +-- Copy the required test files to the printer
        |
        +-- Test on the real hardware

The Creality printer is used as the **target device for testing**. Source code, build tools, submodules, and the normal development workflow belong on the development PC.

Transfer development builds to the K1C only for testing, following the instructions for its firmware.

---

## About This Repository

This repository provides the development environment for the K1C adaptation. It is intended for developers who need to:

- study and modify the GuppyScreen source;
- build and test changes on the K1C;
- investigate its display, framebuffer, and touchscreen behavior;
- maintain the build configuration and documentation;
- share reproducible fixes and test results.

The repository includes source code and development dependencies, so it is larger than an end-user installation package.

---

## What Is GuppyScreen?

GuppyScreen is a touchscreen interface for Klipper/Moonraker-based 3D printers. It uses LVGL for its graphical interface and communicates with the printer software to display and control printer functions.

This repository documents and develops the Creality K1C 2025/2026 adaptation. Compatibility should be judged from tests on that target and its firmware.

## Purpose of This Repository

This repository is the development base for the Creality K1C 2025/2026 adaptation of GuppyScreen. It contains the source, build setup, and notes needed to develop and test that adaptation.

The work focuses on the K1C display, touchscreen, target build, and integration with its firmware. Verify hardware-specific behavior on the K1C itself.

## What You Can Do Here

This repository can be used for many different development tasks.

### Build GuppyScreen

Developers can build GuppyScreen from source using the included development environment.

This is useful for:

- testing source changes;
- testing LVGL changes;
- testing display changes;
- testing touchscreen changes;
- testing networking changes;
- testing UI changes;
- producing development binaries.

### Investigate Printer Hardware

The repository can be used together with shell tools and a target printer to investigate the hardware environment.

Useful information includes:

- CPU and SoC information;
- Linux kernel information;
- CPU architecture;
- framebuffer devices;
- framebuffer resolution;
- framebuffer virtual resolution;
- bits per pixel;
- framebuffer stride;
- touchscreen devices;
- input event devices;
- touchscreen drivers;
- running GUI processes;
- startup services;
- filesystem layout.

The exact commands available depend on the firmware installed on the target printer.

### Develop Diagnostics

The repository can also be used to develop diagnostic tools for investigating the K1C hardware.

Examples include:

- framebuffer diagnostics;
- display diagnostics;
- input diagnostics;
- hardware identification;
- runtime testing;
- compatibility testing.

---

## What This Repository Is Not

This repository is not:

- a GuppyScreen installer;
- a Creality firmware package;
- a production release;
- a replacement for the printer firmware;
- a replacement for the printer operating system;
- a guarantee that a binary built here will run on a particular printer;
- a reason to overwrite system files without investigation.

Use only builds tested for the K1C and its documented firmware.

---

## Repository Structure

The repository contains the development source and supporting components.

- `README.md` — project overview and development guidance.
- `DEVELOPMENT.md` — development environment and build information.
- `Makefile` — project build system.
- `VERSION` — project version information.
- `src/` — main GuppyScreen application source.
- `lvgl/` — LVGL source.
- `lv_drivers/` — LVGL hardware drivers.
- `lv_touch_calibration/` — touchscreen calibration support.
- `libhv/` — networking and system-related library.
- `spdlog/` — logging library.
- `wpa_supplicant/` — wireless/networking development component.
- `assets/` — graphical assets.
- `themes/` — UI themes.
- `patches/` — development and hardware-specific patches.
- `fbinfo` — framebuffer diagnostic utility.
- `fbinfo.c` — framebuffer diagnostic utility source.
- `guppyscreen` — known-good reference binary.
- `build/` — normal development build output.
- `lv_conf.h` — LVGL configuration.
- `lv_drv_conf.h` — LVGL driver configuration.

The exact contents may evolve as development continues.

### Submodule patches

The `patches/` directory contains dependency and printer-specific changes. These patches are not applied automatically by `make`. For the K1C 2025 patch selection and application steps, see [Patch Sets for Submodules](DEVELOPMENT.md#patch-sets-for-submodules).

---

## Development Philosophy

The K1C display, framebuffer, touchscreen, and firmware behavior should be verified on the printer. Record measured settings and test hardware-specific changes before relying on them. Do not copy a configuration or binary from an unverified source.

---

## Printer Support

This repository focuses on the Creality K1C 2025/2026. Treat changes as experimental until they have been tested on the K1C.

A successful start alone is not enough. Testing should cover display stability, framebuffer behavior, touch input, startup and restart, printer communication, sleep and wake, and longer operation where practical.

## Hardware Investigation

When investigating a K1C issue, record the printer firmware, CPU and ABI, kernel, framebuffer device and format, display resolution, touchscreen device, stock GUI process, and dynamic loader when relevant.

Do not assume `/dev/fb0` is the active display or `/dev/input/event0` is the touchscreen. Verify the devices on the printer before changing configuration.

## Framebuffer and Display Development

Framebuffer behavior is one of the most important areas when adapting GuppyScreen for the K1C.

Do not assume that the framebuffer is simply a linear display surface.

Some devices may use:

- double buffering;
- virtual framebuffer heights;
- framebuffer panning;
- multiple layers;
- hardware composition;
- custom framebuffer drivers;
- display synchronization;
- vendor-specific IOCTL behavior.

For example, a framebuffer may report a physical display resolution of 800 × 480 while using a virtual framebuffer resolution of 800 × 960.

This can indicate that multiple framebuffer pages are available.

Changes involving framebuffer operations such as:

- `FBIOGET_VSCREENINFO`;
- `FBIOPUT_VSCREENINFO`;
- `FBIOPAN_DISPLAY`;
- `yoffset`;
- `virtual_yres`;
- `stride`;
- `bits_per_pixel`;

must be tested carefully on the target hardware.

---

## Touchscreen Development

Touchscreen handling is equally hardware-specific.

Touchscreen behavior depends on the K1C controller, Linux input driver, event device, coordinate system, calibration, and suspend/resume behavior. Verify these on the printer before changing input handling.

A touchscreen working during normal operation does not automatically mean that it is correct after:

- reboot;
- application restart;
- sleep;
- wake;
- firmware restart.

These scenarios should be tested when adding support.

---

## LVGL Development

GuppyScreen uses LVGL as its graphical framework.

This repository provides the development environment around the LVGL version currently used by the source tree.

When changing LVGL versions, do not assume that a newer version is a drop-in replacement.

Major LVGL changes can affect:

- object APIs;
- display APIs;
- input APIs;
- rendering;
- drivers;
- event handling;
- timers;
- memory management;
- framebuffer integration.

If testing another LVGL version, document:

1. which version was tested;
2. which source changes were required;
3. which drivers were changed;
4. whether the application built;
5. whether it started;
6. whether display output worked;
7. whether touch worked;
8. whether long-term operation worked.

---

## Building GuppyScreen

### Clone on the Development PC

Run the following commands on your **development PC**, not on the Creality printer:

    git clone --recursive https://github.com/SnorritxD/GuppyScreen-Creality-Development.git
    cd GuppyScreen-Creality-Development

If the repository was cloned without `--recursive`, initialize the submodules on the development PC with:

    git submodule update --init --recursive

The exact build requirements and development environment are documented in `DEVELOPMENT.md`.

Always read `DEVELOPMENT.md` before changing the build environment.

The normal development build is performed on the development PC using the project's `Makefile`.

After a successful build, the resulting development binary can be transferred to the target printer for hardware testing. Do not treat the printer itself as the normal build environment.

---

## Build Environment

The project may require a cross-compilation toolchain when building for Creality printer hardware.

The correct compiler depends on the architecture of the target printer.

For example, the Creality K1C 2025/2026 development environment uses a MIPS little-endian target.

Do not select a compiler based only on the word "MIPS".

The following properties matter:

- architecture;
- endianess;
- ABI;
- CPU instruction set;
- floating-point ABI;
- dynamic loader;
- libc compatibility.

A binary can successfully compile while still being completely incompatible with the target printer.

---

## Testing on a Printer

A development binary should be built on the **development PC** and then tested on the actual target hardware.

The printer is a **test target**, not the normal place to clone the repository or perform the full development build.

Before testing:

1. Confirm the printer is a K1C 2025/2026.
2. Record its firmware version.
3. Record the CPU architecture.
4. Record the framebuffer configuration.
5. Record the touchscreen configuration.
6. Record the stock GUI process and service.
7. Make a backup of anything that may be changed.
8. Keep a known-good recovery method available.

Never assume that a development binary is safe simply because it builds successfully.

---

## Local and Simulator Development

Local development and simulation can be used for UI and application development where possible.

This is useful for:

- UI changes;
- layout changes;
- themes;
- application logic;
- debugging source code.

However, local simulation does not reproduce every hardware-specific behavior.

It may not reproduce:

- Creality framebuffer drivers;
- hardware framebuffer synchronization;
- touchscreen drivers;
- vendor-specific display layers;
- suspend/resume behavior;
- target CPU architecture;
- target Linux kernel behavior.

Hardware testing remains necessary for hardware-specific changes.

---

## Configuration

Runtime configuration such as `guppyconfig.json` may be generated or maintained outside the source tree depending on the target installation.

Do not commit:

- personal runtime configuration;
- credentials;
- passwords;
- API keys;
- private network information;
- machine-specific secrets.

Development configuration and production runtime configuration should remain separate.

---

## Important Safety Notes

This repository is intended for development.

When working directly on a Creality printer:

### Always Keep a Recovery Path

Before modifying system files:

- make backups;
- record the original state;
- understand how to restore it;
- avoid deleting original firmware files;
- avoid overwriting files unnecessarily.

### Never Blindly Disable the Stock GUI

A printer may depend on vendor startup services for:

- display initialization;
- touchscreen initialization;
- hardware services;
- printer control;
- system integration.

If a stock service must be disabled during testing, document exactly what was changed and how to restore it.

### Never Assume a Binary Is Compatible

A binary compiled for one architecture or ABI may not run on another.

### Do Not Start With Destructive Changes

Start with:

- diagnostics;
- read-only inspection;
- backups;
- isolated tests.

---

## Known-Good Reference Binary

The root-level `guppyscreen` file is retained as a known-good development reference.

It is **not normal build output**.

Normal development output belongs under `build/`.

The reference binary exists so developers can:

- compare behavior;
- compare file hashes;
- verify whether a new build differs;
- test regressions;
- preserve a known working point.

Do not replace the reference binary merely because a new build was created.

If the reference binary is intentionally replaced, document why.

---

## Recommended K1C Development Workflow

1. Record the K1C firmware and relevant hardware details.
2. Preserve a known-good copy and recovery path before changing printer files.
3. Build GuppyScreen on the development PC using the instructions in `DEVELOPMENT.md`.
4. Test display output, touch input, printer communication, restart, and sleep/wake behavior on the K1C.
5. Record what was tested and the exact source commit used for the build.

Change one area at a time where practical so failures are easier to trace.

## Contributing

Contributions are welcome.

Useful contributions include:

- K1C display and framebuffer fixes;
- K1C touchscreen fixes;
- LVGL compatibility work;
- UI improvements;
- performance improvements;
- diagnostic tools;
- documentation;
- build improvements;
- reproducible bug reports;
- hardware research.

For K1C changes, include the firmware version and describe the behavior tested.

---

## Pull Requests

A good pull request should explain:

### What changed?

Describe the actual change.

### Why was it necessary?

Explain the problem it solves.

### Which K1C firmware versions were tested?

Include them when known.

### How was it tested?

Describe the tests that were actually performed.

For example:

- Build: Pass
- Application startup: Pass
- Display: Pass
- Touch: Pass
- Reboot: Pass
- Sleep/wake: Pass
- Long-running test: Pass

If something was not tested, say so.

Do not claim compatibility that has not been tested.

---

## Reporting Problems

When reporting a problem, provide as much useful information as possible.

At minimum, provide:

- Printer model;
- firmware version;
- SoC;
- architecture;
- GuppyScreen version or commit;
- LVGL version;
- framebuffer;
- touch device;
- problem description;
- expected behavior;
- actual behavior;
- steps to reproduce.

Where possible, also include relevant diagnostics.

A photo or video can be extremely useful for display problems.

For framebuffer problems, include relevant framebuffer information.

For touchscreen problems, include the input-device information.

---

## K1C Distribution Repository

The Development repository contains source code and build work. The separate [GuppyScreen-K1C-2025 repository](https://github.com/SnorritxD/GuppyScreen-K1C-2025) contains the K1C installation and distribution files.

Only publish a binary there after testing it on the K1C. Record both the exact Development commit and the binary SHA-256 in [BINARY_PROVENANCE.md](https://github.com/SnorritxD/GuppyScreen-K1C-2025/blob/main/BINARY_PROVENANCE.md) so the released file can be traced to its source.

## Project Status

This is an active development repository for the K1C 2025/2026 adaptation. Treat changes as experimental until they have been tested on the printer and the tested firmware version is documented.

## Credits

This development repository builds on the original [GuppyScreen project](https://github.com/ballaswag/guppyscreen).

Credit goes to its developers and contributors, the authors of LVGL and other included libraries, and community members who test this K1C adaptation and share fixes and documentation.

---

## License

<<<<<<< HEAD
The root [LICENSE](LICENSE) contains the GNU GPL-3.0 text and applies to GuppyScreen-derived application code. It does not assign one blanket license to every original note, script, or other file in this repository.
=======
GuppyScreen-derived application source is licensed under GNU GPL-3.0. The complete text is in [LICENSES/GPL-3.0.txt](LICENSES/GPL-3.0.txt). This notice applies to GuppyScreen-derived code; it does not assign one blanket license to every original note, script, or other file in this repository.
>>>>>>> 3af8221 (Update K1C config, websocket/print panel tweaks, Makefile and README)

Third-party components retain their own licenses. See [LICENSES/THIRD_PARTY_NOTICES.md](LICENSES/THIRD_PARTY_NOTICES.md) for the component map and [LICENSES/third-party/](LICENSES/third-party/) for collected license texts. Preserve the upstream copyright and license notices when modifying or redistributing source.

## Final Note

Develop on the PC, test on the Creality K1C, and document the result. Keep the published executable traceable to the exact Development source commit.
