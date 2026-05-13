# HAOS Build Process for Radxa Cubie A5E

## Overview

This document details the complete build process for porting Home Assistant OS (HAOS) to the Radxa Cubie A5E single-board computer.

## Hardware Specifications

- **SoC**: Allwinner A527/T527 (Octa-core ARM Cortex-A55)
- **RAM**: 1GB/2GB/4GB LPDDR4
- **Storage**: 128Mbit SPI Flash, MicroSD, eMMC (optional), M.2 NVMe
- **Network**: 2x Gigabit Ethernet (Maxio MAE0621A PHY), WiFi 6, Bluetooth 5.4
- **USB**: 1x USB 3.0 Type-A, 1x USB 2.0 OTG (Type-C)
- **GPU**: ARM Mali-G57 MC1

## Build Environment Setup

### Prerequisites

```bash
# Install required packages
sudo apt update
sudo apt install -y docker.io git sudo

# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, or run:
newgrp docker
```

### Cache Directory

The build process uses cached downloads and ccache. Configure the cache directory:

```bash
export CACHE_DIR="$HOME/hassos-cache"
mkdir -p "$CACHE_DIR"
```

## Project Structure

```
operating-system/
├── buildroot/                     # Buildroot submodule
├── buildroot-external/            # HAOS customizations
│   ├── configs/                    # Board defconfigs
│   │   └── cubie_a5e_defconfig    # Cubie A5E build config
│   ├── board/
│   │   └── radxa/
│   │       └── cubie-a5e/         # Board-specific files
│   │           ├── hassos-hook.sh # Image generation hooks
│   │           ├── kernel.config  # Kernel config fragment
│   │           ├── uboot.config   # U-Boot config fragment
│   │           ├── uboot-boot.ush # U-Boot boot script
│   │           ├── boot-env.txt   # Boot environment
│   │           └── cmdline.txt    # Kernel command line
│   ├── kernel/                    # Kernel config fragments
│   │   └── v6.18.y/
│   ├── package/                   # Custom packages
│   │   └── aic8800/              # WiFi driver package
│   ├── patches/                   # Board patches
│   └── rootfs-overlay/           # Root filesystem overlay
├── scripts/
│   └── enter.sh                   # Docker container entry script
└── Makefile                       # Build orchestration
```

## Build Steps

### 1. Clone Repository

```bash
git clone https://github.com/home-assistant/operating-system/
cd operating-system/

# Initialize submodules
git submodule update --init
```

### 2. Create/Update Board Configuration

The defconfig already exists at `buildroot-external/configs/cubie_a5e_defconfig`.

Key configuration areas:
- **Architecture**: ARM64 (BR2_aarch64=y)
- **Kernel**: 6.18.29 with custom config
- **U-Boot**: 2026.04 for CubieA5E board
- **Device Tree**: allwinner/sun55i-a527-cubie-a5e
- **Packages**: HassIO, OS-Agent, Docker, NetworkManager, RAUC

### 3. Kernel Configuration

The kernel uses multiple config fragments:

```bash
# Base configs (from kernel/v6.18.y/)
hassos.config          # Core HAOS kernel options
docker.config          # Docker/container support
device-support.config  # Hardware drivers
device-support-wireless.config  # WiFi drivers
device-support-pci.config      # PCIe devices

# Board-specific fragment
board/radxa/cubie-a5e/kernel.config
```

### 4. Create Device Tree Source (DTS)

The device tree needs to be created or modified for the Cubie A5E. Place in:
```
buildroot-external/board/radxa/cubie-a5e/sun55i-a527-cubie-a5e.dts
```

### 5. Build Process

#### Option A: Interactive Build

```bash
./scripts/enter.sh
```

Inside the container:
```bash
make cubie-a5e
```

#### Option B: Direct Build

```bash
./scripts/enter.sh make cubie-a5e
```

#### Option C: Separate Configuration and Build

```bash
# Configure
make cubie-a5e-config

# Build
make cubie-a5e
```

### 6. Output

