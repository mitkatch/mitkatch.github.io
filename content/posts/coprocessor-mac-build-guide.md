# OTBR Coprocessor Build Guide — Mac Air (Linux) vs Pi

## Overview

This document covers building the nRF52840 XIAO Sense RCP (Radio Co-Processor) firmware for use with OpenThread Border Router (OTBR) on a Mac Air running Linux Mint, and the differences compared to the Pi Zero 2W setup.

---

## Pi Zero 2W vs Mac Air — Core Difference

| Aspect | Pi Zero 2W | Mac Air (Linux Mint) |
|---|---|---|
| RCP connection | UART GPIO pins | USB CDC ACM |
| Transport | Hardware serial | Virtual serial (USB) |
| Overlay | `zephyr,ot-uart = &uart0` | `zephyr,ot-uart = &board_cdc_acm_uart` |
| USB stack needed | No | Yes |
| `usb_enable()` in main.c | No | Yes |
| OTBR launch | Native install | Docker container |

---

## Firmware — Pi Build (Reference, Working)

### `boards/xiao_ble.overlay`
```devicetree
/ {
    chosen {
        zephyr,ot-uart = &uart0;
    };
};
&uart0 {
    status = "okay";
    current-speed = <1000000>;
};
```

### `prj.conf` (Pi)
```
CONFIG_OPENTHREAD=y
CONFIG_OPENTHREAD_COPROCESSOR=y
CONFIG_OPENTHREAD_COPROCESSOR_RCP=y
CONFIG_OPENTHREAD_NORDIC_LIBRARY_RCP=y
CONFIG_GPIO=y
CONFIG_PM_PARTITION_SIZE_SETTINGS_STORAGE=0x8000
CONFIG_USE_SEGGER_RTT=n
```

No USB stack needed — spinel goes directly over UART pins to Pi GPIO.

---

## Firmware — Mac Air Build

### Board Target
```
xiao_ble/nrf52840/sense
```

### `boards/xiao_ble_nrf52840_sense.overlay`
```devicetree
/ {
    chosen {
        zephyr,ot-uart = &board_cdc_acm_uart;
    };
};

&uart0 {
    status = "disabled";
};
```

`board_cdc_acm_uart` is pre-defined in `xiao_ble_common.dtsi` via `cdc_acm_serial.dtsi` — no need to create the node manually.

### `boards/xiao_ble_nrf52840_sense.conf`
```
CONFIG_USB_DEVICE_STACK=y
CONFIG_USB_CDC_ACM=y
CONFIG_USB_DEVICE_STACK_NEXT=n
CONFIG_USBD_CDC_ACM_CLASS=n
CONFIG_UART_CONSOLE=n
CONFIG_UART_LINE_CTRL=y
```

### `prj.conf` (Mac)
```
CONFIG_OPENTHREAD=y
CONFIG_OPENTHREAD_COPROCESSOR=y
CONFIG_OPENTHREAD_COPROCESSOR_RCP=y
CONFIG_OPENTHREAD_NORDIC_LIBRARY_RCP=y
CONFIG_USB_DEVICE_STACK=y
CONFIG_USB_CDC_ACM=y
CONFIG_USB_DEVICE_STACK_NEXT=n
CONFIG_USBD_CDC_ACM_CLASS=n
CONFIG_UART_CONSOLE=n
CONFIG_GPIO=y
CONFIG_PM_PARTITION_SIZE_SETTINGS_STORAGE=0x8000
CONFIG_USE_SEGGER_RTT=n
```

### `src/main.c` — Critical Addition
```c
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <zephyr/usb/usb_device.h>

LOG_MODULE_REGISTER(coprocessor_sample, CONFIG_OT_COPROCESSOR_LOG_LEVEL);

#define WELCOME_TEXT \
    "\n\r=========================================================\n\r" \
    "OpenThread Coprocessor application is now running on NCS.\n\r" \
    "=========================================================\n\r"

int main(void)
{
#if defined(CONFIG_USB_DEVICE_STACK)
    usb_enable(NULL);   /* Required for old USB stack — must be called explicitly */
#endif
    LOG_INF(WELCOME_TEXT);
    return 0;
}
```

Without `usb_enable(NULL)`, the XIAO enumerates on USB but never transmits data — spinel is silent and OTBR fails with `Init() at spinel_driver.cpp:87: Failure`.

---

## USB Stack — Old vs New

Zephyr has two USB device stacks. The nRF52840 board auto-enables the new stack (`USB_DEVICE_STACK_NEXT`) via its board defconfig. Both stacks define the same CDC ACM device symbol causing a **multiple definition linker error** if both are active simultaneously.

