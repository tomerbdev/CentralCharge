# CentralCharge

**A zero-dependency C11 CLI system for managing EV charging stations, real-time session tracking, and dynamic heap-allocated fleets.**

![C11](https://img.shields.io/badge/Standard-C11-blue?style=flat-square)
![Build](https://img.shields.io/badge/Build-CMake-064F8C?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

CentralCharge simulates an Electric Vehicle (EV) charging station controller. It pairs incoming vehicles with compatible charging tiers (`FAST`, `MID`, `SLOW`), tracks session durations using system timestamps, and manages fleet/port records in self-resizing sorted arrays.

> [!TIP]
> **Ready out of the box:** On startup, the system preloads **15 vehicles** and **15 charging ports** with staggered historical connection timestamps so you can immediately test active sessions, billing calculations, and fault handling.

---

## Quickstart

### Prerequisites
* A C11-compatible compiler (`gcc`, `clang`, or `msvc`)
* `CMake` 3.10+

### Build & Run
```bash
git clone [https://github.com/YOUR_USERNAME/CentralCharge.git](https://github.com/YOUR_USERNAME/CentralCharge.git)
cd CentralCharge
cmake -B build && cmake --build build
./build/CentralCharge
```

---

## Example Session

```text
=== CentralCharge Management System ===
[1] Display all cars          [8] Connect car to port
[2] Add a new car             [9] Check car charging status
...
Select option: 8

Enter License Plate: 42-881-09
Select Preferred Tier (FAST / MID / SLOW): FAST
✔ Vehicle [42-881-09] connected to Port #4 (FAST). Session started at 11:42:10.

Select option: 9
Enter License Plate: 42-881-09
Status: CHARGING | Port: #4 (FAST) | Elapsed: 14 mins
```

---

## Core Architecture & Features

* **Dynamic Heap Scaling:** Fleet and port arrays automatically double (`2x`) at capacity and halve (`0.5x`) when utilization drops, keeping memory footprint proportional to active load without leaks.
* **Sorted Fleet Lookup:** Vehicles are maintained in sorted order by license plate for fast retrieval, inspection, and deletion.
* **Automated Port Matching & Fault Handling:** Matches vehicles to available ports by charging tier (`FAST`, `MID`, `SLOW`). Marking an active port as `BROKEN` automatically terminates the session and flushes elapsed charging minutes to the vehicle's record.
* **Timestamp-Based Billing:** Computes elapsed charging durations directly from system clock deltas upon status checks or disconnection.

### Port States & Tiers

| Category | Values | Behavior |
| :--- | :--- | :--- |
| **Port Status** | `FREE`, `TAKEN`, `BROKEN` | Only `FREE` ports accept new connections; toggling `TAKEN` → `BROKEN` halts active billing. |
| **Charging Tiers** | `FAST`, `MID`, `SLOW` | Matched against vehicle tier requirements during connection. |

---

<details>
<summary><strong>Full Interactive Menu Reference (13 Commands)</strong></summary>

| # | Command | Description |
| :-: | :--- | :--- |
| **1** | Display all cars | Lists all registered vehicles, sorted by license plate |
| **2** | Add a new car | Registers a new vehicle into the dynamic fleet array |
| **3** | Display car details | Queries a specific vehicle by license plate |
| **4** | Display all charging ports | Lists all ports, their tiers, and current states |
| **5** | Add a new charging port | Allocates a new charging port with a specified tier |
| **6** | Display port details | Inspects a specific port and any connected vehicle |
| **7** | Update port status | Toggles port state (`FREE`, `TAKEN`, `BROKEN`) |
| **8** | Connect a car to port | Pairs a vehicle with a compatible `FREE` port and starts the timer |
| **9** | Check car charging status | Calculates live elapsed charging time for an active session |
| **10** | Disconnect a car from port | Ends the session, logs total minutes, and frees the port |
| **11** | Delete car | Removes a vehicle and triggers array compaction if needed |
| **12** | Delete charging port | Removes a port from the station registry |
| **13** | Exit system | Frees all dynamically allocated heap memory and exits cleanly |

</details>