Built images appear in the `release/` directory:
- `haos_cubie-a5e.img.xz` - Compressed disk image
- `haos_cubie-a5e.extended.xz` - Extended image with debug tools

## Build Artifacts

| File | Description |
|------|-------------|
| boot.scr | U-Boot boot script |
| sun55i-a527-cubie-a5e.dtb | Compiled device tree blob |
| Image | Linux kernel image |
| rootfs.squashfs | Root filesystem |
| haos-config.txt | Boot configuration |
| cmdline.txt | Kernel command line |

## Custom Package: AIC8800 WiFi Driver

Created package for AIC AIC8800 WiFi 6 driver:

### package/aic8800/Config.in
```kconfig
config BR2_PACKAGE_AIC8800
    tristate "AIC AIC8800 WiFi 6 driver"
    depends on BR2_LINUX_KERNEL
```

### package/aic8800/aic8800.mk
```makefile
AIC8800_VERSION = 9c3fd2c5ac56d3ba88dd2da85d74bb1bfaa3a7d2
AIC8800_SITE = $(call github,opencodefe,aic8800,$(AIC8800_VERSION))
# Builds SDIO/USB/PCIe modules
```

### package/aic8800-firmware/aic8800-firmware.mk
```makefile
# Installs firmware to /lib/firmware/aic/
```

## Key Files Created/Modified

| File | Purpose |
|------|---------|
| `configs/cubie_a5e_defconfig` | Buildroot configuration |
| `board/radxa/cubie-a5e/kernel.config` | Kernel config fragment |
| `board/radxa/cubie-a5e/uboot.config` | U-Boot config fragment |
| `board/radxa/cubie-a5e/uboot-boot.ush` | Boot script |
| `board/radxa/cubie-a5e/hassos-hook.sh` | Image generation hooks |
| `board/radxa/cubie-a5e/boot-env.txt` | Boot environment |
| `board/radxa/cubie-a5e/cmdline.txt` | Kernel cmdline |
| `package/aic8800/` | WiFi driver package |
| `package/aic8800-firmware/` | WiFi firmware package |

## Required Hardware Support

| Component | Driver/Config | Status |
|-----------|---------------|--------|
| CPU/Architecture | ARM64, sun55iw3 | Configured |
| Ethernet (Gigabit) | sun8i-emac, mdio-sun4i, PHY drivers | Configured |
| USB 3.0/2.0 | xhci-hcd, dwc3 | Configured |
| PCIe/NVMe | sunxi-pcie, nvme | Configured |
| MMC/SD | sunxi-mmc | Configured |
| GPU | Mali G57, panfrost | Configured |
| WiFi | AIC8800 (SDIO/USB/PCIe) | Package created |
| Bluetooth | Firmware included | Configured |
| Thermal | sun8i-thermal | Configured |
| HDMI/Display | sun8i-de2-ccu | Configured |

## Build Commands Reference

```bash
# Clean build artifacts
make distclean

# Configure for target
make cubie-a5e-config

# Full build
make cubie-a5e

# Build with custom output directory
make O=output_cubie-a5e cubie-a5e

# Run in container with custom cache
CACHE_DIR=/path/to/cache ./scripts/enter.sh make cubie-a5e

# List available targets
make help
```

## Troubleshooting

### Build Fails on First Run

```bash
# Ensure submodules are initialized
git submodule update --init

# Clean and rebuild
make distclean
make cubie-a5e-config
make cubie-a5e
```

### Docker Permission Issues

```bash
# Check docker group membership
groups $USER

# Restart docker service
sudo systemctl restart docker
```

### Cache Issues

```bash
# Clear download cache
rm -rf /path/to/cache/dl/*

# Clear ccache
rm -rf /path/to/cache/cc/*
```

### Device Tree Compilation Fails

Ensure the DTS file is properly formatted and referenced in defconfig:
```bash
BR2_LINUX_KERNEL_INTREE_DTS_NAME="allwinner/sun55i-a527-cubie-a5e"
```

## Development Workflow

