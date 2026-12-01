# GNSS 

## 1. Hardware Connection
To ensure optimal signal reception and module performance, follow these physical installation steps:

* **Port:** Connect the passive GPS antenna to **ANT3** of the module.
* **Orientation:** Ensure the **lettered side** of the antenna is facing **down**.
* **Placement:** Place the antenna in an **open outdoor area** with a clear line of sight to the sky. Obstructions like buildings or heavy foliage can significantly degrade signal quality.

<img width="875" height="638" alt="image" src="https://github.com/user-attachments/assets/5328590e-24ca-40b8-8202-0e3ff81b96a8" />

-----

**W_DISABLE1** is connected to **GPIO2_B7** : Linux GPIO Number : **15**

To Low GPIO Pin run below command : 
```bash
sudo gpioset gpiochip2 15=0
```
To High GPIO Pin run below command : 
```bash
sudo gpioset gpiochip2 15=1
```

**W_DISABLE2** is connected to **GPIO2_B6** : Linux GPIO Number : **14**

To Low GPIO Pin run below command : 
```bash
sudo gpioset gpiochip2 14=0
```
To High GPIO Pin run below command : 
```bash
sudo gpioset gpiochip2 14=1
```

## 2. Software Configuration (AT Commands)
Use the **AT port** to send the following commands to control the GNSS engine.

| Command | Description | Notes |
| :--- | :--- | :--- |
| `AT+QGPS=1` | **Open GPS positioning** | Initializes the GNSS engine. |
| `AT+QGPSLOC=0` | **Get GPS position** | Retrieves the current latitude, longitude, and time. |
| `AT+QGPSEND` | **Close GPS position** | Disables the GNSS engine to save power. |


<img width="897" height="864" alt="image" src="https://github.com/user-attachments/assets/d399403d-a3e0-4e3e-940d-3e58b616310b" />

### Module is connected to PCIe
<img width="1107" height="288" alt="image" src="https://github.com/user-attachments/assets/803cd069-c7d3-4d10-abe5-6f0a5f00d9e4" />


# Quectel RM520N-GL: PCIe Detection, MHI Driver Setup & GNSS Guide

A step-by-step technical guide for bringing up the Quectel RM520N-GL 5G module over PCIe, verifying MHI driver endpoints, handling network connectivity, and configuring GNSS NMEA sentence streaming.

---

## 1. Confirm Hardware Detection over PCIe

Connect the Quectel RM520N-GL module to your host system or carrier board via the M.2 / PCIe interface and power on the system.

Verify that the PCIe hardware endpoint is detected by the kernel:

```bash
# Check Quectel PCIe device enumeration
lspci | grep -i qual

# Alternatively, search by PCI Vendor ID (17cb, Qualcomm)
lspci -nn | grep -i 17cb
```

**Expected Output:**
```text
0002:20:00.0 PCI bridge [0604]: Rockchip Electronics Co., Ltd RK3588 [1d87:3588] (rev 01)
0002:21:00.0 Unassigned class [ff00]: Qualcomm Technologies, Inc Device [17cb:0308]
```