| Property | Old Stack | New Stack |
|---|---|---|
| Kconfig | `USB_DEVICE_STACK` + `USB_CDC_ACM` | `USB_DEVICE_STACK_NEXT` + `USBD_CDC_ACM_CLASS` |
| Init | Manual `usb_enable(NULL)` in main | Automatic via Zephyr init system |
| Status | Deprecated but functional | Replacement, not yet stable for all use cases |
| Conflict | Linker error if both active | Same |

**Fix:** Explicitly set `USB_DEVICE_STACK_NEXT=n` and `USBD_CDC_ACM_CLASS=n` to force only the old stack. Do this in both `prj.conf` AND the board conf file — the board conf file overrides `prj.conf` if it has conflicting settings.

---

## Verify RCP is Working

After flashing, on the Mac:

```bash
# Should block (not return EOF) and show hex bytes on XIAO reset
sudo cat /dev/ttyACM0 | xxd
```

Expected output on reset:
```
00000000: 7e80 0600 70ee 747e ...   ~...p.t~
```

If `cat` exits immediately (EOF) — USB CDC ACM transmit path is broken, check `usb_enable()` and stack config.

---

## Docker OTBR Setup

### Prerequisites
```bash
# Install Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker mitkatch

# Load required kernel modules
sudo modprobe ip6table_filter
sudo modprobe ip6_tables

# Persist modules across reboots
echo "ip6table_filter" | sudo tee -a /etc/modules
echo "ip6_tables" | sudo tee -a /etc/modules
```

### Pull OTBR Image
```bash
docker pull openthread/otbr:latest
```

### Launch OTBR Container
```bash
docker run -it --rm --privileged --name otbr \
  -p 8080:80 \
  --sysctl "net.ipv6.conf.all.disable_ipv6=0" \
  --sysctl "net.ipv4.conf.all.forwarding=1" \
  --sysctl "net.ipv6.conf.all.forwarding=1" \
  --device /dev/ttyACM0:/dev/ttyACM0 \
  --security-opt apparmor=unconfined \
  openthread/otbr:latest \
  --radio-url spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=1000000 \
  -B eth0
```

**Important:** Use `--device` not `--volume` for the serial device. `--volume` creates a directory instead of passing the character device.

### Form Thread Network
```bash
docker exec otbr ot-ctl dataset init new
docker exec otbr ot-ctl dataset channel 23
docker exec otbr ot-ctl dataset panid 0xC442
docker exec otbr ot-ctl dataset networkname OpenThread-c442
docker exec otbr ot-ctl dataset networkkey 24e1e449d9baa91d981a292c158c8fbd
docker exec otbr ot-ctl dataset extpanid e3d0d38fad236397
docker exec otbr ot-ctl dataset commit active
docker exec otbr ot-ctl ifconfig up
docker exec otbr ot-ctl thread start
```

### Confirm Network is Up
```bash
# Should show "leader"
docker exec otbr ot-ctl state

# Show assigned IPv6 addresses
docker exec otbr ot-ctl ipaddr

# Show joined devices
docker exec otbr ot-ctl child table
docker exec otbr ot-ctl router table

# Tune router promotion (run after network forms)
docker exec otbr ot-ctl routerupgradethreshold 0
docker exec otbr ot-ctl routerselectionjitter 1
```

### Web UI
```
http://localhost:8080
```

Requires `ot-daemon` to be running (depends on successful spinel init).

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `Init() at spinel_driver.cpp:87: Failure` | Spinel handshake timeout | RCP not transmitting — check `usb_enable()` |
| `Radio file '/dev/radio' not supported` | `--volume` used instead of `--device` | Use `--device /dev/ttyACM0:/dev/ttyACM0` |
| `No such file or directory` at hdlc_interface | `/dev/ttyACM0` doesn't exist in container | Plug in XIAO before starting container |
| `multiple definition of __device_dts_ord` | Both USB stacks active | Set `USB_DEVICE_STACK_NEXT=n` in board conf |
| `cat /dev/ttyACM0` returns EOF immediately | `usb_enable()` missing in main.c | Add `usb_enable(NULL)` before returning from main |
| `modprobe: command not found` (in container) | Kernel modules must be loaded on host | Run `sudo modprobe ip6table_filter` on host before container |

---

## Key Lessons Learned

- The overlay filename **must match the board target exactly**: `xiao_ble_nrf52840_sense.overlay` not `xiao_ble.overlay`
- The board conf file is merged **after** `prj.conf` and overrides it — duplicate symbols in both files cause unpredictable behavior
- `USB_DEVICE_STACK_NEXT` is auto-enabled by the XIAO board defconfig — must be explicitly disabled with `=n`
- Podman's `--device` passthrough behaves differently from Docker's — use real Docker for OTBR
- The `/dev/ttyACM0` directory artifact left by Podman's `--volume` mount will prevent Docker from passing the device — delete it with `sudo rm -rf /dev/ttyACM0` if it's a directory
