# Initial Hardware Setup and Configuration Guide

## Pre-requisites

- 40 Pins FPC Cable
- Axon 4G/5G HAT
- 4 Antenna Connectors are available on RM520N-GL

### GPIO Table

| Left Side | Pin | | Pin | Right |
|:---:|:---:|:---:|:---:|:---:|
| **12V** | 1 | | 2 | NC |
| **12V** | 3 | | 4 | NC |
| NC | 5 | | 6 | **GND** |
| NC | 7 | | 8 | **GND** |
| **FULL_CARD_POWER_OFF** | 9 | | 10 | **W_DISABLE1#** |
| NC | 11 | | 12 | **W_DISABLE2#** |
| NC | 13 | | 14 | **3V3** |
| NC | 15 | | 16 | **3V3** |
| NC | 17 | | 18 | **WAKE_ON_WAN#** |
| NC | 19 | | 20 | **RESET** |
| NC | 21 | | 22 | **3V3** |
| **DPR** | 23 | | 24 | NC |
| NC | 25 | | 26 | **GND** |
| NC | 27 | | 28 | NC |
| NC | 29 | | 30 | NC |

### Software prerequisites (for building the driver)

1. Kernel headers for the running kernel must be present. Check with:

   ```bash
   ls /lib/modules/$(uname -r)/build
   ```

   If this directory does not exist, install the kernel headers package for your kernel before building.

2. Basic build tools:

   ```bash
   sudo apt install build-essential
   ```

3. The driver must be built with the **same compiler the kernel was built with**. Check it with:

   ```bash
   cat /proc/version
   ```

   - If it shows `gcc`, plain `make` works.
   - If it shows `clang version <N>` (for example the Axon kernel `6.1.75-axon-cm-evb1` is built with Debian clang 14.0.6), install that same clang/LLVM version:

     ```bash
     sudo apt install clang-14 llvm-14 lld-14
     ```

     Replace `14` with the version shown in `/proc/version`.


## Set module into PCIe Mode

1. Connect HAT from Type C Port to Axon USB 2.0 using USB Type C to USB cable.
2. Module is detected on `lsusb` command.
3. Run `mmcli -L`
4. Run `mmcli -m <number>`
5. You can find which port supports AT commands on `/dev/ttyUSB<number>`, where number is the port number.
6. Run below command.
   ```bash
   sudo minicom -D /dev/ttyUSB<number>
   ```
    ## Notes

    * Ensure you are connected to the correct AT port (e.g., `/dev/ttyUSB0`, `/dev/ttyUSB2`).
    * Use tools like `minicom`, `picocom`, or `screen` to send AT commands.
    * Some commands may require proper permissions or modem initialization.


7. Typed text may not appear on screen, but it is still sent. You can check it by running the below command.
    ```bash
    AT
    ```
8. Response should be `OK`, it means the AT command was accepted successfully.
9. Run below commands to set module into PCIe mode.
    Set module as an end point

    ```bash
    AT+QCFG="pcie/mode",0
    ```

    ```bash
    AT+QCFG="data_interface",1,0
    ```