1. **Configure**: Edit defconfig files
2. **Test Build**: Run `make cubie-a5e-config && make cubie-a5e`
3. **Flash Image**: Write to MicroSD
4. **Boot Test**: Verify hardware detection
5. **Iterate**: Fix issues, rebuild

## Testing on Hardware

### Flash to MicroSD

```bash
# Decompress image
xz -d haos_cubie-a5e.img.xz

# Write to SD card
dd if=haos_cubie-a5e.img of=/dev/sdX bs=4M status=progress

# Verify writes
sync
```

### Boot Sequence

1. SPI Flash → U-Boot (primary)
2. SD Card → U-Boot fallback
3. eMMC → U-Boot fallback
4. NVMe → U-Boot fallback

### Serial Console

Connect to UART pins for debug output:
- Baud: 115200
- Data: 8N1
- TX/GND/RX pins on 40-pin header

## Device Tree Source (DTS)

The device tree `sun55i-a527-cubie-a5e.dts` is included in Linux mainline 6.18+.

The defconfig references:
```
BR2_LINUX_KERNEL_INTREE_DTS_NAME="allwinner/sun55i-a527-cubie-a5e"
```

The kernel will automatically compile the device tree from `arch/arm64/boot/dts/allwinner/sun55i-a527-cubie-a5e.dts` in the Linux source.

### Key DTS Features
- Model: "Radxa Cubie A5E"
- Compatible: "radxa,cubie-a5e", "allwinner,sun55i-a527"
- PMIC: AXP717 (main) + AXP323 (secondary)
- Ethernet: GMAC0 with RGMII PHY
- GPU: Mali G57 enabled
- USB: OTG peripheral mode
- LED indicators: power (green), activity (blue)
- ADC monitoring for voltage/temperature

## Custom Packages Created

### AIC8800 WiFi Driver Package
Location: `buildroot-external/package/aic8800/`

- `Config.in` - Buildroot Kconfig menu entry
- `aic8800.mk` - Build system rules

### AIC8800 Firmware Package
Location: `buildroot-external/package/aic8800-firmware/`

- `aic8800-firmware.mk` - Installs firmware to `/lib/firmware/aic/`

### Added to Defconfig
```bash
BR2_PACKAGE_AIC8800=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
```

## Patches Directory

Created empty patches directory for sunxi-specific patches:
```bash
buildroot-external/board/radxa/patches-sunxi/
```

This is referenced in defconfig:
```bash
BR2_GLOBAL_PATCH_DIR="$(BR2_EXTERNAL_HASSOS_PATH)/patches $(BR2_EXTERNAL_HASSOS_PATH)/board/radxa/patches-sunxi"
```

## Board Files Summary

| File | Purpose |
|------|---------|
| `meta` | Board metadata (ID, name, bootloader, kernel file, partition table) |
| `boot-env.txt` | Bootloader environment defaults |
| `cmdline.txt` | Kernel command line parameters |
| `kernel-arm64.config` | Additional kernel config for ARM64 |
| `kernel.config` | Hardware-specific kernel options |
| `uboot.config` | U-Boot configuration fragments |
| `uboot-boot.ush` | U-Boot boot script (bash format) |
| `hassos-hook.sh` | HAOS image generation hooks |

### Board Metadata (meta file)
```
BOARD_ID=cubie-a5e
BOARD_NAME="Radxa Cubie A5E"
CHASSIS=embedded
BOOTLOADER=uboot
KERNEL_FILE=Image
PARTITION_TABLE_TYPE=gpt
BOOT_SIZE=24M
BOOT_SPL=false
SUPERVISOR_MACHINE=cubie-a5e
SUPERVISOR_ARCH=aarch64
```

## Build Configuration Summary

### Defconfig Key Settings
- **Architecture**: ARM64 (BR2_aarch64=y)
- **Kernel**: 6.18.29 (custom version)
- **U-Boot**: 2026.04 (CubieA5E board)
- **Device Tree**: allwinner/sun55i-a527-cubie-a5e
- **Root Filesystem**: EROFS with LZ4HC compression
- **Caching**: /cache/dl and /cache/cc
