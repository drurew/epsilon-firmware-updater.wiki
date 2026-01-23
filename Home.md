# Super-B Epsilon Firmware Analysis & Recovery

## Executive Summary
This wiki documents the critical failures observed in the Super-B Epsilon **v1.3.5 Firmware Update** and provides technical context for the recovery tools in this repository. 

Forensic analysis confirms that the "bricked" batteries (appearing dead after update) are actually hardware-healthy units stuck in a software crash loop or a locked-out state due to architectural changes in the new firmware.

---

## 1. The "Silent Boot Loop" (Hardware "Brick")
**Symptoms**: Battery appears completely dead after update.

**Root Cause: Vector Table Mismatch**
The firmware update process fails to correctly map the Interrupt Service Routines (ISRs) for the CPU.
*   **Mechanism**:
    1.  The **Bootloader** (Sector 0) is preserved during the update.
    2.  The **Application** (v1.3.5) is written to Sector 6 (`0x08018000`).
    3.  The Application fails to update the `VTOR` (Vector Table Offset Register) immediately upon startup.
    4.  When the first interrupt fires (SysTick, ~1ms), the CPU looks up the handler address in the **Bootloader's table**, which points to the *old* v1.2.5 handler location (`0x0801A38F`).
    5.  In v1.3.5, that address contains random code. The CPU jumps there and triggers a **HardFault**.
    6.  The system resets and repeats indefinitely.

**Memory Map Confirmation**:
*   **Bootloader**: `0x08000000` (Preserved, not in HEX).
*   **App Entry**: `0x08018201` (Unchanged).
*   **SysTick Handler**: Moved from `0x0801A38F` (v1.2.5) -> `0x0801A537` (v1.3.5).

**Recovery**: Downgrade to v1.2.5 (restoring the memory map the bootloader expects) or patch the v1.3.5 binary to correct `VTOR`.

---

## 2. The "Degradation" Lockout ("One-Strike" Policy)
**Symptoms**: Battery connects but refuses to Charge/Discharge. Status is "Degraded".

**Root Cause: Aggressive NVM Locking**
v1.3.5 introduces a strictly enforced "Degradation" logic.
*   **Trigger**: If the BMS detects cell voltages have *ever* dipped below a threshold (even historically), it flags the battery.
*   **Lockout**: A new **"Settings Filter"** writes this error to Non-Volatile Memory (NVM) and **locks it**.
    *   Error Log: `Degraded cannot access NVM` / `Error writing Settings Filter`.
*   **Result**: The battery permanently disables itself. Unlike v1.2.5, which allowed recovery after voltage normalized, v1.3.5 requires a "Reset" command (tracked by a `Degrade reset count` audit log) that is not available to end-users.

---

## 3. Bluetooth Instability
**Symptoms**: Frequent disconnections, failure to pair, "Guard" errors.

**Root Cause: BLE Stack Overhaul**
The Bluetooth stack was rewritten with new "Guard" protections.
*   **Driver**: Changed from `GTLDRV_EVENT_GAPC_BOND_REQ_IND` to `GTLDRV_EVENT_GAPC_BOND_IND`.
*   **Failure**: High incidence of `conn_guard_fail` events suggests the timing constraints are too strict for many mobile devices, causing the BMS to terminate connections preemptively.

---

## Conclusion & Safety
The recovery tools provided here restore the battery to **v1.2.5 (Factory Firmware)**.
*   **Safety**: v1.2.5 is the officially certified firmware that earned the battery its safety ratings (TÜV, Marine). Returning to this state is safe.
*   **Reality**: "Bricked" units are often perfectly functional batteries defeated by a software mapping error or an aggressive software lockout policy.

---

# Technical Reference

## Bootloader Interface (CANopen)
The Epsilon V2 Bootloader utilizes a minimal CANopen Object Dictionary for firmware updates.

| Index:Sub | Name | Access | Description |
| :--- | :--- | :--- | :--- |
| **0x1F50:01** | Firmware Data | WO | Segmented SDO Download target for the .hex firmware image. |
| **0x1F51:01** | Program Control | WO | **0** = Enter Bootloader Mode (Unlock Flash)<br>**1** = Jump to Application (Reset & Run) |
| **0x1F57:01** | Firmware Status | RO | **Bit 0**: Busy Flag (1=Busy, 0=Idle)<br>**Bits 8-14**: Last Error Code |
| **0x1000-1018**| Identity | RO | Standard CiA 301 Device Identity objects (Device Type, Vendor ID, etc.) |

## Application Interface (CANopen)
These objects are available when the BMS is in the **Application** state (Normal Operation).

| Index:Sub | Name | Type | Units | Description |
| :--- | :--- | :--- | :--- | :--- |
| **0x6060:00** | Battery Voltage | INT32 | V / 1024 | Main Pack Voltage (Fixed Point). |
| **0x6081:00** | State of Charge | UINT8 | % | Relative State of Charge (0-100%). |
| **0x2001:00** | Manufacturer Errors | UINT32 | Bitfield | Internal error flags. |
| **0x2006:00** | Operational State | UINT8 | Enum | **0**=Sleep, **1**=Active, **2**=Factory. |

### Protocol Note: Block vs. Segmented Transfer
*   **Official Tools**: Use **Block Download** (Index `0x1F50`). Analysis suggests this method is fragile and susceptible to timing errors (often failing around Block 385/90%).
*   **Our Recovery Tool**: Implements **Segmented Download** (Standard SDO). While slower, it is significantly more robust and successfully writes the firmware where Block Download fails.

## UART Console Interface
Connecting to the internal UART header (3.3V TTL) provides access to a debug shell.
**Baud Rate**: 115200 8N1

### Critical Recovery Commands
| Command | Arguments | Description |
| :--- | :--- | :--- |
| **`help`** | - | Lists available commands. |
| **`state`** | `s <0-3>` | Set State: `0`=Non-Op (Sleep), `1`=Op (Active), `2`=Manuf, `3`=PCB Test. |
| **`reset`** | - | Performs a soft reset of the MCU. |
| **`bal`** | `<Cell#> <Mode>` | Manual Balancer Control. `0`=Clear, `1`=Force On, `2`=Force Off.<br>Use `bal d` to toggle debug prints. |
| **`t`** | `<Type>` | Set Config: `0`=Unconfigured, `1`=150Ah, `2`=100Ah.<br>Includes flags `R` (reset retries) and `d` (toggle recovery prints). |

### Diagnostic Strings
Key error messages found in v1.3.5 logs indicating lockout:
*   `Degraded cannot access NVM`: The "One-Strike" lockout is active.
*   `Error writing Settings Filter`: The verification layer is blocking NVM writes.
*   `SoC-off Force On count: %6lu`: Tracks forced overrides of the SoC protection.
*   `Degrade reset count: %6lu`: Audit log tracking attempts to clear the degradation flag.