10. Unplug the HAT's USB-C cable, then power the Axon fully off and on again (a reboot is not enough).

    > The modem only reaches mission mode over PCIe when the PCIe driver is already loaded at boot. After building the driver, set it to load at boot as described in [step 5a](#5a-load-the-driver-automatically-at-boot-recommended), then power cycle again.

## Setup and Compile Driver

Run these commands on the Axon board, in order. They assume the module is already in PCIe mode (see above) and the board has been power cycled.

### 1. Check that the module shows up on PCIe

```bash
lspci
```

If the module is connected and working in PCIe mode, **lspci** should return output like this:

```
vicharak@vicharak:~$ lspci
0002:20:00.0 PCI bridge: Rockchip Electronics Co., Ltd RK3588 (rev 01)
0002:21:00.0 Unassigned class [ff00]: Qualcomm Technologies, Inc Device 0308
```

### 2. Install the build prerequisites

```bash
sudo apt update
sudo apt install git build-essential

# Check that kernel headers exist for the running kernel
ls /lib/modules/$(uname -r)/build

# Check which compiler built the kernel (gcc or clang <version>)
cat /proc/version
```

If `/proc/version` shows clang 14 (Axon `6.1.75-axon-cm-evb1`), also install:

```bash
sudo apt install clang-14 llvm-14 lld-14
```

See [Software prerequisites](#software-prerequisites-for-building-the-driver) for other kernels.

### 3. Clone this repository

```bash
cd ~
git clone https://github.com/vicharak-in/quectel-RM520N-GL-setup-guide.git
```

### 4. Compile the PCIe MHI driver

```bash
cd ~/quectel-RM520N-GL-setup-guide/PCIe/pcie_mhi_driver

# Kernel built with clang 14 (e.g. Axon 6.1.75-axon-cm-evb1)
sudo make LLVM=-14

# OR, kernel built with gcc
sudo make
```

`LLVM=-14` tells the kernel build system to use `clang-14`, `ld.lld-14`, `llvm-ar-14`, etc. Change the number to match your kernel's clang version.

Check that **pcie_mhi.ko** was generated:

```bash
ls -l pcie_mhi.ko
```

### 5. Load the driver

```bash
sudo insmod ./pcie_mhi.ko
```

If `insmod` says `File exists`, the driver is already loaded. Unload it first, then run `insmod` again:

```bash
sudo rmmod pcie_mhi
sudo insmod ./pcie_mhi.ko
```

Check that it loaded:

```bash
lsmod | grep pcie_mhi
sudo dmesg | grep mhi
ls /dev/mhi_*
```

#### Log

```
vicharak@vicharak~# dmesg | grep mhi
[  138.483252] mhi_init Quectel_Linux_PCIE_MHI_Driver_V1.3.0.6
[  138.492350] mhi_pci_probe pci_dev->name = 0000:01:00.0, domain=0, bus=1, slot=0, vendor=17CB, device=0306
```

### 5a. Load the driver automatically at boot (recommended)

`insmod` only loads the driver until the next reboot. If the driver is loaded with `insmod` after the modem has already booted, the modem may not reach mission mode over PCIe (see [Troubleshooting](#only-devmhi_bhi-appears-and-dmesg-stops-at-eepbl)). Install the driver so that it loads at boot:

```bash
cd ~/quectel-RM520N-GL-setup-guide/PCIe/pcie_mhi_driver
sudo mkdir -p /lib/modules/$(uname -r)/extra
sudo cp pcie_mhi.ko /lib/modules/$(uname -r)/extra/
sudo depmod -a
echo pcie_mhi | sudo tee /etc/modules-load.d/pcie_mhi.conf
```

Check that the installed driver is found:

```bash
modinfo -n pcie_mhi    # should print /lib/modules/<kernel version>/extra/pcie_mhi.ko
```

Then **unplug the HAT's USB-C cable** and power the board **fully off and on**.

After boot, check:

```bash
sudo dmesg | grep -i mhi      # should show MISSION MODE
ls /dev/mhi_*
```

Expected device nodes:

```
/dev/mhi_BHI  /dev/mhi_DIAG  /dev/mhi_DUN  /dev/mhi_LOOPBACK  /dev/mhi_QMI0
```

> **After a kernel update:** the module is built for one kernel version and is installed under `/lib/modules/<kernel version>/`, so the new kernel will not have it. Boot into the new kernel, install its headers, then rebuild (step 4) and repeat the commands above. Do the same whenever you rebuild the driver: copy the new `pcie_mhi.ko` to `/lib/modules/$(uname -r)/extra/` and run `sudo depmod -a`.

### 6. Start the QConnectManager tool (data connection)

The repository ships a prebuilt arm64 `quectel-CM` binary:

```bash
cd ~/quectel-RM520N-GL-setup-guide/tools/Quectel_QConnectManager_Linux_V1.6.8
chmod +x quectel-CM
sudo ./quectel-CM &
```

If the prebuilt binary does not run on your system, rebuild it in the same folder with `make` and run `sudo ./quectel-CM &` again.

### 7. Send AT commands over PCIe

```bash
sudo apt install minicom
sudo minicom -D /dev/mhi_DUN
```

`/dev/mhi_DUN` is the AT command port over PCIe. Type `AT` and the module should answer `OK`.

## Reference logs you can find in pcie_mhi_driver folder

```
log/QXDM_OVER_PCIE.txt
log/AT_OVER_PCIE.txt
log/MBIM_OVER_PCIE.txt
log/QMI_OVER_PCIE.txt
```

## Troubleshooting

### `insmod: ERROR: could not insert module pcie_mhi.ko: File exists`

The driver is already loaded (for example from an earlier `insmod`, or at boot from step 5a). Check with `lsmod | grep pcie_mhi`. To reload it:

```bash
sudo rmmod pcie_mhi
sudo insmod ./pcie_mhi.ko
```

### Only `/dev/mhi_BHI` appears and dmesg stops at `ee:PBL`

This happens when the driver is loaded with `insmod` after the modem has already booted. Only `/dev/mhi_BHI` is created, the `mhi` lines in `dmesg` stop at `ee:PBL` (never reaching `MISSION MODE`), and `lsusb` shows the modem as `2c7c:0801`, meaning it has come up over USB instead of PCIe.

Quectel's Hardware Design V1.4, Chapter 3.2 "Communication Interface with a Host", says: "USB is the default communication interface between the module and the host", and in USB-AT-based PCIe mode the module still "Supports AT over USB interface." To fix it:

1. Make the driver load at boot (step [5a](#5a-load-the-driver-automatically-at-boot-recommended)).
2. Unplug the HAT's USB-C cable.
3. Power the board fully off and on.

After this, `dmesg` shows `MISSION MODE` and `/dev/mhi_BHI`, `/dev/mhi_DIAG`, `/dev/mhi_DUN`, `/dev/mhi_LOOPBACK` and `/dev/mhi_QMI0` all appear.

### `make` fails with gcc errors like `-Qunused-arguments` or `-Wformat-invalid-specifier`

```
gcc: error: unrecognized command-line option '-Qunused-arguments'
error: unknown warning option '-Wformat-invalid-specifier'
```

The kernel was built with clang, but `make` is using gcc. Those flags only exist in clang. Check `cat /proc/version`, install the matching clang version, and build with `sudo make LLVM=-<version>` (for example `sudo make LLVM=-14`).

### `make LLVM=1` fails with `unknown argument: -enable-trivial-auto-var-init-zero-knowing-it-will-be-removed-from-clang`

```
clang: error: unknown argument: '-enable-trivial-auto-var-init-zero-knowing-it-will-be-removed-from-clang'
```

`LLVM=1` uses the default `clang` on the system (for example clang 18 on Ubuntu 24.04), which is newer than the clang the kernel was built with. That flag was removed in newer clang versions. Install the same clang version the kernel used and build with it:

```bash
sudo apt install clang-14 llvm-14 lld-14
sudo make LLVM=-14
```

### `/lib/modules/$(uname -r)/build: No such file or directory`

Kernel headers for the running kernel are missing. Install the headers package for your kernel and run `make` again.
