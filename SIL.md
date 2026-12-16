# Infrastructure Reference

This page describes the files of the **integration workspace**
([`acsl_sil_ws`](https://github.com/xavier1cas/acsl_sil_ws)): everything that
glues the flight stack and the simulator together, outside of `src/flightstack/`
and `src/simulator/`.

SIL/HIL support inside the flight stack and the simulator (the `SIL_MODE` CMake
option, the `SilInterface` service server, the simulator's
`FlightStackServiceBridge`, the SIL GA tuner, the timing tools) is part of the
`main` branch of each upstream repository. Both are included here as
submodules, so nothing has to be added or patched by hand:

| Path | Repository (branch `main`) |
|---|---|
| `src/flightstack` | [andrealaffly/ACSL-flightstack](https://github.com/andrealaffly/ACSL-flightstack) |
| `src/simulator` | [andrealaffly/UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono) |

For the step-by-step setup, see the
[SIL Setup Guide](ACSL_SIL_Flightstack_Guide) and the
[HIL Setup Guide](HIL_Setup_Guide).

## Workspace layout

```
acsl_sil_ws/
├── docker-compose.yml          ← SIL: flight stack + simulator containers
├── docker-compose.hil.yml      ← HIL override: simulator on host networking
├── docker/
│   ├── flightstack.Dockerfile
│   ├── simulator.Dockerfile
│   ├── simulator_entrypoint.sh
│   └── fastdds_no_shm.xml      ← Fast DDS profile (UDP only + initial peers)
├── plot_logs.py, plot_logs_sim.py, log_compare.py, debug_gain_writer.py
└── src/
    ├── uav_interfaces/         ← shared ROS 2 service definition
    ├── flightstack/            ← submodule: ACSL-flightstack
    └── simulator/              ← submodule: UAV_Sim_PyChrono
```

## `src/uav_interfaces/` - shared ROS 2 service definition

A small `ament_cmake` package, built first on every machine that runs either
side (both containers, and the ODroid in HIL).

- **`srv/ComputeControl.srv`** defines the only data contract between the
  simulator and the flight stack:
  - **Request** (simulator → flight stack): `time`, position `px py pz`,
    velocity `vx vy vz`, quaternion `qx qy qz qw`, angular velocity `wx wy wz`
    (all `float64`).
  - **Response** (flight stack → simulator): `float64[] motor_commands`, one
    thrust per motor in Newtons, already remapped to the simulator's X8 motor
    order.
- **`package.xml` / `CMakeLists.txt`**: standard `rosidl_default_generators`
  boilerplate that generates the C++ and Python bindings.

Both sides must be built from the **same** version of this package. A mismatch
shows up as a crash (`std::bad_alloc`) on the first service call.

## `docker-compose.yml` - SIL orchestration

- **`x-controller-type` anchor**: the single place to choose the controller for
  SIL. It is passed to both services as `CONTROLLER_TYPE`.
- **`flightstack` service**: built from `docker/flightstack.Dockerfile`.
  It bind-mounts `src/flightstack`, `src/uav_interfaces` and the Fast DDS
  profile, and keeps colcon's `build/` and `install/` in the named volumes
  `flightstack_build` and `flightstack_install`. On every start, it rebuilds
  the flight stack (incrementally) with `-DSIL_MODE=ON
  -DSELECTED_CONTROLLER=${CONTROLLER_TYPE}` and runs it.
- **`simulator` service**: built from `docker/simulator.Dockerfile`. It mounts
  `src/simulator`, `src/uav_interfaces`, the Fast DDS profile, the flight
  stack's `config.json` (read-only, so both sides fly the same trajectory) and
  the WSLg paths for optional rendering. It sets `UAV_SIL_MODE=true`, so the
  simulator replaces its Python controller with the service bridge. It starts
  once the flight stack container has started (`depends_on:
  condition: service_started`); the bridge itself then waits for
  `/sil/compute_control` to appear.
- **Networking**: both services use the default bridge network that compose
  creates, with `ROS_DOMAIN_ID=42` and
  `FASTRTPS_DEFAULT_PROFILES_FILE=/fastdds_no_shm.xml`. Do not switch the SIL
  services to `network_mode: host` under WSL: with mirrored networking, DDS
  multicast does not loop back on the same machine, and the containers can't
  discover each other.
- **`ga_tuner` service** (`profiles: ["tools"]`, excluded from a plain
  `docker compose up`): runs the GA tuner against the real flight stack.
  It mounts the Docker socket so it can restart the `flightstack` container
  with new gains before every candidate. Start it with
  `docker compose run --rm ga_tuner`.

## `docker-compose.hil.yml` - HIL override

```yaml
services:
  simulator:
    network_mode: host
```

It is applied on top of `docker-compose.yml` for HIL runs only:

```bash
docker compose -f docker-compose.yml -f docker-compose.hil.yml \
  up --no-deps --abort-on-container-exit --exit-code-from simulator simulator
```

With WSL mirrored networking, host networking puts the simulator directly on
the PC's LAN address, so it can reach the flight stack running on the ODroid.

## `docker/` - container build context

- **`flightstack.Dockerfile`**: `ros:jazzy` base. It installs build tools and
  system Boost (`libboost-all-dev`), builds `uav_interfaces` and then the
  flight stack in `SIL_MODE`, and sets a `CMD` that rebuilds and runs the
  flight stack on every container start, so controller or source changes need
  no image rebuild.
- **`simulator.Dockerfile`**: `ros:jazzy` base. It installs Miniconda,
  creates the `chrono_v9` environment (Python 3.12, PyChrono 9.0.1, `numpy`,
  `scipy`, `matplotlib`, `pyyaml`, `deap`, `pymoo`, …), and sets
  `simulator_entrypoint.sh` as the entrypoint.
- **`simulator_entrypoint.sh`**: at container start, it builds
  `uav_interfaces` against the system Python, sources ROS 2 and the workspace,
  activates `chrono_v9`, merges `PYTHONPATH` so one interpreter can import both
  `pychrono` and `rclpy`, and then runs the service's `command:`.
- **`fastdds_no_shm.xml`**: Fast DDS profile mounted into both containers.
  - Forces **UDP-only** transport. Fast DDS normally uses shared memory for
    processes on the same host, which fails across containers with separate
    `/dev/shm`.
  <!-- - Lists **initial peers** that are contacted directly (unicast), in addition
    to multicast discovery: `127.0.0.1` and the ODroid's IP for HIL.

  ```xml
  <builtin>
    <initialPeersList>
      <locator><udpv4><address>127.0.0.1</address></udpv4></locator>
      <locator><udpv4><address>192.168.1.184</address></udpv4></locator>
    </initialPeersList>
  </builtin>
  ```

  Change the second address to your ODroid's IP. Any invalid value, even a
  trailing space, makes Fast DDS reject the whole profile with
  `[XMLPARSER Error]` and fall back to its defaults. -->

## Root-level diagnostic scripts

Standalone Python scripts, run locally (not in a container):

- **`plot_logs.py`**: parses one flight stack `.log` (by default the newest
  one under `src/flightstack/log/`) and plots tracking, attitude, controller
  terms, mixer output, adaptive gains, and safety mechanism. Panels depend on
  the controller type.
- **`plot_logs_sim.py`**: compares a simulator `.mat` log with a flight stack
  `.log` from the same run (states, sent vs. applied thrusts, bridge timing
  from `sil_bridge_diagnostics.csv`). Use `--no-flightstack` for
  simulator-only plots.
- **`log_compare.py`**: overlays several controller runs on the same plots.
  Edit the `CONTROLLERS` list; each entry picks the latest log for that
  controller, or an explicit file via `"ControllerName=path/to/log.log"`.

## Tools inside the simulator repository

The batch and timing tools live in `src/simulator/tools/`; see the
[Usage Guide](SIL_USAGE_GUIDE#5-mil-runs-and-batch-timing-studies):

- `run_batch.py`: runs N MIL/SIL/HIL simulations unattended, retries
  failures, archives every run.
- `archive_run.py`: copies one run's logs, timing report and git commits
  into `runs/<MODE>_<CTRL>_<stamp>/`.
- `summarize_timing.py`: timing statistics across modes (mean, 95% CI,
  median, Welch t-test, Mann-Whitney U, box plot).
- `compare_sil_hil.py`: HIL − SIL difference plots.