> **Note:** Successful output confirms that power rails, reset lines (PERST#), reference clocks (REFCLK), and PCIe lanes are properly negotiated.

---

## 2. Load the MHI Driver & Enumerate Device Nodes

The RM520N-GL uses Qualcomm's **Modem Host Interface (MHI)** protocol over PCIe. Make sure Quectel's PCIe MHI driver (`pcie_mhi`) is built and loaded at boot, as described in the [PCIe guide](../PCIe/README.md) (steps 4 to 5a).

```bash
# Check that the driver is loaded
lsmod | grep pcie_mhi
```

Once loaded, check for the exposed MHI character device nodes:

```bash
ls -l /dev/mhi_*
```

**Typical Device Nodes:**
```text
crw------- 1 root root 510, 0 /dev/mhi_BHI       # Boot Host Interface (firmware loading)
crw------- 1 root root 511, 1 /dev/mhi_DIAG      # Qualcomm diagnostic interface
crw------- 1 root root 511, 3 /dev/mhi_DUN       # Dial-Up Networking / AT command interface
crw------- 1 root root 511, 0 /dev/mhi_LOOPBACK  # Loopback channel
crw------- 1 root root 511, 2 /dev/mhi_QMI0      # QMI / control endpoint
```

---

## 3. Enable GNSS and Stream NMEA Data

Once the base driver and AT interfaces are functional, enabling GNSS is straightforward via standard Quectel AT commands.

### 3.1. Send AT Commands

Open your AT terminal on `/dev/mhi_DUN`:

```bash
sudo minicom -D /dev/mhi_DUN
```

If the module is connected over USB instead, use `/dev/ttyUSB2` (see [Module connected over USB instead of PCIe](#note-module-connected-over-usb-instead-of-pcie)).

1. **Enable GNSS Engine:**
   ```text
   AT+QGPS=1
   OK
   ```

2. **Configure GNSS Output Mode & Target Port:**
   ```text
   AT+QGPSCFG="outport","usbnmea"
   OK
   ```

3. **Verify GNSS Engine Status:**
   ```text
   AT+QGPS?
   +QGPS: 1
   OK
   ```

4. **Query Location Directly (Polled Mode):**
   ```text
   AT+QGPSLOC=2
   +QGPSLOC: 054236.00,37.7749,-122.4194,1.5,12.0,3,180.0,0.0,0.0,100926,08
   OK
   ```

---

### 3.2. Stream Raw NMEA Sentences

> **Note:** Quectel's documents do not say that NMEA is output on `/dev/mhi_LOOPBACK`. The GNSS Application Note V2.0, Chapter 3.1, says: "After turning on GNSS, NMEA sentences are outputted from "usbnmea" port by default". If no NMEA sentences appear here, read the position with `AT+QGPSLOC=2` or `AT+QGPSGNMEA` on the AT port instead.

Read continuous NMEA sentences directly from the MHI loopback device node:

```bash
cat /dev/mhi_LOOPBACK
```

**Expected NMEA Stream:**
```text
$GNRMC,054236.00,A,3746.494,N,12225.164,W,0.02,180.0,100926,,,A*76
$GNGGA,054236.00,3746.494,N,12225.164,W,1,08,1.2,12.0,M,-28.0,M,,*42
$GPGSV,3,1,11,01,65,045,38,03,42,120,34,08,22,280,29,11,15,310,25*78
```

---

### 3.3. Integrate with GPS Daemon (`gpsd`)

To distribute GPS/GNSS data across applications, bind the stream to `gpsd`:

```bash
# Start gpsd listening on the MHI NMEA node
sudo gpsd -N -D 2 -n /dev/mhi_LOOPBACK

# In another terminal, inspect live satellite telemetry
cgps -s
# or
gpsmon
```

---

## Summary Reference Table

| Function | Interface / Command | Purpose |
|---|---|---|
| **Bus Detection** | `lspci -nn \| grep -i 17cb` | Verify hardware link state over PCIe |
| **Driver Nodes** | `/dev/mhi_*` | Character endpoints for control and telemetry |
| **AT Commands** | `/dev/mhi_DUN` | Send AT control strings (`AT+QGPS=1`, etc.) |
| **NMEA Output** | `/dev/mhi_LOOPBACK` | Stream NMEA `$GPGGA`, `$GPRMC`, `$GPGSV` (see note in 3.2) |
| **Data Session** | `quectel-CM` (`mhi_swip0`) | Mobile broadband IP link |


---

## Troubleshooting Guide

Common GNSS problems on the RM520N-GL and how to solve them. These apply whatever antenna or host board you use.

> Statements quoted from Quectel documents give the document and chapter.

### 1. Which antenna port to use (ANT3 = L1, ANT1 = L5)

<p align="center">
  <img width="450" alt="RM520N-GL antenna ports" src="https://github.com/user-attachments/assets/c523d423-95a4-4fe5-8d2c-290ac141c3f6" />
  <br>
  <em>RM520N-GL antenna ports (label side up). ANT3 = GNSS L1, ANT1 = GNSS L5.</em>
</p>

On the RM520N-GL, GNSS shares two of the four cellular antenna ports:

| Port | GNSS band (Quectel Table 32) |
| :--- | :--- |
| **ANT1** | `GNSS: L5` |
| **ANT3** | `GNSS: L1` |

> **Source:** [Quectel RM520N Series Hardware Design V1.4](../doc/Quectel_RM520N_Series_Hardware_Design_V1.4.pdf), Chapter 5.1.1, **Table 32 "RM520N-GL Pin Definition of Antenna Interfaces"**: the ANT1 row lists `GNSS: L5` and the ANT3 row lists `GNSS: L1`. The note under Table 33 says: "RM520N-GL supports 4 antennas (ANT0, ANT1, ANT2 and ANT3)." (Same table in [accessories/Antenna.md](../accessories/Antenna.md).)
>
> **Don't mix this up with RM520N-EU.** Table 33 (RM520N-EU) lists `GNSS: L1 (optional)` on ANT3 and a separate ANT4 for `GNSS: L1 & L5`, with the note: "ANT4 supports GNSS function by default. You may also choose ANT3 to support GNSS L1 function according to actual needs." That "(optional)" applies to the **EU** variant only.

L5 is an extra band on top of L1. [Quectel GNSS Application Note V2.0](../doc/Quectel_RG5x_RG6x_RM5x_Series_GNSS_Application_Note_V2.0.pdf), Chapter 2.3.1.15, describes `<multiband>` as: "GNSS multiband (in addition to L1)". The setting "takes effect after the module is rebooted" and "is saved to NVRAM automatically".

If `multibandconfig` reads `0`, L5 is off and an antenna on ANT1 alone will not give a fix. An antenna on ANT3 (L1) is enough for a 3D fix.

To also use L5 on ANT1, enable it and reboot the module:

```text
AT+QGPSCFG="multibandconfig"        # check: 0 = L5 off
AT+QGPSCFG="multibandconfig",7      # GPS L5 + Galileo E5a + BDS B2a
AT+CFUN=1,1                         # reboot the module
```

The setting is saved, so it only needs to be done once.

### 2. GNSS is off after every reboot

Hardware Design V1.4, Chapter 5.1.3: "The GNSS engine is switched off by default, and it has to be switched on via AT command." So after every module reboot (including `AT+CFUN=1,1`) send `AT+QGPS=1` again. To start it automatically after power-on, the GNSS Application Note (Chapter 2.3.1.8) provides `AT+QGPSCFG="autogps",1`.

### 3. `+CME ERROR: 502` right after boot

Quectel's meaning for 502 is "Operation not supported" (GNSS Application Note, Chapter 4, Table 3). It can appear when GNSS commands are sent right after a reboot, before the module has finished starting. Wait for the `+QIND: PB DONE` message on the AT port, then check:

```text
AT+CFUN?          # should show +CFUN: 1
AT+QGPS?          # should show +QGPS: 0 (GNSS off, ready to start)
```

Then send `AT+QGPS=1` again.

### Note: Module connected over USB instead of PCIe

With the USB `option` driver there are no `/dev/mhi_*` nodes. Use:

| Purpose | USB port |
| :--- | :--- |
| AT commands | `/dev/ttyUSB2` |
| NMEA output | `/dev/ttyUSB1` |

`/dev/ttyUSB0` is the DIAG port and only shows garbage. If ModemManager is running it holds the AT port, so stop it first with `sudo systemctl stop ModemManager` (start it again when done). Note that `signal quality` in `mmcli -m 0` is the cellular signal, not GNSS.

### 4. Error codes

From the GNSS Application Note V2.0, Chapter 4, Table 3 "Summary of Error Codes":

| Error | Quectel meaning | What to do |
| :--- | :--- | :--- |
| `+CME ERROR: 502` | Operation not supported | Right after boot, wait and retry (see 3). |
| `+CME ERROR: 504` | Session is ongoing | GNSS is already running. Not a problem. |
| `+CME ERROR: 505` | Session not active | Send `AT+QGPS=1`. |
| `+CME ERROR: 516` | Not fixed now | Wait, and check satellites (see 5). |

### 5. Check satellites and signal strength (GSV)

```text
AT+QGPSCFG="nmeasrc",1
AT+QGPSGNMEA="GSV"
```

Example (checksums shown as `XX`):

```text
$GPGSV,3,1,11,01,65,045,38,03,42,120,34,08,22,280,29,11,15,310,25,1*XX
$GPGSV,2,1,05,03,42,120,,08,22,280,31,11,15,310,,14,30,060,,8*XX
```

* Each satellite is `ID,elevation,azimuth,CNR`. The CNR is the signal strength in dB-Hz.
* The number just before `*` is the NMEA 0183 v4.10+ signal ID. For GPS, **`1*` = L1 C/A** and **`8*` = L5**. (Not described in Quectel's documents.)
* **CNR around 30 to 40 is healthy** (general GNSS guidance, not a Quectel figure). An **empty** CNR means that satellite is not heard at all.
* You need **4 or more satellites with a CNR value** for a fix. If only a few have weak values, improve the antenna's view of the sky (indoors or behind a window is often not enough).
* If the `8*` (L5) lines list satellites but all CNR values are empty, nothing useful is being received on ANT1: check the antenna there and that `multibandconfig` is enabled (see 1).
* With L5 working, the `8*` lines show CNR values. Fewer satellites transmit L5 than L1, so expect fewer L5 entries. That is normal.

### 6. Read and verify the position (QGPSLOC)

```text
AT+QGPSLOC=2
+QGPSLOC: 054236.00,37.77490,-122.41940,0.9,12.0,3,180.0,0.0,0.0,100926,08
```

| Field | Example | Meaning |
| :--- | :--- | :--- |
| UTC time | `054236.00` | hhmmss.ss |
| Latitude | `37.77490` | Decimal degrees |
| Longitude | `-122.41940` | Decimal degrees |
| HDOP | `0.9` | Accuracy of the geometry: under 1 is excellent, around 2 is fine |
| Altitude | `12.0` | Meters above sea level |
| Fix | `3` | 2 = 2D fix, 3 = 3D fix |
| Course, speed km/h, speed knots | `180.0,0.0,0.0` | Movement |
| Date | `100926` | ddmmyy |
| Satellites | `08` | Number of satellites used |

> **Source:** GNSS Application Note V2.0, Chapter 2.3.5 "AT+QGPSLOC Acquire Positioning Information": "`<UTC>` UTC time. Format: hhmmss.ss."

To check the position, paste `lat, lon` (for example `37.77490, -122.41940`) into Google Maps, Google Earth or OpenStreetMap. Maps only show 2D, so check the altitude separately against a known value for your location.

For Quectel's accuracy figures, see Hardware Design V1.4, Chapter 5.1.3.2 "GNSS Performance".
