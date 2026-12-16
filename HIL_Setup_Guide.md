# HIL Setup Guide - Flight Stack on the ODroid, Simulator on the PC

> **What this guide achieves**: the ACSL-flightstack runs **natively on the
> companion computer** (ODroid), built in `SIL_MODE`, and serves
> `/sil/compute_control` over the network. The PyChrono simulator runs in
> Docker on the PC and calls it every control tick, exactly as in SIL. The
> only difference from SIL is *where* the flight stack runs: the controller
> now runs on the real flight hardware, with its CPU, compiler and ROS 2
> distribution.
>
> **Finish the [SIL Setup Guide](ACSL_SIL_Flightstack_Guide) first.** HIL
> reuses the same PC setup (WSL2, native Docker Engine, the cloned workspace).

```
   PC (Windows 11 + WSL2, Ubuntu 24.04)                 ODroid (Ubuntu 20.04)
┌──────────────────────────────────────┐          ┌──────────────────────────────┐
│ simulator container (ROS 2 Jazzy)    │  LAN /   │ flightstack (ROS 2 Galactic) │
│ network_mode: host                   │◀────────▶│ native build, SIL_MODE=ON    │
│ (docker-compose.hil.yml)             │  Wi-Fi   │ advertises                   │
│                                      │          │ /sil/compute_control         │
└──────────────────────────────────────┘          └──────────────────────────────┘
               ROS_DOMAIN_ID=42, RMW = Fast DDS on both sides
```

The PC side runs ROS 2 **Jazzy** and the ODroid runs ROS 2 **Galactic**. Mixing
distributions is not officially supported by ROS 2, but this service has been
tested across them and works. The requirement is that both sides use the same
middleware (Fast DDS), the same domain ID, and **the same version of
`uav_interfaces`**.

---

## Prerequisites

**PC**
- The [SIL Setup Guide](ACSL_SIL_Flightstack_Guide) is complete and SIL runs.
- Native Docker Engine in WSL (not Docker Desktop). Docker Desktop's networking
  cannot reach the ODroid, so HIL never connects.

**ODroid** (tested on an ODroid M1S)
- Ubuntu 20.04 with ROS 2 Galactic at `/opt/ros/galactic`, `colcon` and `git`.
- Network access to clone the workspace (or a copy transferred from the PC).

**Network**
- The PC and the ODroid on the **same subnet**, preferably a private network.
  Shared or guest Wi-Fi networks often block the multicast traffic that ROS 2
  uses for discovery.

---

## 1. Network setup

### 1.1 Enable WSL mirrored networking (PC)

By default, WSL sits behind a NAT, and traffic from the ODroid cannot reach it.
Mirrored mode gives WSL the PC's own LAN address.

Create or edit `%USERPROFILE%\.wslconfig` on Windows:

```ini
[wsl2]
networkingMode=mirrored
```

Allow inbound traffic to WSL. In Windows PowerShell **as Administrator**:

```powershell
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
wsl --shutdown
```

Reopen the Ubuntu-24.04 terminal and confirm that WSL has a LAN address
(e.g. `192.168.1.x`):

```bash
ip -4 addr
```

### 1.2 Find the ODroid's address

On the ODroid:

```bash
hostname -I
```

If it prints several addresses (e.g. `192.168.1.184 192.168.12.1`), use the one
on the same subnet as the PC.

Check connectivity in both directions:

```bash
ping -c 3 <ODROID_IP>   # from WSL
ping -c 3 <PC_IP>       # from the ODroid
```

<!-- ### 1.3 Put the ODroid's address in the Fast DDS profile (PC)

Edit `docker/fastdds_no_shm.xml` in the workspace and set the second
`<locator>` to the ODroid's IP:

```xml
<initialPeersList>
  <locator><udpv4><address>127.0.0.1</address></udpv4></locator>
  <locator><udpv4><address>192.168.1.184</address></udpv4></locator>
</initialPeersList>
```

Use the bare IP: no placeholder, no spaces. With any invalid value, Fast DDS
rejects the whole profile (`[XMLPARSER Error] Failed to parse UDPv4 locator's
address tag`) and falls back to its defaults.

### 1.4 Alternative: the ODroid hotspot

If no shared private network is available, the ODroid can run a Wi-Fi hotspot
(e.g. `create_ap`, SSID `odroidhil`, ODroid at `192.168.12.1`). Connect the PC to
it and use `192.168.12.1` in the profile above. While on the hotspot, turn off
**Connect automatically** for other Wi-Fi networks in Windows. Otherwise
Windows may leave the no-internet hotspot in the middle of a run, and the run
fails with `Service call failed`. -->

---

## 2. Prepare the ODroid's ROS 2 environment

Add these lines to `~/.bashrc` on the ODroid:

