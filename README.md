# Gemini-Project-Name-CPU-V
This Project Is 100% Make From Gemini I Am Just The Tools Of Them I Gave Them Idea And Let Him Make Code I Just Copy Paste To App Maker Studio ( Skectware Pro)
# Gemini Word
## Overview

**com.gemini.cpuv** is a lightweight, low-level Android hardware monitoring application designed to read granular real-time system metrics directly from the kernel interface and native APIs. Built with a pure programmatic UI architecture and native C integration via JNI.

## Key Features

* **CPU Bus & Frequency Checker:** Tracks individual core frequencies (Core 0 to Core 7) directly via `/sys/devices/system/cpu/`.
* **RAM & ZRAM Monitor:** Displays real-time physical RAM utilization alongside ZRAM total/used memory directly read through native sysfs (`/sys/block/zram0/`).
* **Disk & Mount Flags Inspector:** Reports internal storage allocation (`StatFs`) and active system mount flags using shell execution pipelines.
* **Battery Diagnostics:** Reads real-time voltage, current draw (mA/s), computed power output (Watts), and thermal status.
* **Network & Bandwidth Checker:** Inspects active WiFi link speeds, operating frequencies (2.4GHz, 5GHz AC/AX, 6GHz), and cellular data status.
* **Dynamic Progress Indicators:** Auto-coloring status bars with state thresholds (Green `< 60%`, Yellow `>= 60%`, Red `>= 80%`).

## Architecture & Technical Stack

* **Package Name:** `com.gemini.cpuv`
* **Target Device Architecture:** `arm64-v8a` (Tested on Samsung Galaxy A55 5G)
* **Languages:** Pure Java (Android SDK) + C (JNI)
* **UI Framework:** Material CardView, ScrollView, and Programmatic Dynamic Layouts (Zero XML drag-and-drop elements)
* **Native Module:** `libgemini_sys.so` compiled via Clang/NDK in Termux

## Native Compilation (Termux)

To compile the native C module manually:

```bash
pkg install clang
clang -shared -fPIC -I. -o libgemini_sys.so gemini_sys.c
