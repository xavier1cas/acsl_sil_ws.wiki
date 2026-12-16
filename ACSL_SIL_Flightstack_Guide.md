# ACSL Flightstack - SIL Setup Guide## From a fresh Windows PC to a running `docker compose` SIL stack

> **What this guide achieves**: a two-container stack, orchestrated by
> `docker compose`, running the ACSL-flightstack in Software-In-the-Loop (SIL)
> mode against the PyChrono simulator. The simulator advances physics, calls the
> ROS 2 service `/sil/compute_control` once per control tick, the flight stack
> runs the selected controller (PID / MRAC / TwoLayerMRAC / FunnelTwoLayerMRAC /
> HybridTwoLayerMRAC) and returns per-motor thrusts in Newtons, and the
> simulator applies them. No PX4, no Pixhawk, no VICON required.
>
> Everything needed to run SIL (and HIL) is already in the repositories. You do
> **not** need to modify the flight stack or the simulator: clone the workspace
> with its submodules, install Docker, and run.
>
> To run the flight stack on the ODroid instead (HIL), finish this guide first
> and then follow the [HIL Setup Guide](HIL_Setup_Guide).

---

## Architecture overview

```
┌───────────────────────────────────┐        ┌───────────────────────────────────┐
│   Container: simulator            │        │   Container: flightstack          │
│   (PyChrono, Python 3.12, rclpy)  │        │   (C++, ROS 2 Jazzy)              │
│                                   │        │                                   │
│  1. Advance physics one step      │        │  advertises /sil/compute_control  │
│  2. Read UAV state                │──────▶ │  on each call:                    │
│  3. Call /sil/compute_control     │        │   - populateVehicleState(req)     │
│  4. Apply per-motor thrusts [N] ◀─│        │   - runFlightstackController()    │
│  5. Repeat                        │        │   - remap to X8 motor order       │
└───────────────────────────────────┘        └───────────────────────────────────┘
        ROS 2 service call (lock-step, the simulator owns the clock)
```

- The two processes talk only through one ROS 2 service,
  `uav_interfaces/srv/ComputeControl` (defined in `src/uav_interfaces`).
- The simulator calls the service every control tick, blocks until the flight
  stack responds, applies the returned thrusts, and advances again:
  deterministic, lock-step simulation with no timing drift.