```bash
source /opt/ros/galactic/setup.bash
export ROS_DOMAIN_ID=42
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

Make sure Fast DDS is installed:

```bash
ls /opt/ros/galactic/lib/ | grep librmw_fastrtps_cpp
# if nothing is printed:
sudo apt update && sudo apt install ros-galactic-rmw-fastrtps-cpp
```

**Do not source any other workspace** that also contains `uav_interfaces` or
`flightstack` (for example an older `~/hil_ws`). If one is sourced, colcon warns
that `uav_interfaces` "is already built in one or more underlay workspaces",
and the old and new builds get mixed. Open a new terminal after editing
`~/.bashrc` and check:

```bash
echo $AMENT_PREFIX_PATH    # should list only /opt/ros/galactic (and later ~/acsl_sil_ws/install)
```

---

## 3. Build the flight stack on the ODroid

### 3.1 Clone the workspace

```bash
cd ~
git clone --recurse-submodules https://github.com/xavier1cas/acsl_sil_ws.git
cd ~/acsl_sil_ws
colcon list
```

`colcon list` shows the two packages built on the ODroid:

```
flightstack     src/flightstack (ros.ament_cmake)
uav_interfaces  src/uav_interfaces (ros.ament_cmake)
```

The simulator is not built here; it only runs on the PC. Use the **same
workspace commit** on the PC and on the ODroid. If `uav_interfaces` or the
flight stack differ between the two sides, the first service call can crash
the flight stack (see [Troubleshooting](#troubleshooting)).

### 3.2 Build

```bash
cd ~/acsl_sil_ws
colcon build --event-handlers console_direct+ \
  --cmake-args -DSIL_MODE=ON -DSELECTED_CONTROLLER=TwoLayerMRAC -DCMAKE_BUILD_TYPE=Release
```

- **`-DSIL_MODE=ON` is mandatory.** Without it, CMake configures the hardware
  (PX4) build and fails with `Could not find a package configuration file
  provided by "px4_msgs"`.
- **`-DSELECTED_CONTROLLER`** fixes the controller at build time (`PID`, `MRAC`,
  `TwoLayerMRAC`, `FunnelTwoLayerMRAC`, `HybridTwoLayerMRAC`). Set the
  `x-controller-type` anchor in the PC's `docker-compose.yml` to the same
  value, so the simulator loads the matching gains for its logs.
- **`--event-handlers console_direct+`** streams compiler output to the
  terminal. Without it, colcon prints nothing between `Starting >>>
  flightstack` and the end of the package, which looks like a hang.
- The build takes several minutes on the ODroid (up to ~15 min).

**Building over ssh, or if the ODroid runs out of memory**, run the build in
the background with limited parallelism, so it survives a dropped session:

```bash
cd ~/acsl_sil_ws
MAKEFLAGS=-j2 nohup colcon build --parallel-workers 1 \
  --event-handlers console_direct+ \
  --cmake-args -DSIL_MODE=ON -DSELECTED_CONTROLLER=TwoLayerMRAC -DCMAKE_BUILD_TYPE=Release \
  > ~/hil_build.log 2>&1 &
tail -f ~/hil_build.log     # Ctrl+C stops only tail, not the build
```

Launch it **once**. Several builds writing into the same `build/` and
`install/` folders corrupt each other (see Troubleshooting).

### 3.3 Changing the controller

Rebuild with the new value and update the PC's `x-controller-type` anchor to
match:

```bash
cd ~/acsl_sil_ws
colcon build --event-handlers console_direct+ \
  --cmake-args -DSIL_MODE=ON -DSELECTED_CONTROLLER=MRAC -DCMAKE_BUILD_TYPE=Release
```

---

## 4. Run a HIL flight

### 4.1 Start the flight stack (ODroid)

Run it **from the workspace root**: the flight stack opens
`./src/flightstack/params/config/config.json` relative to the current folder.

```bash
cd ~/acsl_sil_ws
source install/setup.bash
ros2 run flightstack flightstack
```

Wait for:

```
SELECTED CONTROLLER: TwoLayerMRAC
[INFO] [...] [MultiThreadedNode]: SilInterface ready — advertising /sil/compute_control
[INFO] [...] [MultiThreadedNode]: SIL MODE - waiting for /sil/compute_control calls
```

The flight stack prints "SIL MODE" in HIL too. Whether a run is SIL or HIL is
decided only by where the flight stack runs.

### 4.2 Start the simulator (PC)

Make sure no local flight stack container is running (`docker compose down`);
otherwise two flight stacks advertise the same service on domain 42. Then:

```bash
cd ~/acsl_sil_ws
docker compose -f docker-compose.yml -f docker-compose.hil.yml \
  up --no-deps --abort-on-container-exit --exit-code-from simulator simulator
