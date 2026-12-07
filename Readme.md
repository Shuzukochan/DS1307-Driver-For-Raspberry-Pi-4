<h1 align="center">DS1307 Driver for Raspberry Pi 4</h1>

<p align="center">
  Linux kernel driver and C library for the <b>DS1307 real-time clock</b> on Raspberry Pi 4 — read and set date/time from your own programs through <code>/dev/ds1307</code>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-4-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4">
  <img src="https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/Linux-kernel%20module-FCC624?logo=linux&logoColor=black" alt="Linux kernel module">
  <img src="https://img.shields.io/badge/Bus-I%C2%B2C%200x68-555555" alt="I2C 0x68">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

---

## Table of contents

- [Overview](#overview)
- [How it works](#how-it-works)
- [Compatibility](#compatibility)
- [Wiring](#wiring)
- [Installation](#installation)
- [Library API](#library-api)
- [Example](#example)
- [Low-level ioctl interface](#low-level-ioctl-interface)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Authors](#authors)

## Overview

The project has three parts:

| Part | File | Role |
|---|---|---|
| **Kernel module** | `ds1307.c` | I²C client driver for the DS1307 at address `0x68`, exposes the character device `/dev/ds1307` |
| **Device-tree overlay** | `ds1307_module.dts` | Declares the DS1307 on the Pi's I²C-1 bus so the module binds to it |
| **User-space library** | `ds1307_library.c/.h` | Simple C functions — open, set time, read time, close |

Features:

- ⏱️ Read seconds, minutes, hours, day, month, year and day of the week
- 🔄 Copy the Raspberry Pi system time to the RTC with one call
- ✏️ Set any custom date and time
- 📦 Static library `libds1307_library.a` to link into your programs

## How it works

```mermaid
flowchart LR
    APP[Your program] --> LIB[libds1307_library.a]
    LIB -->|ioctl| DEV["/dev/ds1307"]
    DEV --> KM[ds1307.ko<br/>kernel module]
    KM -->|I²C-1 · 0x68| RTC[DS1307 RTC]
```

The kernel module converts values between decimal and the DS1307's BCD registers, so the library always works with plain integers.

## Compatibility

| | |
|---|---|
| Board | Raspberry Pi 4 |
| OS | **Raspberry Pi OS (Legacy) 32-bit — Bullseye** (tested) |
| Kernel | 32-bit kernel (`arm_64bit=0`), versions before 6.3 |
| Time zone | `setTime()` writes local time for **UTC+7** |
| Year range | 2000 – 2099 |

> [!NOTE]
> The module uses kernel APIs that changed in Linux 6.3 / 6.4 (`class_create()` and the I²C `probe()` signature). On newer kernels such as Raspberry Pi OS Bookworm, these two calls need to be updated before the module will build.

## Wiring

| Raspberry Pi 4 | DS1307 module |
|---|---|
| Pin 2 — 5 V | VCC |
| Pin 6 — GND | GND |
| Pin 3 — GPIO 2 (SDA) | SDA |
| Pin 5 — GPIO 3 (SCL) | SCL |

> [!WARNING]
> Many DS1307 modules (e.g. "Tiny RTC") have I²C pull-up resistors connected to **5 V**. Raspberry Pi GPIO pins are **3.3 V only**. Remove those pull-ups or use a level shifter — the Pi already has its own pull-ups on SDA/SCL.

## Installation

**1. Install the build tools**

```bash
sudo apt update
sudo apt install raspberrypi-kernel-headers device-tree-compiler i2c-tools git
```

**2. Enable I²C, the 32-bit kernel and the overlay** — add to `/boot/config.txt`:

```ini
dtparam=i2c_arm=on
arm_64bit=0
dtoverlay=ds1307_module
```

Do **not** also enable the built-in RTC overlay (`dtoverlay=i2c-rtc,ds1307`); it would claim the same device.

**3. Build everything**

```bash
git clone https://github.com/Shuzukochan/DS1307-Driver-For-Raspberry-Pi-4.git
cd DS1307-Driver-For-Raspberry-Pi-4
make
```

`make` produces:

| Output | Description |
|---|---|
| `ds1307.ko` | Kernel module |
| `ds1307_module.dtbo` | Device-tree overlay |
| `libds1307_library.a` | Static library for your programs |
| `ds1307_userspace_example` | Example program |

**4. Install the overlay and reboot**

```bash
sudo cp ds1307_module.dtbo /boot/overlays/
sudo reboot
```

**5. Load the module**

```bash
cd DS1307-Driver-For-Raspberry-Pi-4
sudo insmod ds1307.ko
ls -l /dev/ds1307        # the device node should now exist
```

Unload with `sudo rmmod ds1307`.

## Library API

Include the header and link against the library:

```bash
gcc yourProgram.c -L. -lds1307_library -o yourProgram
sudo ./yourProgram
```

| Function | Description |
|---|---|
| `void ds1307Open(void)` | Opens `/dev/ds1307`. Call before anything else. |
| `void setTime(void)` | Writes the current Raspberry Pi system time (UTC+7) to the RTC. |
| `void setCustom(int dayOfWeek, int day, int month, int year, int hour, int min, int sec)` | Writes a custom date/time. `dayOfWeek`: Sunday = 1 … Saturday = 7. `hour` in 24-hour format. |
| `int *getTime(int *date)` | Reads the RTC into `int date[7]` (see below) and returns the same pointer. |
| `void ds1307Close(void)` | Closes the device. Call when finished. |

`getTime()` fills the array as:

| Index | Value |
|:---:|---|
| `date[0]` | Day (1–31) |
| `date[1]` | Month (1–12) |
| `date[2]` | Year (e.g. 2024) |
| `date[3]` | Hour (0–23) |
| `date[4]` | Minute |
| `date[5]` | Second |
| `date[6]` | Day of the week (Sunday = 1) |

> [!IMPORTANT]
> Use the argument order shown above for `setCustom()` — **`dayOfWeek` first**. This is the order implemented in `ds1307_library.c`.

## Example

A minimal program that syncs the RTC with the system clock and prints the result:

```c
#include <stdio.h>
#include "ds1307_library.h"

int main(void)
{
    int date[7];

    ds1307Open();

    setTime();                                  // copy system time to the RTC
    // setCustom(7, 25, 5, 2024, 8, 40, 40);    // or: Saturday 25/05/2024 08:40:40

    getTime(date);
    printf("Date: %02d-%02d-%04d\n", date[0], date[1], date[2]);
    printf("Time: %02d:%02d:%02d\n", date[3], date[4], date[5]);
    printf("Day of week: %d\n", date[6]);

    ds1307Close();
    return 0;
}
```

The bundled `ds1307_userspace_example` does the same (output in Vietnamese) and keeps running afterwards — stop it with **Ctrl + C**:

```bash
sudo ./ds1307_userspace_example
```

## Low-level ioctl interface

The library is a thin wrapper around these `ioctl` commands on `/dev/ds1307` (magic `'m'`), defined in `ds1307_library.h`:

| Command | Direction | Data |
|---|---|---|
| `ds1307_ioctl_Read_Second` … `ds1307_ioctl_Read_Year` | Read | One `int` per field |
| `ds1307_ioctl_Get_Time` | — | Writes the system time (UTC+7) to the RTC |
| `ds1307_ioctl_Write_Data` | Write | `char[8]`: register address `0x00`, then sec, min, hour, day of week, day, month, year (decimal) |

## Troubleshooting

| Symptom | Check |
|---|---|
| `Failed to open the device` | Module not loaded (`lsmod \| grep ds1307`) or overlay not active — run `dmesg \| tail` |
| Nothing at address `0x68` | `sudo i2cdetect -y 1` should show `68`; check wiring and that I²C is enabled |
| `make` fails on kernel headers | Install `raspberrypi-kernel-headers` matching `uname -r`, and use the 32-bit kernel |
| Time is off by several hours | `setTime()` assumes UTC+7; adjust the offset in `ds1307.c` for other time zones |
| Clock resets after power loss | Check the CR2032 backup battery on the module |

## Project structure

```text
DS1307-Driver-For-Raspberry-Pi-4/
├── ds1307.c                      # Kernel module (I²C driver + /dev/ds1307)
├── ds1307_module.dts             # Device-tree overlay source
├── ds1307_module.dtbo            # Pre-built overlay
├── ds1307_library.c / .h         # User-space library
├── ds1307_userspace_example.c    # Example program
├── Makefile                      # Builds module, overlay, library and example
└── LICENSE.md
```

## Authors

Final project for the **Embedded Systems** course at HCMC University of Technology and Education.

## License

Released under the [MIT License](LICENSE.md) · © 2024 Shuzukochan
