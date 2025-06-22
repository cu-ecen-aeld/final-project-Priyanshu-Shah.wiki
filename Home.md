
---

## Target Build System

**Buildroot** will be used for building the custom embedded Linux image. The project will use Buildroot’s cross-compilation, kernel configuration, and minimal filesystem capabilities to produce an efficient, optimized bootable image for Raspberry Pi 3.

---

## Hardware Platform

- **Target Hardware**: Raspberry Pi 3 Model B
- **Camera Module**: Raspberry Pi Camera Module 3 (Sony IMX708)

We will support this hardware via:
- Buildroot’s Raspberry Pi defconfig and board support
- Enabling V4L2/libcamera in kernel config
- Adding necessary device tree overlays (`start_x=1`, `gpu_mem=128`) in `config.txt`

> 📦 We plan to **source the Raspberry Pi 3 and Camera Module 3 ourselves**. No additional hardware required from the department.

Relevant links:
- [Buildroot RPi3 support](https://elinux.org/Buildroot:Raspberry_Pi)
- [Camera Module 3 Docs](https://www.raspberrypi.com/documentation/accessories/camera.html)

---

## Open Source Projects Used

Besides the base packages in Buildroot, we may use:
- **libcamera** (for newer camera APIs)
- **v4l-utils** (for testing camera interaction)
- **mjpg-streamer** or **GStreamer** for lightweight streaming

---

## Previously Discussed Content

We will use concepts and tools discussed in lectures and labs including:
- Custom kernel and root filesystem builds via Buildroot
- Embedded shell environments (BusyBox)

---

## New Content

**Class-discussed but not used before:**
- Raspberry Pi board-specific kernel builds
- Device Tree Overlays
- Camera driver integration

**Not discussed in class yet:**
- libcamera stack
- V4L2
- Boot time optimization
- mjpg-streamer / socket-based video streaming
- Performance benchmarking vs full OS

---

## Shared Material

This is an original project. No reused work from prior semesters or other coursework will be leveraged in its final form.

---

## Source Code Organization

- **Buildroot config** and patches will be hosted at: [TBD → your GitHub repo]
- **Streaming script/application** will be hosted at: [TBD → possibly a separate repo or subdirectory]
- No additional repos currently requested.

---

## Group Overview

This is an **individual project**.

> Team project members: N/A

---

## Schedule Page

📅  [Project Timeline & Scrum Schedule](https://github.com/users/Priyanshu-Shah/projects/1/views/1)

---