```

- `docker-compose.hil.yml` switches only the simulator to
  `network_mode: host`, so it can reach the ODroid.
- `--no-deps` starts the simulator without the local flight stack container.
- `--abort-on-container-exit --exit-code-from simulator` stops compose when
  the simulation ends.

Expected output on the PC:

```
simulator-1  | FlightStack Bridge: waiting for /sil/compute_control ...
simulator-1  | FlightStack Bridge: connected.
simulator-1  | FlightStack Bridge: sim dt=5.0 ms, C++ dt=10 ms → calling C++ every 2 step(s).
...
Simulation time: 0.4950 s   ...   Response from C++ Flightstack (NEWTON): ['2.62 N', ...]
...
simulator-1  | [INFO] Timing report written to: logs/timing/timing_<stamp>.json
simulator-1 exited with code 0
```

On the ODroid, the flight stack prints the simulation time as it advances.

### 4.3 Between runs

**Restart the flight stack (Ctrl+C, then `ros2 run flightstack flightstack`)
before every run.** It captures the vehicle's initial pose as an offset on the
first service call, and that state only resets with a new process. A restart
also gives each run its own log.

### 4.4 Logs

- ODroid flight stack logs: `~/acsl_sil_ws/src/flightstack/log/`. To copy
  them to the PC:

  ```bash
  scp -r odroid@<ODROID_IP>:~/acsl_sil_ws/src/flightstack/log/<date> \
         ~/acsl_sil_ws/src/flightstack/log/
  ```

- Simulator logs and timing reports: `~/acsl_sil_ws/src/simulator/logs/`
  on the PC.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Simulator waits forever, then `FlightStack service not available` | Docker Desktop in use; WSL not in mirrored mode; inbound traffic blocked; different subnets; wrong IP in the Fast DDS profile; shared/guest Wi-Fi | Native Docker ([SIL guide, step 3](ACSL_SIL_Flightstack_Guide#3-install-docker-engine-natively-not-docker-desktop)); [section 1](#1-network-setup); `ping` both ways; `sudo ufw status` on the ODroid; try a private network |
| `[XMLPARSER Error] Failed to parse UDPv4 locator's address tag` | Placeholder or trailing space in `docker/fastdds_no_shm.xml` | Put the bare ODroid IP in `<address>` |
| ODroid: `librmw_fastrtps_cpp.so: cannot open shared object file` | `RMW_IMPLEMENTATION=rmw_fastrtps_cpp` is set but Fast DDS is not installed | `sudo apt install ros-galactic-rmw-fastrtps-cpp` |
| ODroid: `could not create service: Type support not from this implementation` | `uav_interfaces` was built before Fast DDS's type support was installed, or `build/` holds stale artifacts | `rm -rf build install log` and rebuild (section 3.2) |
| ODroid: `Could not find a package configuration file provided by "px4_msgs"` | Built without `-DSIL_MODE=ON` | `rm -rf build install log` and rebuild with the flags in 3.2 |
| ODroid: `'uav_interfaces' is in: /home/odroid/<other_ws>/install` warning | Another workspace is sourced in `~/.bashrc` | Remove that `source` line, open a new terminal, clean rebuild |
| ODroid: `Could not open config file: ./src/flightstack/params/config/config.json` | Flight stack not started from the workspace root | `cd ~/acsl_sil_ws` first |
| ODroid: `terminate called after throwing an instance of 'std::bad_alloc'` on the first call | The two sides use different versions of `uav_interfaces` / the flight stack | Check out the same workspace commit on both sides (`git log -1`, `git submodule status`), rebuild |
| ODroid build: `std::atomic<double>` incomplete type | Old flight stack commit (GCC 9 needs explicit `#include <atomic>`) | `git submodule update --remote src/flightstack`, rebuild |
| ODroid build: missing `nlohmann/json.hpp` or Eigen `reshaped` | Flight stack submodules not cloned | `git submodule update --init --recursive` |
| Build seems stuck at `Starting >>> flightstack` | colcon prints nothing until the package finishes | Add `--event-handlers console_direct+`, or check `top` for `cc1plus` |
| Build launched several times by accident | Several `colcon build` jobs share `build/`/`install/` | `pkill -INT -f "colcon build"`, check `pgrep -af "colcon\|cmake\|make\|cc1plus"`, then `rm -rf build install log` and build once |
| `Service call failed` / `Connection timed out` mid-run | The network dropped (e.g. Windows switched Wi-Fi) | Disable auto-connect for other networks while on the hotspot |
| Simulator connects to the wrong flight stack | A local flight stack container is also running on domain 42 | `docker compose down` on the PC before HIL runs |

To check discovery from the ODroid while the simulator is starting:

```bash
ros2 node list
ros2 service list | grep sil
```
