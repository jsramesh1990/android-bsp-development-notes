# Android BSP Development Notes 

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Android Version](https://img.shields.io/badge/Android-14%20%7C%2013%20%7C%2012%20%7C%2011-green.svg)](https://source.android.com/)
[![BSP Layer](https://img.shields.io/badge/BSP-Device%20Tree%20%7C%20Kernel%20%7C%20HAL-red.svg)](https://source.android.com/docs/setup/build/devices)
[![SoC Support](https://img.shields.io/badge/SoC-Qualcomm%20%7C%20MediaTek%20%7C%20Rockchip%20%7C%20Allwinner-yellow.svg)]()

> **"A Board Support Package is the bridge between Android framework and your hardware. Build it right, or watch your device bootloop into oblivion."** — Embedded Systems Proverb

---

##  Table of Contents
1. [What is Android BSP? (Definitions)](#what-is-android-bsp-definitions)
2. [Why Do We Need BSP?](#why-do-we-need-bsp)
3. [BSP Architecture Overview](#bsp-architecture-overview)
4. [Complete Block Diagram](#complete-block-diagram)
5. [BSP Components Deep Dive](#bsp-components-deep-dive)
6. [Working Flow - From Power On to Home Screen](#working-flow---from-power-on-to-home-screen)
7. [Device Tree Deep Dive](#device-tree-deep-dive)
8. [Kernel Configuration & Drivers](#kernel-configuration--drivers)
9. [HAL Implementation](#hal-implementation)
10. [Vendor Partitions (Vendor, OEM, Product)](#vendor-partitions-vendor-oem-product)
11. [Build System (Soong, Android.bp, Android.mk)](#build-system-soong-androidbp-androidmk)
12. [Common BSP Development Tasks](#common-bsp-development-tasks)
13. [Debugging BSP Issues](#debugging-bsp-issues)
14. [Interview Preparation](#interview-preparation)
15. [Quick Reference Cards](#quick-reference-cards)

---

# What is Android BSP? (Definitions)

## Core Terminology

| Term | Definition |
|------|------------|
| **BSP (Board Support Package)** | A collection of software components that enable Android to run on specific hardware (SoC, peripherals, sensors). |
| **SoC (System on Chip)** | The main chip containing CPU, GPU, DSP, memory controller, and peripherals (e.g., Qualcomm Snapdragon, MediaTek Dimensity). |
| **Device Tree** | A data structure describing hardware components, passed from bootloader to kernel. |
| **HAL (Hardware Abstraction Layer)** | Interface between Android framework and kernel drivers. Standardized for camera, audio, GPS, etc. |
| **Vendor Image** | A partition containing device-specific libraries, binaries, and configurations. |
| **Kernel Module** | Dynamically loadable code that adds hardware support. |
| **init.rc** | Android's initialization script running after kernel boot. |
| **Treble** | Project Treble - separation of vendor implementation from Android framework. |
| **VNDK (Vendor Native Development Kit)** | Set of libraries for vendor modules, ensuring framework independence. |
| **SePolicy (SELinux)** | Security policies controlling hardware access from Android services. |

## BSP Layers Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ANDROID BSP STACK                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    Android Framework (AOSP)                           │  │
│  │  Apps | System Services | Java API | Native Services                  │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                         HIDL / AIDL HAL                               │  │
│  │  Camera HAL | Audio HAL | GPS HAL | Sensors HAL | WiFi HAL          │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    Linux Kernel + Drivers                             │  │
│  │  Display | Input | USB | I2C | SPI | GPIO | DMA                      │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                         Bootloader                                    │  │
│  │  U-Boot | Lk | ABL | Little Kernel                                   │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    │                                         │
│                                    ▼                                         │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                          Hardware                                     │  │
│  │  SoC | RAM | Storage | Display | Camera | Sensors                    │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Why Do We Need BSP?

## The Problem Without BSP

```
┌─────────────────────────────────────────────────────────────────┐
│                    WITHOUT BSP                                   │
├─────────────────────────────────────────────────────────────────┤
│  Android Framework                                               │
│         │                                                        │
│         ▼                                                        │
│  "I need to read from sensor"                                   │
│         │                                                        │
│         ▼                                                        │
│  ??? How to talk to I2C? ???                                    │
│         │                                                        │
│         ▼                                                        │
│  Code for EVERY hardware variation!                             │
│         │                                                        │
│         ▼                                                        │
│  Result: 10,000+ device-specific ifdefs in framework           │
│         │                                                        │
│         ▼                                                        │
│  "This is impossible to maintain!" 😱                           │
└─────────────────────────────────────────────────────────────────┘
```

## The Solution With BSP

```
┌─────────────────────────────────────────────────────────────────┐
│                    WITH BSP                                      │
├─────────────────────────────────────────────────────────────────┤
│  Android Framework (100% generic, no hardware dependencies)    │
│         │                                                        │
│         ▼                                                        │
│  HAL Interface (Camera, Audio, Sensors - standardized)         │
│         │                                                        │
│         ▼                                                        │
│  Vendor HAL Implementation (Device-specific, isolated)         │
│         │                                                        │
│         ▼                                                        │
│  Kernel Drivers (Standard Linux interface)                     │
│         │                                                        │
│         ▼                                                        │
│  Hardware                                                       │
│                                                                 │
│  Result: One framework supports ALL devices! 🎉                │
└─────────────────────────────────────────────────────────────────┘
```

## Key Benefits

| Benefit | Explanation |
|---------|-------------|
| **Hardware Abstraction** | Framework doesn't need to know I2C, SPI, or register details |
| **Vendor Isolation** | Each vendor's code stays in vendor partition, not framework |
| **Independent Updates** | Framework updates don't break vendor HAL (Treble) |
| **Multiple Devices** | Same Android source builds for hundreds of devices |
| **Closed Source** | Vendors can keep driver source closed (binary blobs) |
| **Certification** | CTS/VTS tests pass without exposing vendor code |

---

# BSP Architecture Overview

## Project Treble Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PROJECT TREBLE ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                    SYSTEM IMAGE (Google/ODM)                        │     │
│  │  Android Framework | System Services | Java Libraries             │     │
│  │  Can be updated independently via OTA                             │     │
│  └────────────────────────────┬───────────────────────────────────────┘     │
│                               │                                             │
│                               │ HIDL/AIDL Interface                        │
│                               │ (Stable ABI boundary)                      │
│                               ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                    VENDOR IMAGE (SoC Vendor)                        │     │
│  │  HAL Implementations | Kernel Modules | Firmware | Config         │     │
│  │  Stable across Android version upgrades                            │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                               │                                             │
│                               │ Standard Linux Kernel API                  │
│                               ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                        KERNEL                                        │     │
│  │  Device Drivers (Display, Audio, Camera, Sensors)                 │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                               │                                             │
│                               │ Hardware Register Access                    │
│                               ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                        HARDWARE                                      │     │
│  │  SoC | Memory | Storage | Peripherals                              │     │
│  └────────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Partition Layout (Treble-compliant)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PARTITION LAYOUT                              │
├─────────────────────────────────────────────────────────────────┤
│  bootloader      - First stage bootloader                       │
│  vbmeta          - Verified boot metadata                       │
│  boot            - Kernel + ramdisk (initramfs)                 │
│  system          - Android framework (read-only)                │
│  system_ext      - Extended system components                   │
│  vendor          - Vendor HAL, kernel modules, firmware         │
│  product         - Product-specific overlays                     │
│  odm             - ODM customizations (optional)                 │
│  userdata        - User apps and data                           │
│  cache           - Temporary files                              │
│  metadata        - Encryption metadata, rollback info           │
│  misc            - Misc system data                             │
└─────────────────────────────────────────────────────────────────┘
```

---

# Complete Block Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              ANDROID BSP COMPLETE ARCHITECTURE                                    │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘

                                           ┌─────────────────────┐
                                           │   Android Apps      │
                                           │  (Java/Kotlin)      │
                                           └──────────┬──────────┘
                                                      │
                                           ┌──────────▼──────────┐
                                           │ Framework Services  │
                                           │ (AMS, WMS, PMS)     │
                                           └──────────┬──────────┘
                                                      │
                          ┌───────────────────────────┼───────────────────────────┐
                          │                           │                           │
                          ▼                           ▼                           ▼
              ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
              │   Camera Service    │    │    Audio Service    │    │   Sensor Service    │
              │   (Camera2 API)     │    │   (AudioFlinger)    │    │  (SensorManager)    │
              └──────────┬──────────┘    └──────────┬──────────┘    └──────────┬──────────┘
                         │                          │                          │
                         ▼                          ▼                          ▼
              ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
              │   Camera HAL (HIDL) │    │   Audio HAL (HIDL)  │    │  Sensors HAL (HIDL) │
              │   ICameraProvider   │    │   IDeviceFactory    │    │  ISensors (AIDL)    │
              └──────────┬──────────┘    └──────────┬──────────┘    └──────────┬──────────┘
                         │                          │                          │
                         └──────────────────────────┼──────────────────────────┘
                                                    │
                                         ┌──────────▼──────────┐
                                         │   Linux Kernel      │
                                         │                     │
                    ┌────────────────────┼────────────────────┼────────────────────┐
                    │                    │                    │                    │
                    ▼                    ▼                    ▼                    ▼
         ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
         │  Camera Driver   │  │   Audio Driver   │  │  Sensor Driver   │  │   Display Driver │
         │  (V4L2)          │  │   (ALSA)         │  │  (IIO/Input)     │  │   (DRM/KMS)      │
         └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
                  │                     │                     │                     │
                  └─────────────────────┼─────────────────────┼─────────────────────┘
                                        │                     │
                                        ▼                     ▼
                              ┌──────────────────┐  ┌──────────────────┐
                              │   I2C / SPI      │  │    MIPI CSI/DSI  │
                              │   Controller     │  │    Controller    │
                              └────────┬─────────┘  └────────┬─────────┘
                                       │                     │
                                       ▼                     ▼
                              ┌──────────────────┐  ┌──────────────────┐
                              │   Physical       │  │   Physical       │
                              │   Sensors        │  │   Camera Sensor  │
                              └──────────────────┘  └──────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    BOOT FLOW                                                     │
├─────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                  │
│  Power On → Boot ROM → Bootloader → Kernel → init (PID 1) → init.rc → Zygote → System Server   │
│                │           │          │          │           │                                   │
│                │           │          │          │           └─→ Start core services           │
│                │           │          │          └─→ Parse init scripts                        │
│                │           │          └─→ Load device tree, drivers                            │
│                │           └─→ Load kernel, dtb                                                 │
│                └─→ Load bootloader from eMMC                                                    │
│                                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

# BSP Components Deep Dive

## 1. Bootloader

### 📚 Definition
The **bootloader** is the first code executed after power-on. It initializes basic hardware (DDR, clocks, storage) and loads the kernel.

### 📝 Common Bootloaders

| Bootloader | Used By | Features |
|------------|---------|----------|
| **U-Boot** | Rockchip, Allwinner, TI | Most common, extensive hardware support |
| **LK (Little Kernel)** | Qualcomm (old), MediaTek | Fast boot, used in Android boot flow |
| **ABL (Android Bootloader)** | Qualcomm (modern) | Supports Android Verified Boot (AVB) |
| **TianoCore/EDK II** | Intel, some ARM servers | UEFI compliant |

### 📋 U-Boot Commands
```bash
# Common U-Boot commands
printenv                 # Show all environment variables
setenv bootargs console=ttyS0,115200   # Set kernel boot arguments
saveenv                  # Save environment to storage
bootm 0x41000000         # Boot kernel from memory address
fastboot 0               # Enter fastboot mode
mmc list                 # List MMC devices
fatload mmc 0:1 0x41000000 Image   # Load kernel from FAT partition
```

### 📝 Bootloader Flow
```
Power ON
    │
    ▼
Boot ROM (Mask ROM)
    │   - Minimal hardware init (PLL, SRAM)
    │   - Load first stage bootloader from eMMC/SD/UART
    ▼
First Stage Bootloader (SPL/Tiny)
    │   - Initialize DDR (critical!)
    │   - Load second stage bootloader
    ▼
Second Stage Bootloader (U-Boot/LK)
    │   - Parse partition table
    │   - Load kernel and device tree
    │   - Pass bootargs to kernel
    ▼
Kernel
```

---

## 2. Device Tree

### 📚 Definition
**Device Tree** is a data structure describing hardware components (I2C devices, SPI, GPIOs, interrupts, memory maps) to the kernel. It replaces hardcoded platform data.

### 📝 Device Tree Syntax (DTS)

```dts
// device-tree/myboard.dts
/dts-v1/;

#include <dt-bindings/gpio/gpio.h>
#include <dt-bindings/interrupt-controller/irq.h>
#include "soc.dtsi"  // SoC base definitions

/ {
    model = "My Custom Board";
    compatible = "mycompany,myboard", "soc-vendor,soc-model";
    
    chosen {
        bootargs = "console=ttyS0,115200 earlyprintk";
        stdout-path = "serial0:115200n8";
    };
    
    memory@40000000 {
        device_type = "memory";
        reg = <0x40000000 0x80000000>;  // 2GB at 0x40000000
    };
    
    // I2C Controller
    i2c1: i2c@12340000 {
        compatible = "vendor,i2c-controller";
        reg = <0x12340000 0x1000>;
        interrupts = <GIC_SPI 123 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&clk I2C1_CLK>;
        status = "okay";
        
        // I2C device (e.g., touchscreen)
        touchscreen@38 {
            compatible = "edt,edt-ft5x06";
            reg = <0x38>;
            interrupt-parent = <&gpio3>;
            interrupts = <19 IRQ_TYPE_EDGE_FALLING>;
            reset-gpios = <&gpio4 5 GPIO_ACTIVE_LOW>;
        };
    };
    
    // GPIO Keys
    gpio-keys {
        compatible = "gpio-keys";
        
        power-key {
            label = "Power Button";
            gpios = <&gpio1 24 GPIO_ACTIVE_LOW>;
            linux,code = <KEY_POWER>;
            debounce-interval = <10>;
        };
        
        volume-up {
            label = "Volume Up";
            gpios = <&gpio1 25 GPIO_ACTIVE_LOW>;
            linux,code = <KEY_VOLUMEUP>;
        };
    };
    
    // Display Panel
    panel {
        compatible = "boe,otm1901a";
        backlight = <&backlight>;
        
        port {
            panel_in: endpoint {
                remote-endpoint = <&dsi_out>;
            };
        };
    };
    
    // Backlight
    backlight: pwm-backlight {
        compatible = "pwm-backlight";
        pwms = <&pwm1 0 50000>;
        brightness-levels = <0 10 20 30 50 70 100>;
        default-brightness-level = <4>;
    };
};
```

### 📝 Device Tree Overlays
```dts
// Overlay for adding a sensor
/dts-v1/;
/plugin/;

&i2c1 {
    status = "okay";
    
    accelerometer@1d {
        compatible = "st,lis3dh";
        reg = <0x1d>;
        interrupt-parent = <&gpio3>;
        interrupts = <20 IRQ_TYPE_EDGE_RISING>;
    };
};
```

### 📋 Compiling Device Tree
```bash
# Compile DTS to DTB (Device Tree Blob)
dtc -I dts -O dtb -o myboard.dtb myboard.dts

# Decompile DTB to DTS
dtc -I dtb -O dts -o myboard.dts myboard.dtb

# Check for errors
dtc -I dts -O dtb myboard.dts -o /dev/null -Werror
```

---

## 3. Kernel Configuration

### 📝 Kernel Defconfig
```bash
# Kernel config for Android
cd kernel
make ARCH=arm64 myboard_defconfig

# Enable common Android features
CONFIG_ANDROID_BINDER_IPC=y        # Binder for IPC
CONFIG_ANDROID_BINDERFS=y
CONFIG_ANDROID_VENDOR_OEM_DATA=y
CONFIG_ASHMEM=y                     # Anonymous shared memory
CONFIG_ION=y                        # DMA buffer allocator

# Enable hardware support
CONFIG_DRM=y                        # Display
CONFIG_DRM_PANEL_SIMPLE=y
CONFIG_DRM_MSM=y                    # Qualcomm display
CONFIG_I2C=y
CONFIG_SPI=y
CONFIG_SND_SOC=y                    # Audio
CONFIG_INPUT_TOUCHSCREEN=y
CONFIG_TOUCHSCREEN_FT5X06=y

# Enable filesystems
CONFIG_EXT4_FS=y
CONFIG_F2FS_FS=y
CONFIG_SQUASHFS=y

# Debug options (for development)
CONFIG_DEBUG_FS=y
CONFIG_DYNAMIC_DEBUG=y
CONFIG_KGDB=y
```

### 📋 Building Kernel
```bash
# Build kernel
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-android-
make myboard_defconfig
make -j$(nproc) Image.gz dtbs

# Build kernel modules
make modules
make INSTALL_MOD_STRIP=1 INSTALL_MOD_PATH=../vendor_kernel_modules modules_install

# Output
# arch/arm64/boot/Image.gz       - Compressed kernel
# arch/arm64/boot/dts/myboard.dtb - Device tree blob
```

---

## 4. HAL Implementation

### 📚 Definition
**HAL (Hardware Abstraction Layer)** is the interface between Android framework and kernel drivers. Each hardware subsystem (camera, audio, sensors) has its own HAL.

### 📝 HAL Types

| HAL Type | Description | Example |
|----------|-------------|---------|
| **HIDL** (Legacy) | C++ interface, stable ABI (Android 8-12) | `android.hardware.camera@2.0` |
| **AIDL** (Modern) | Stable AIDL (Android 12+) | `android.hardware.camera.provider` |
| **Passthrough HAL** | Same process as client | Legacy sensors, GNSS |
| **Binderized HAL** | Separate process, isolated | Camera, Audio, DRM |

### 📝 AIDL HAL Example (Sensors)

```aidl
// android/hardware/sensors/ISensors.aidl
package android.hardware.sensors;

@VintfStability
interface ISensors {
    // Initialize sensors
    const int OPERATION_SUCCESS = 0;
    const int OPERATION_NOT_SUPPORTED = -1;
    
    // Get list of available sensors
    SensorInfo[] getSensorsList();
    
    // Enable/Disable sensor
    int enable(int sensorHandle, boolean enable);
    
    // Set sensor rate (microseconds)
    int setOperationMode(int operationMode);
    int batch(int sensorHandle, int64_t samplingPeriodNs,
              int64_t maxReportLatencyNs);
    
    // Flush sensor events
    int flush(int sensorHandle);
    
    // Register for events
    oneway void onEvents(in Event[] events);
}
```

### 📝 HIDL HAL Example (GPS)

```hal
// android/hardware/gnss/1.0/IGnss.hal
package android.hardware.gnss@1.0;

interface IGnss {
    // Start/Stop GPS
    bool start();
    bool stop();
    
    // Set position mode
    bool setPositionMode(int mode, int recurrence, 
                         int minInterval, int preferredAccuracy,
                         int preferredTime);
    
    // Inject time
    bool injectTime(int64_t timeMs, int64_t timeReferenceMs,
                    int uncertaintyMs);
    
    // Callback interface
    interface IGnssCallback {
        oneway void gnssLocationCb(in GnssLocation location);
        oneway void gnssStatusCb(in GnssStatusValue status);
        oneway void gnssSvStatusCb(in GnssSvStatus svStatus);
        oneway void gnssNmeaCb(int64_t timestamp, in string nmea);
    };
};
```

### 📝 HAL Implementation Skeleton

```c
// sensors_hal.cpp
#include <android/hardware/sensors/ISensors.h>
#include <log/log.h>
#include <vector>

using ::android::hardware::sensors::V1_0::ISensors;
using ::android::hardware::sensors::V1_0::Result;
using ::android::hardware::sensors::V1_0::SensorInfo;

class SensorsHal : public ISensors {
public:
    SensorsHal() {
        // Initialize hardware drivers
        init_sensors();
    }
    
    // ISensors interface implementation
    Return<void> getSensorsList(getSensorsList_cb _hidl_cb) override {
        std::vector<SensorInfo> sensors;
        
        // Accelerometer
        SensorInfo accel;
        accel.sensorHandle = 0;
        accel.name = "Accelerometer";
        accel.vendor = "STMicroelectronics";
        accel.version = 1;
        accel.type = SensorType::ACCELEROMETER;
        accel.maxRange = 156.0f;
        accel.resolution = 0.01f;
        accel.power = 0.5f;
        accel.minDelay = 10000;  // 10ms
        sensors.push_back(accel);
        
        // Gyroscope
        SensorInfo gyro;
        gyro.sensorHandle = 1;
        gyro.name = "Gyroscope";
        gyro.type = SensorType::GYROSCOPE;
        // ... fill other fields
        sensors.push_back(gyro);
        
        _hidl_cb(Result::OK, sensors);
        return Void();
    }
    
    Return<Result> enable(int32_t sensorHandle, bool enable) override {
        if (enable) {
            // Power on sensor
            int ret = sensor_power_on(sensorHandle);
            if (ret < 0) return Result::BAD_VALUE;
            
            // Start reading thread
            start_sensor_thread(sensorHandle);
        } else {
            // Power off sensor
            sensor_power_off(sensorHandle);
            stop_sensor_thread(sensorHandle);
        }
        return Result::OK;
    }
    
    Return<Result> batch(int32_t sensorHandle, int64_t samplingPeriodNs,
                         int64_t maxReportLatencyNs) override {
        // Configure sensor sample rate
        uint32_t rate_hz = 1000000000 / samplingPeriodNs;
        sensor_set_rate(sensorHandle, rate_hz);
        return Result::OK;
    }
    
private:
    void read_sensor_data(int sensorHandle) {
        // Read from kernel driver
        struct sensor_event ev;
        int fd = open("/dev/sensor", O_RDONLY);
        if (fd >= 0) {
            read(fd, &ev, sizeof(ev));
            close(fd);
            
            // Convert to HAL event and send to framework
            Event hal_event;
            hal_event.sensorHandle = sensorHandle;
            hal_event.timestamp = ev.timestamp;
            hal_event.u.vec3.x = ev.x;
            hal_event.u.vec3.y = ev.y;
            hal_event.u.vec3.z = ev.z;
            
            // Send via callback
            mCallback->onEvents({hal_event});
        }
    }
    
    std::shared_ptr<ISensorsCallback> mCallback;
};
```

---

## 5. Vendor Partitions

### 📁 Directory Structure

```
vendor/
├── mycompany/
│   ├── mydevice/
│   │   ├── Android.bp              # Build file
│   │   ├── BoardConfig.mk          # Board configuration
│   │   ├── device.mk               # Device makefile
│   │   ├── manifest.xml            # HAL manifest
│   │   ├── sepolicy/               # SELinux policies
│   │   │   ├── file_contexts
│   │   │   ├── genfs_contexts
│   │   │   ├── property_contexts
│   │   │   └── vendor.te
│   │   ├── rootdir/                # Root filesystem additions
│   │   │   ├── init.mydevice.rc
│   │   │   └── fstab.mydevice
│   │   ├── overlay/                # Framework overlays
│   │   │   └── framework-res/
│   │   ├── firmware/               # Firmware blobs
│   │   │   ├── wifi/
│   │   │   ├── bt/
│   │   │   └── dsp/
│   │   ├── libs/                   # Vendor libraries
│   │   ├── bin/                    # Vendor binaries
│   │   └── modules/                # Kernel modules
```

### 📝 BoardConfig.mk

```makefile
# BoardConfig.mk
TARGET_ARCH := arm64
TARGET_ARCH_VARIANT := armv8-a
TARGET_CPU_ABI := arm64-v8a
TARGET_CPU_VARIANT := cortex-a76

TARGET_BOARD_PLATFORM := my_soc
TARGET_BOARD_PLATFORM_GPU := mali-g78

# Bootloader
TARGET_NO_BOOTLOADER := true
TARGET_BOOTLOADER_BOARD_NAME := myboard

# Kernel
BOARD_KERNEL_BASE := 0x40000000
BOARD_KERNEL_PAGESIZE := 2048
TARGET_PREBUILT_KERNEL := device/mycompany/mydevice/Image.gz
BOARD_PREBUILT_DTBO_IMAGE := device/mycompany/mydevice/dtbo.img

# Partitions
BOARD_BOOTIMAGE_PARTITION_SIZE := 0x5000000
BOARD_SYSTEMIMAGE_PARTITION_SIZE := 0x80000000
BOARD_VENDORIMAGE_PARTITION_SIZE := 0x40000000
BOARD_USERDATAIMAGE_PARTITION_SIZE := 0x200000000

# Filesystems
BOARD_SYSTEMIMAGE_FILE_SYSTEM_TYPE := ext4
BOARD_VENDORIMAGE_FILE_SYSTEM_TYPE := ext4
TARGET_USERIMAGES_USE_EXT4 := true

# SePolicy
BOARD_SEPOLICY_DIRS += device/mycompany/mydevice/sepolicy
BOARD_SEPOLICY_VERS := 30.0

# Treble
BOARD_VNDK_VERSION := current
PRODUCT_FULL_TREBLE_OVERRIDE := true
BOARD_VNDK_RUNTIME_DISABLE := false

# Verified Boot
BOARD_AVB_ENABLE := true
BOARD_AVB_MAKE_VBMETA_IMAGE_ARGS += --flags 3
```

### 📝 device.mk

```makefile
# device.mk
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/aosp_base_telephony.mk)

# Product name
PRODUCT_NAME := mydevice
PRODUCT_DEVICE := mydevice
PRODUCT_BRAND := MyCompany
PRODUCT_MODEL := MyDevice 2026
PRODUCT_MANUFACTURER := MyCompany

# API level
PRODUCT_SHIPPING_API_LEVEL := 33

# Vendor HALs
PRODUCT_PACKAGES += \
    android.hardware.camera.provider@2.7-service_64 \
    android.hardware.sensors@2.1-service \
    android.hardware.wifi@1.0-service \
    android.hardware.gnss@2.1-service \
    android.hardware.audio.service

# Kernel modules
PRODUCT_PACKAGES += \
    btusb.ko \
    wlan.ko \
    sensor.ko

# Vendor libraries
PRODUCT_PACKAGES += \
    libsensorhal \
    libcamerahal \
    libgpshal

# Proprietary blobs (from vendor)
PRODUCT_COPY_FILES += \
    device/mycompany/mydevice/firmware/wlan/firmware.bin:$(TARGET_COPY_OUT_VENDOR)/firmware/wlan/firmware.bin \
    device/mycompany/mydevice/firmware/bt/bt_firmware.bin:$(TARGET_COPY_OUT_VENDOR)/firmware/bt/bt_firmware.bin

# Init scripts
PRODUCT_COPY_FILES += \
    device/mycompany/mydevice/rootdir/init.mydevice.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/init.mydevice.rc \
    device/mycompany/mydevice/rootdir/fstab.mydevice:$(TARGET_COPY_OUT_VENDOR)/etc/fstab.mydevice

# Overlay
DEVICE_PACKAGE_OVERLAYS += device/mycompany/mydevice/overlay

# SePolicy
PRODUCT_SEPOLICY := device/mycompany/mydevice/sepolicy

# Permissions
PRODUCT_COPY_FILES += \
    device/mycompany/mydevice/permissions/android.hardware.sensor.accelerometer.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.sensor.accelerometer.xml

# Properties
PRODUCT_PROPERTY_OVERRIDES += \
    ro.soc.manufacturer=mycompany \
    ro.soc.model=mysoc \
    ro.vendor.build.fingerprint=MyCompany/mydevice/mydevice:14/UP1A.123456/123456:userdebug/test-keys
```

### 📝 init.rc Script

```rc
# init.mydevice.rc

on early-init
    # Set permissions for kernel-related nodes
    chmod 0660 /dev/sensor
    chown system system /dev/sensor
    
on init
    # Create vendor directories
    mkdir /vendor/firmware 0771 system system
    mkdir /vendor/data 0771 system system
    
    # Set permissions for hardware access
    chown system graphics /sys/class/graphics/fb0
    chmod 0660 /sys/class/graphics/fb0

on boot
    # Start vendor HAL services
    start cameraserver
    start audioserver
    start sensorservice
    
    # Load kernel modules
    insmod /vendor/lib/modules/wlan.ko
    insmod /vendor/lib/modules/btusb.ko

# Service definitions
service sensors-hal /vendor/bin/hw/android.hardware.sensors@2.1-service
    class hal
    user system
    group system
    capabilities BLOCK_SUSPEND

service wpa_supplicant /vendor/bin/hw/wpa_supplicant \
    -O/data/misc/wifi/sockets \
    -puse_p2p_group_interface=1 \
    -ip2p0 \
    -g@android:wpa_wlan0
    class main
    socket wpa_wlan0 dgram 660 wifi wifi
    disabled
    oneshot
```

---

# Working Flow - From Power On to Home Screen

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE BOOT FLOW - POWER ON TO ANDROID HOME                             │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

Step 1: Power On (0ms - 10ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  CPU Reset Vector → Boot ROM (Mask ROM)                                                      │
│  • Set initial stack pointer                                                                 │
│  • Configure PLLs (clock generation)                                                         │
│  • Initialize SRAM (1-4KB)                                                                   │
│  • Load SPL from eMMC/NAND/UART                                                              │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
Step 2: First Stage Bootloader (10ms - 50ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  SPL (Secondary Program Loader)                                                              │
│  • Initialize DDR controller (critical timing!)                                             │
│  • Configure memory map                                                                      │
│  • Load U-Boot/LK from storage to DDR                                                       │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
Step 3: Second Stage Bootloader (50ms - 200ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  U-Boot / LK / ABL                                                                           │
│  • Initialize basic peripherals (UART, I2C, GPIO)                                           │
│  • Parse partition table (GPT/MBR)                                                           │
│  • Load kernel (boot.img) from boot partition                                               │
│  • Load device tree (dtb)                                                                   │
│  • Set kernel command line (bootargs)                                                       │
│  • Jump to kernel entry point                                                               │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
Step 4: Kernel Boot (200ms - 800ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  Linux Kernel                                                                                │
│  • Decompress kernel (Image.gz → Image)                                                     │
│  • Setup page tables, enable MMU                                                            │
│  • Start kernel_init thread                                                                  │
│  • Parse device tree (populate platform devices)                                           │
│  • Initialize subsystems (irq, timer, clock, pinctrl, dma)                                  │
│  • Probe devices (I2C, SPI, USB, MMC, Display)                                             │
│  • Mount root filesystem (ramdisk)                                                          │
│  • Execute /init (PID 1)                                                                    │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
Step 5: init & Zygote (800ms - 1500ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  Android init Process                                                                        │
│  • Parse init.rc and *.rc files                                                             │
│  • Start ueventd (hardware events)                                                          │
│  • Start logd, servicemanager, hwservicemanager                                             │
│  • Start vendor HAL services (camera, audio, sensors)                                      │
│  • Start Zygote (Dalvik VM preloader)                                                       │
│      └─→ Preload classes and resources                                                     │
│      └─→ Start system_server                                                               │
│          └─→ PowerManager, ActivityManager, PackageManager                                 │
│          └─→ DisplayManager, WindowManager, InputManager                                   │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
Step 6: Android Framework (1500ms - 3000ms)
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  System Services & Launcher                                                                  │
│  • PackageManager scans APKs (/system, /vendor, /product, /data)                           │
│  • ActivityManager launches home activity                                                   │
│  • SurfaceFlinger initializes display                                                        │
│  • WindowManager draws boot animation                                                        │
│  • Launcher starts (default home app)                                                       │
│                                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────────────────┐    │
│  │                          ANDROID HOME SCREEN                                          │    │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐                                        │    │
│  │  │  1  │  │  2  │  │  3  │  │  4  │  │  5  │                                        │    │
│  │  └─────┘  └─────┘  └─────┘  └─────┘  └─────┘                                        │    │
│  │                                                                                       │    │
│  │  ┌───────────────────────────────────────────────────────────────────────────────┐    │    │
│  │  │                         System Ready! 🚀                                        │    │    │
│  │  └───────────────────────────────────────────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

# Common BSP Development Tasks

## Task 1: Adding a New I2C Device

```dts
// 1. Add device to device tree
&i2c3 {
    status = "okay";
    clock-frequency = <400000>;
    
    my_sensor: sensor@1c {
        compatible = "mycompany,my-sensor";
        reg = <0x1c>;
        interrupt-parent = <&gpio4>;
        interrupts = <15 IRQ_TYPE_EDGE_RISING>;
        vdd-supply = <&vcc_3v3>;
    };
};
```

```c
// 2. Write kernel driver
#include <linux/i2c.h>
#include <linux/interrupt.h>

static int my_sensor_probe(struct i2c_client *client,
                          const struct i2c_device_id *id)
{
    struct device *dev = &client->dev;
    int ret;
    
    // Check if device exists
    ret = i2c_smbus_read_byte_data(client, 0x00);
    if (ret < 0) {
        dev_err(dev, "Device not responding\n");
        return -ENODEV;
    }
    
    // Request interrupt
    ret = devm_request_threaded_irq(dev, client->irq, NULL,
                                    my_sensor_irq_handler,
                                    IRQF_TRIGGER_RISING | IRQF_ONESHOT,
                                    "my_sensor", client);
    if (ret) {
        dev_err(dev, "Failed to request IRQ\n");
        return ret;
    }
    
    // Create sysfs entries
    ret = sysfs_create_group(&dev->kobj, &my_sensor_attr_group);
    
    return iio_device_register(indio_dev);
}

static const struct of_device_id my_sensor_of_match[] = {
    { .compatible = "mycompany,my-sensor" },
    { }
};
MODULE_DEVICE_TABLE(of, my_sensor_of_match);

static struct i2c_driver my_sensor_driver = {
    .driver = {
        .name = "my_sensor",
        .of_match_table = my_sensor_of_match,
    },
    .probe = my_sensor_probe,
    .id_table = my_sensor_id,
};
module_i2c_driver(my_sensor_driver);
```

```makefile
# 3. Add to kernel config
CONFIG_MY_SENSOR=y
```

```rc
# 4. Add HAL (if needed for Android)
service my_sensor_hal /vendor/bin/hw/android.hardware.sensors@2.1-service
    class hal
    user system
    group system
```

## Task 2: Adding a New Display Panel

```dts
// panel.dtsi
&dsi0 {
    status = "okay";
    #address-cells = <1>;
    #size-cells = <0>;
    
    panel@0 {
        compatible = "mycompany,my-panel";
        reg = <0>;
        
        vdd-supply = <&panel_vdd>;
        backlight = <&backlight>;
        
        reset-gpios = <&gpio3 17 GPIO_ACTIVE_LOW>;
        
        port {
            panel_in: endpoint {
                remote-endpoint = <&dsi0_out>;
            };
        };
        
        // Panel timing
        display-timings {
            native-mode = <&timing0>;
            
            timing0: timing0 {
                clock-frequency = <148500000>;
                hactive = <1920>;
                vactive = <1080>;
                hfront-porch = <88>;
                hback-porch = <148>;
                hsync-len = <44>;
                vfront-porch = <4>;
                vback-porch = <36>;
                vsync-len = <5>;
            };
        };
    };
};
```

```c
// panel driver (simple-panel compatible)
&panel {
    compatible = "mycompany,my-panel", "simple-panel";
    // Simple panel driver handles most of the work
}
```

## Task 3: Adding GPIO Button

```dts
// Buttons in device tree
gpio-keys {
    compatible = "gpio-keys";
    
    power {
        label = "Power";
        gpios = <&gpio1 2 GPIO_ACTIVE_LOW>;
        linux,code = <KEY_POWER>;
        debounce-interval = <10>;
    };
    
    volume_up {
        label = "Volume Up";
        gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
        linux,code = <KEY_VOLUMEUP>;
    };
    
    volume_down {
        label = "Volume Down";
        gpios = <&gpio1 4 GPIO_ACTIVE_LOW>;
        linux,code = <KEY_VOLUMEDOWN>;
    };
};
```

```mk
# Map keys in Android
PRODUCT_PROPERTY_OVERRIDES += \
    ro.product.vendor.powerkey=KEY_POWER \
    ro.product.vendor.volumekey_up=KEY_VOLUMEUP \
    ro.product.vendor.volumekey_down=KEY_VOLUMEDOWN
```

---

# Build System (Soong, Android.bp, Android.mk)

## Android.bp Example (Modern)

```bp
// Android.bp for HAL module
cc_binary {
    name: "android.hardware.sensors@2.1-service",
    
    srcs: [
        "sensors_hal.cpp",
        "sensors_event.cpp",
    ],
    
    cflags: [
        "-Wall",
        "-Werror",
        "-DLOG_TAG=\"SensorsHAL\"",
    ],
    
    include_dirs: [
        "hardware/libhardware/include",
        "system/core/include",
    ],
    
    shared_libs: [
        "libbase",
        "liblog",
        "libcutils",
        "libutils",
        "libhardware",
        "android.hardware.sensors@2.1",
    ],
    
    static_libs: [
        "libsensor_common",
    ],
    
    init_rc: ["android.hardware.sensors@2.1-service.rc"],
    
    vintf_fragments: ["android.hardware.sensors@2.1-service.xml"],
    
    vendor: true,
}
```

## Android.mk (Legacy)

```makefile
# Android.mk
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := sensors_hal
LOCAL_SRC_FILES := sensors_hal.cpp sensors_event.cpp
LOCAL_C_INCLUDES := hardware/libhardware/include
LOCAL_SHARED_LIBRARIES := liblog libcutils libutils libhardware
LOCAL_CFLAGS := -Wall -Werror -DLOG_TAG=\"SensorsHAL\"
include $(BUILD_SHARED_LIBRARY)

include $(CLEAR_VARS)
LOCAL_MODULE := android.hardware.sensors@2.1-service
LOCAL_INIT_RC := android.hardware.sensors@2.1-service.rc
LOCAL_REQUIRED_MODULES := sensors_hal
include $(BUILD_PREBUILT)
```

---

# Debugging BSP Issues

## Common Issues & Solutions

| Issue | Symptom | Debug Command | Fix |
|-------|---------|---------------|-----|
| **Kernel Panic** | "Unable to handle kernel NULL pointer" | `dmesg \| grep -A 50 "Unable to handle"` | Check pointer in driver |
| **HAL not starting** | "Service not registered" | `lshal` `dmesg \| grep HAL` | Check manifest.xml |
| **Display not working** | Black screen | `cat /sys/class/drm/card0/*/status` | Fix panel DT or timing |
| **Touch not working** | No touch input | `getevent -l` `dmesg \| grep touch` | Check I2C, IRQ GPIO |
| **Audio no sound** | No audio output | `tinycap /sdcard/test.wav` `logcat \| grep Audio` | Fix alsa routing |
| **WiFi not connecting** | "Failed to load firmware" | `dmesg \| grep wlan` `logcat -s wpa_supplicant` | Check firmware path |
| **Sensors not working** | No sensor data | `adb shell dumpsys sensorservice` | Check HAL implementation |

## Debugging Commands

```bash
# Kernel log
adb shell dmesg -w
adb shell dmesg | grep -i "error\|fail\|panic"
adb shell cat /proc/kmsg

# Logcat (Android logs)
adb logcat -b all
adb logcat -b kernel    # kernel logs
adb logcat -b events    # system events
adb logcat -s SensorsHal:V

# HAL services
adb shell lshal                 # List all HALs
adb shell lshal --debug -i android.hardware.sensors@2.1::ISensors/default

# Process information
adb shell ps -A | grep vendor
adb shell ps -Z                  # SELinux context
adb shell top -n 1

# Hardware information
adb shell cat /proc/cpuinfo
adb shell cat /proc/meminfo
adb shell cat /proc/interrupts
adb shell cat /proc/device-tree/model

# Display debug
adb shell cat /sys/class/drm/card0-HDMI-A-1/status
adb shell dumpsys display
adb shell dumpsys SurfaceFlinger

# Input debug
adb shell getevent -l
adb shell dumpsys input

# Sensors debug
adb shell dumpsys sensorservice
adb shell dumpsys sensorservice --list

# Audio debug
adb shell tinycap /sdcard/test.wav -D 0 -d 0 -c 2 -r 48000 -b 16 -T 5
adb shell tinymix            # Show audio mixer settings

# WiFi debug
adb shell dmesg | grep -i wlan
adb shell logcat -s wpa_supplicant
adb shell dumpsys wifi

# SELinux
adb shell getenforce
adb shell dmesg | grep avc   # AVC denials
adb shell logcat -b events | grep avc
```

## Debugging Tools

```bash
# Memory debugging
adb shell cat /proc/meminfo
adb shell cat /proc/slabinfo

# Kernel function tracing
adb shell "echo function > /sys/kernel/tracing/current_tracer"
adb shell "echo 1 > /sys/kernel/tracing/tracing_on"
# Reproduce issue
adb shell "echo 0 > /sys/kernel/tracing/tracing_on"
adb shell cat /sys/kernel/tracing/trace

# KGDB over USB
# On device:
echo ttyGS0 > /sys/module/kgdboc/parameters/kgdboc
echo g > /proc/sysrq-trigger

# On host:
gdb vmlinux
(gdb) target remote /dev/ttyACM0
```

---

# Interview Preparation

## Q1: What is Project Treble and why was it introduced?
**A:** Project Treble separated vendor implementation (HAL, drivers) from Android framework. Before Treble, any framework change required vendor updates, making OS upgrades difficult. Treble creates a stable ABI between framework and vendor, allowing framework-only OTA updates.

## Q2: Explain the difference between HIDL and AIDL HALs.
**A:** 
- **HIDL** (Android 8-12): C++ interface, stored in `.hal` files, stable ABI, supports passthrough and binderized modes.
- **AIDL** (Android 12+): Language-agnostic (C++/Java), stored in `.aidl` files, integrates better with framework, supports stability guarantees via `@VintfStability`.

## Q3: How does the device tree work with kernel drivers?
**A:** Bootloader loads DTB into memory and passes address to kernel via `r2` register (ARM) or `x0` (ARM64). Kernel parses DTB, creates platform devices, and matches them to drivers using `compatible` strings. Driver's `of_match_table` determines which DT nodes it handles.

## Q4: What is VNDK and why is it needed?
**A:** Vendor Native Development Kit (VNDK) isolates vendor modules from framework libraries. It provides a set of stable libraries (libc, libstdc++, liblog) that vendors can link against without relying on framework library internals. This prevents vendor HALs from breaking when framework updates change library implementations.

## Q5: How do you debug a camera HAL that crashes on start?
**A:**
1. Check `logcat -b all | grep -i camera`
2. Run `lshal` to verify service is registered
3. Check permissions: `ls -Z /dev/video*`
4. Verify kernel driver: `dmesg | grep -i camera`
5. Run HAL tests: `adb shell vts-hal-camera-hal -m`
6. Use strace: `strace -p $(pidof cameraserver)`

## Q6: Explain Verified Boot (AVB) in Android.
**A:** Android Verified Boot (AVB) ensures system integrity:
- Uses cryptographic signatures for each partition (boot, system, vendor)
- Bootloader verifies vbmeta signature against embedded key
- Hash tree verifies partition contents at block level
- Rollback protection prevents downgrade attacks
- `verifiedbootstate` passed to kernel via device tree

## Q7: What is the purpose of manifest.xml in vendor partition?
**A:** The manifest.xml (`/vendor/manifest.xml`) declares which HALs are provided by the vendor. It specifies:
- HAL interface name and version
- Transport type (binderized/passthrough)
- Instance name
- Process where HAL runs `hwservicemanager` uses this to start HAL services.

## Q8: How do you handle SELinux denials in BSP?
**A:**
1. Identify denial: `adb shell dmesg | grep avc`
2. Parse denial: `audit2allow -i avc_denial.log`
3. Add policy to `sepolicy/vendor.te`:
   ```
   allow my_hal_device vendor_device_t:chr_file rw_file_perms;
   ```
4. Update `file_contexts`
5. Rebuild vendor image
6. Test: `adb shell setenforce 0` temporarily

## Q9: Explain the boot partition contents (boot.img).
**A:** `boot.img` contains:
- **Header**: Magic number, kernel size, ramdisk size
- **Kernel**: Compressed kernel image (Image.gz, Image.lz4)
- **Ramdisk**: initramfs (init, init.rc, fstab, sepolicy)
- **DTB**: Device tree blob (or appended to kernel)
- **Second stage** (optional): Additional bootloader

View contents: `unpack_bootimg --boot_img boot.img`

## Q10: What is fastboot and how is it used in BSP development?
**A:** Fastboot is a protocol for updating device firmware over USB. Used for BSP development:
```bash
fastboot flash boot boot.img
fastboot flash vendor vendor.img  
fastboot flash dtbo dtbo.img
fastboot flash system system.img
fastboot erase userdata
fastboot reboot
```
Also used for `fastboot boot boot-debug.img` to test kernels without flashing.

---

# Quick Reference Cards

## Fastboot Commands
```bash
fastboot devices                 # List connected devices
fastboot reboot bootloader       # Reboot to bootloader
fastboot flash <partition> <img> # Flash partition
fastboot flash boot boot.img
fastboot flash vendor vendor.img
fastboot erase userdata          # Factory reset
fastboot boot <img>              # Boot without flashing
fastboot getvar all              # Show variables
fastboot oem unlock              # Unlock bootloader
fastboot oem device-info         # Show lock status
```

## ADB Commands
```bash
adb devices                      # List devices
adb root                         # Restart as root
adb shell                        # Open shell
adb reboot                       # Reboot device
adb reboot bootloader            # Reboot to bootloader
adb logcat                       # Show logs
adb logcat -b kernel             # Kernel logs
adb shell dmesg > dmesg.txt      # Save kernel log
adb pull /proc/kmsg              # Pull kernel log
adb push file /data/local/tmp    # Push file
adb install app.apk              # Install APK
adb uninstall com.example.app    # Uninstall app
```

## Kernel Boot Parameters
```bash
console=ttyS0,115200             # Serial console
earlyprintk                      # Early kernel prints
nokaslr                          # Disable KASLR
debug                            # Enable debug messages
initcall_debug                   # Trace init calls
log_buf_len=4M                   # Increase log buffer
mtdoops                          # MTD oops logging
```

## Device Tree Properties
```bash
compatible = "vendor,device"     # Match driver
reg = <address length>           # Memory-mapped region
interrupts = <type num flags>    # IRQ configuration
gpios = <&gpio pin flags>        # GPIO pin
clocks = <&clkc clock_id>        # Clock source
status = "okay" / "disabled"     # Device state
pinctrl-0 = <&pin_state>         # Pin control
```

## HAL Transport Types
```bash
# Binderized (recommended)
hal = interface_name + "-impl" + "-binder"
service = "android.hardware.sensors@2.1::ISensors/default"

# Passthrough (legacy)
hal = interface_name + "-impl"
service = "android.hardware.sensors@2.1::ISensors/default-direct"
```

## Partition Types
| Partition | Mount Point | Contents |
|-----------|-------------|----------|
| system | /system | Framework, system apps, libs |
| vendor | /vendor | Vendor HALs, firmware, modules |
| product | /product | Product-specific overlays |
| odm | /odm | ODM customizations |
| boot | - | Kernel + ramdisk |
| userdata | /data | User apps + data |
| cache | /cache | Temporary files |
| misc | - | System metadata |

---

## Resources

- [Android Source Documentation](https://source.android.com/docs)
- [Device Tree Specification](https://www.devicetree.org)
- [Linux Kernel Documentation](https://www.kernel.org/doc)
- [Android BSP Training](https://source.android.com/docs/setup/build/devices)

---

## Final Humorous Wisdom

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   "BSP development: where 90% of your time is spent            │
│    waiting for builds, and the other 10% is spent              │
│    wondering why your device won't boot."                       │
│                                                                 │
│   "Device tree debugging is like playing chess                  │
│    with a computer that doesn't tell you if you made            │
│    the right move until 30 minutes later after a full build."   │
│                                                                 │
│   "The three stages of BSP development:                        │
│    1. 'It boots!'                                               │
│    2. 'Why won't it boot?'                                      │
│    3. 'Why did it boot?'                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Happy BSP debugging! May your device trees be valid and your HALs be registered.
```