- The response is **per-motor thrust in Newtons** (clamped to `[0, 9.5]` and
  remapped into the simulator's X8 motor index order), not a normalized
  `[0, 1]` command.
- **Networking.** In SIL, both containers sit on the default bridge network
  that `docker compose` creates, and DDS discovery works inside it.
  Fast DDS is forced to UDP-only transport by `docker/fastdds_no_shm.xml`,
  since the containers do not share `/dev/shm`. For HIL, the simulator
  container switches to host networking through `docker-compose.hil.yml` so it
  can reach the ODroid on the LAN (see the [HIL Setup Guide](HIL_Setup_Guide)).

> **Do not put the SIL services on `network_mode: host` under WSL.** With WSL
> mirrored networking, DDS multicast discovery does not loop back on the same
> machine: the flight stack runs, but no other process on the PC (not even
> `ros2 node list` inside its own container) can see it. The default bridge
> network avoids this.

---

## Prerequisites - host machine setup

These instructions are for **Windows 11 with WSL2 (Ubuntu 24.04)**. All
commands run inside the WSL2 Ubuntu terminal unless stated otherwise.

> **Never use Git Bash for these commands.** Use the WSL2 Ubuntu terminal.

### 1. Install WSL2 and Ubuntu 24.04

In Windows PowerShell (as Administrator):

```powershell
wsl --install -d Ubuntu-24.04
```

Reboot, then open the Ubuntu profile in **Windows Terminal**. If Ubuntu 24.04
is not your default WSL distro, open it explicitly with:

```powershell
wsl -d Ubuntu-24.04
```

### 2. Keep everything inside the WSL filesystem

Clone and run the workspace from your WSL home (`~/projects/...`), **not** from
a Windows drive (`/mnt/c/...`, `/mnt/d/...`). Every file access on a Windows
drive goes through a slow translation layer: the Docker build context balloons
to several GB, and the flight stack's CMake step can sit blocked on disk I/O
for many minutes, so it looks frozen.

### 3. Install Docker Engine natively (not Docker Desktop)

This project uses the **native Docker Engine inside WSL**, not Docker Desktop.
Docker Desktop runs containers in its own VM behind its own NAT, so ROS 2 / DDS
traffic cannot reach the ODroid and HIL never connects. Using the same engine
for SIL and HIL also keeps run timings comparable.

**3.1 Turn off Docker Desktop for this distro (only if it is installed)**

Docker Desktop → Settings → Resources → **WSL integration** → turn **off**
Ubuntu-24.04 → *Apply & restart*. Better yet, quit Docker Desktop from the
system tray while you work with this project. Do not run both engines on the
same distro: they fight over `/var/run/docker.sock`.

**3.2 Install the engine**

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Then restart WSL so the group change takes effect. In Windows PowerShell:

```powershell
wsl --shutdown
```

and reopen the Ubuntu-24.04 terminal.

**3.3 Verify**

```bash
docker --version
docker compose version
docker info --format '{{.OperatingSystem}}'   # must print "Ubuntu 24.04.x LTS", NOT "Docker Desktop"
docker run --rm hello-world
```

If Docker Desktop was used before and the commands above fail with a socket
error:

```bash
docker context use default
sudo systemctl restart docker.socket docker.service
```

### 4. Clone the workspace

```bash
sudo apt-get update && sudo apt-get install -y git
git clone --recurse-submodules https://github.com/xavier1cas/acsl_sil_ws.git
cd acsl_sil_ws
git submodule status
```

`git submodule status` should list `src/simulator` and `src/flightstack` with a
commit hash and no leading `-`. A leading `-` means the submodule was not
checked out; run `git submodule update --init --recursive`.

The submodules track the `main` branch of:

| Path | Repository |
|---|---|
| `src/flightstack` | [andrealaffly/ACSL-flightstack](https://github.com/andrealaffly/ACSL-flightstack) |
| `src/simulator` | [andrealaffly/UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono) |

The flight stack's own submodules (`include/eigen`, `include/json`,
`include/boost`) are also pulled by `--recurse-submodules`. Do not skip them:
without them the build fails with a missing `nlohmann/json.hpp` or a missing
Eigen `reshaped()`.

To move the submodules to the latest `main` later:

```bash
git submodule update --remote
git add src/simulator src/flightstack
git commit -m "Update submodules"
```

### 5. Build and run SIL

```bash
cd ~/acsl_sil_ws
docker compose build       # first time only, or after a Dockerfile/system-dependency change
docker compose up
```

On the first start, the flight stack container compiles the flight stack
(about 1-2 minutes). Later starts reuse the cached build and are nearly instant.
Expected log sequence:

```
flightstack-1  | Starting >>> flightstack
flightstack-1  | Finished <<< flightstack [...]
flightstack-1  | GAINS FILE PRESENT
flightstack-1  | SELECTED CONTROLLER: MRAC
flightstack-1  | [INFO] [...] [MultiThreadedNode]: SilInterface ready — advertising /sil/compute_control
flightstack-1  | [INFO] [...] [MultiThreadedNode]: SIL MODE - waiting for /sil/compute_control calls
simulator-1    | [INFO] [...] [flightstack_bridge_node]: FlightStack Bridge: waiting for /sil/compute_control ...
simulator-1    | [INFO] [...] [flightstack_bridge_node]: FlightStack Bridge: connected.
...
Simulation time: 0.4950 s   ...   Response from C++ Flightstack (NEWTON): ['2.62 N', '2.72 N', ...]
```

The simulator container exits when the simulation duration ends. To stop
everything:

```bash
# Ctrl+C in the terminal running "docker compose up" (press twice to force)
docker compose down
```

Run every `docker compose` command from the workspace root (the folder that
contains `docker-compose.yml`). From anywhere else, compose prints
`no configuration file provided: not found`.

### 6. (Optional) Visualization with WSLg

The simulator can render with Irrlicht via hardware-accelerated OpenGL/D3D12
through WSLg. `docker-compose.yml` mounts `/usr/lib/wsl`, `/mnt/wslg` and
`/tmp/.X11-unix` and sets `GALLIUM_DRIVER=d3d12`, so nothing else needs to be
installed. Run `wsl --update` from PowerShell, then set `--visualize true` in
the simulator's `command:` in `docker-compose.yml`. Leave it `false` for
headless runs and timing studies.

### 7. (Optional) VS Code

Install [VS Code](https://code.visualstudio.com/) with the **WSL** extension,
then:

```bash
code ~/acsl_sil_ws
```

---

## Timing and configuration reference

### Flight stack timing thresholds (`src/flightstack/src/config/config.cpp`)

| Parameter | SIL / HIL value | Hardware value | Description |
|---|---|---|---|
| `ARM_START_TIME_SECONDS` | 0.01 s | 5.0 s | Motors arm at this time |
| `TAKEOFF_START_TIME_SECONDS` | 0.01 s | 10.0 s | Controller activates at this time |
| `LANDING_START_TIME_SECONDS` | computed | computed | Takeoff + trajectory duration + hover time |
| `DISARM_START_TIME_SECONDS` | computed | computed | Landing end + 1.0 s |

The controller returns non-zero thrusts as soon as the simulator sends
`time > 0.01`. Before that, the response is all zeros.

### Runtime configuration (`src/flightstack/params/config/config.json`)

```json
{
  "user_defined_trajectory_file": "stadium.json",
  "hover_after_trajectory_time_seconds": 5.0,
  "motor_failure_start_time_seconds": 10.0,
  "motor_failure_duration_time_seconds": 10.0,
  "motor_failure_efficiencies": [[1.0],[1.0],[1.0],[1.0],[1.0],[1.0],[1.0],[1.0]]
}
```

`docker-compose.yml` also mounts this file read-only into the simulator, so
both sides always fly the same trajectory. Edits take effect on the next
`docker compose up`; no image rebuild is needed.

### Controller selection

The controller is set in **one place** for SIL: the `x-controller-type` anchor
at the top of `docker-compose.yml`.

```yaml
x-controller-type: &controller_type "MRAC"
```

Valid values: `PID`, `MRAC`, `TwoLayerMRAC`, `FunnelTwoLayerMRAC`,
`HybridTwoLayerMRAC`. Both containers read it through the `CONTROLLER_TYPE`
environment variable: the flight stack passes it to CMake as
`-DSELECTED_CONTROLLER`, and the simulator uses it to load the matching gains
for logging. Both containers print the active controller at startup.

---

## Rebuild after changes

`docker-compose.yml` bind-mounts `src/flightstack` and `src/simulator`. The
flight stack container also re-runs `colcon build` on every start, and keeps
its build state in two named volumes (`flightstack_build`,
`flightstack_install`). So:

| What you changed | What to run | Cost |
|---|---|---|
| `config.json`, trajectories, gain files | `docker compose up` | seconds |
| Flight stack C++ source | `docker compose up` | only changed files recompile |
| `x-controller-type` | `docker compose up` | fuller recompile |
| A Dockerfile or an apt/conda dependency | `docker compose build` then `docker compose up` | image rebuild |
| You want a completely clean flight stack build | `docker compose down -v` then `docker compose up` | full recompile |

`docker compose down` keeps the named volumes; `down -v` deletes them.

---

## Troubleshooting

### `The command 'docker' could not be found in this WSL 2 distro`

The native engine is not installed (or Docker Desktop integration was
expected). Follow [step 3](#3-install-docker-engine-natively-not-docker-desktop).

### The first build or start takes forever / CMake seems frozen

The workspace is probably on a Windows drive (`/mnt/c`, `/mnt/d`). Move it into
WSL (`~/projects/acsl_sil_ws`) and build again. You can check whether the
compiler is actually running:

```bash
docker stats --no-stream
docker compose exec flightstack bash -c "ps aux | grep -E 'cc1plus|make|cmake' | grep -v grep"
```

`cc1plus` processes mean the compiler is busy. A `cmake` process in state `D`
with near-zero CPU means it is blocked on disk I/O.

### `[XMLPARSER Error] Failed to parse UDPv4 locator's address tag`

`docker/fastdds_no_shm.xml` contains an invalid address, such as a placeholder
or a **trailing space** inside `<address> </address>`. When the profile fails
to parse, Fast DDS silently falls back to its defaults. Fix the address (see
the [HIL Setup Guide](HIL_Setup_Guide#1-network-setup)). The file is
bind-mounted, so `docker compose down && docker compose up` is enough.

### `RuntimeError: FlightStack service not available. Is the C++ container running?`

The simulator could not discover `/sil/compute_control`. Check:

1. Both services share `ROS_DOMAIN_ID` (`42`) and the same
   `fastdds_no_shm.xml`.
2. The SIL services are **not** on `network_mode: host` (see the
   architecture note above).
3. No other flight stack (e.g. the ODroid) is advertising on domain 42 at the
   same time.
4. Discovery from inside each container:

   ```bash
   docker compose up flightstack            # terminal 1
   # terminal 2:
   docker compose exec flightstack bash -c "source /opt/ros/jazzy/setup.bash && ros2 node list --no-daemon --spin-time 5"
   docker compose run --rm --no-deps simulator bash -c "source /opt/ros/jazzy/setup.bash && ros2 service list --no-daemon --spin-time 5 | grep sil"
   ```

   Both should show the flight stack node / `/sil/compute_control`.
5. Some shared or guest Wi-Fi networks block multicast. If discovery keeps
   failing, try a private network.

### Exit code 137 / `Error while Killing` after Ctrl+C

These come from stopping the containers and are harmless. Run
`docker compose down` to clean up.

### Motor commands are all zeros

The simulator time sent is `≤ 0.01` s (see the timing table). If you still see
zeros well after that, the flight stack was not built with `-DSIL_MODE=ON`.

### Simulator exits immediately with a `pychrono`/`rclpy` import error

Confirm both imports work:

```bash
docker compose run --rm --no-deps simulator bash -c "python -c 'import pychrono, rclpy; print(\"ok\")'"
```

### Simulator window doesn't render under WSLg

Run `wsl --update` from PowerShell and check that `/dev/dxg`, `/usr/lib/wsl`
and `/mnt/wslg` exist in WSL. As a workaround, use `--visualize false`.

### Calling the service by hand (debugging without the simulator)

```bash
docker compose exec flightstack \
  bash -c "source /opt/ros/jazzy/setup.bash && \
           source /ros2_ws/install/setup.bash && \
           ros2 service call /sil/compute_control \
           uav_interfaces/srv/ComputeControl \
           '{time: 1.0,
             px: 0.0, py: 0.0, pz: -1.0,
             vx: 0.0, vy: 0.0, vz: 0.0,
             qx: 0.0, qy: 0.0, qz: 0.0, qw: 1.0,
             wx: 0.0, wy: 0.0, wz: 0.0}'"
```

Eight non-zero thrust values (in Newtons) confirm the full pipeline: state
injected → controller computed → motor commands returned.
CONTROLLER-gated post-integration
    │   │   └── sil/
    │   │       └── sil_interface.cpp    ← NEW: SIL service implementation
    │   ├── log/                         ← run logs (bind-mounted into the container)
    │   └── params/
    │       ├── config/config.json               ← trajectory + timing config (runtime)
    │       └── control/<controller>/gains_*.json ← per-controller gain matrices (runtime)
    └── simulator/                     ← PyChrono simulator (cloned, then modified)
        ├── SIMULATOR_CHANGES.md       ← full diff list vs. upstream
        ├── main.py                    ← entry point launched by docker-compose.yml's command:
        ├── logs/                      ← .mat / sil_bridge_diagnostics.csv run logs
        └── acsl_pychrono/
            ├── control/
            │   └── flighstack_client.py   ← NEW: ROS2 client bridging sim → /sil/compute_control
            └── ga_tuner/                  ← genetic-algorithm gain optimizer (PID/MRAC variants)
                ├── README.md               ← general (non-SIL) usage
                ├── GA_TUNER_SIL.md         ← NEW: architecture + SIL restart-per-candidate integration
                ├── run_tuner.py            ← entry point: pure-Python evaluation
                ├── run_tuner_sil.py        ← NEW: entry point for `docker compose run --rm ga_tuner`
                └── integration/sil/        ← NEW: writes gains_pid.json + restarts flightstack per candidate
```
