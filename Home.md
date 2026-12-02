<!-- Logos of the two projects tied together by this workspace -->
<p align="center">
  <img src="images/pychrono_sim_compressed.png" alt="UAV Sim PyChrono Logo" height="120"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="images/fslogo_dark_compressed.png" alt="ACSL Flightstack Logo" height="120"/>
</p>

<!-- Banners for tracking repo status -->
<h1 align="center">
  <img src="https://img.shields.io/github/stars/xavier1cas/acsl_sil_ws?style=social" alt="GitHub Stars"/>
  <img src="https://img.shields.io/github/forks/xavier1cas/acsl_sil_ws?style=social" alt="GitHub Forks"/>
  <img src="https://img.shields.io/github/repo-size/xavier1cas/acsl_sil_ws" alt="Repo Size"/>
</h1>

---

<p align="center">
  <b>Welcome to the wiki of <a href="https://github.com/xavier1cas/acsl_sil_ws">acsl_sil_ws</a></b><br>
  <em>Software and Hardware in the Loop integration of the ACSL-flightstack with the PyChrono-based UAV simulator</em>
</p>

---

# 🔁 Motivation

The [UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono) simulator and the [ACSL-flightstack](https://github.com/andrealaffly/ACSL-flightstack) share the same goal: **bridging the gap between control theory and its application to UAV control systems**. Until now, however, control laws were implemented twice: once in Python for the simulator and once in C++ for the companion computer.

This workspace closes that loop. In **Software-In-the-Loop (SIL)** mode, the *exact same C++ code* that flies our drones computes the control inputs for a UAV simulated in the high-fidelity physics engine [PyChrono](https://github.com/projectchrono). No PX4, no Pixhawk, and no motion capture system are required.

> ✨ **Why it matters:** what you tune in simulation is what you fly. Bugs in the C++ flight stack, timing issues, and gain mismatches surface on your laptop instead of in the flight arena.

---

# 🧑‍🔬 About the Project

The principal investigator of ACSL (Advanced Control Systems Lab) at Virginia Tech, Dr. L'Afflitto, champions the open sharing of research outcomes. Sometimes, peer-reviewed papers just aren't enough! This project is a step toward greater transparency and collaboration.

---

# ⭐🧩 Key features

> **One-command stack.** `docker compose up` builds and starts two containers, the C++ flight stack (ROS2 Jazzy) and the PyChrono simulator (Python 3.12), on any Windows machine with WSL2 and Docker Desktop.

> **Deterministic, lock-step simulation.** The simulator owns the clock: at every control tick it calls the ROS2 service `/sil/compute_control`, waits for the flight stack's answer, applies the per-motor thrusts, and advances the physics. No timing drift.

> **The full controller library of the flight stack**, selected from a single line in `docker-compose.yml`:

* Proportional-integral-derivative control (`PID`)
* Robust model reference adaptive control (`MRAC`)
* Robust two-layer model reference adaptive control (`TwoLayerMRAC`)
* Robust funnel two-layer model reference adaptive control (`FunnelTwoLayerMRAC`)
* Hybrid two-layer model reference adaptive control (`HybridTwoLayerMRAC`)

> **Gain tuning with genetic algorithms**, either in pure Python or against the real SIL flight stack (`docker compose run --rm ga_tuner`).

> **Post-processing tools** to plot flight stack logs, compare simulator and flight stack data side by side, and overlay several controllers on the same plots.

> 🛠️ **Hardware-In-the-Loop (HIL)**, running the flight stack on the companion computer against the simulator, is under development. Stay tuned!

---

# 🏗️ Architecture at a Glance

```
┌───────────────────────────────────┐        ┌───────────────────────────────────┐
│   Container: simulator            │        │   Container: flightstack          │
│   (PyChrono, Python 3.12, rclpy)  │        │   (C++, ROS2 Jazzy)               │
│                                   │        │                                   │
│  1. Advance physics one step      │        │  advertises /sil/compute_control  │
│  2. Read UAV state                │──────▶ │  on each call:                    │
│  3. Call /sil/compute_control     │        │   - populateVehicleState(req)     │
│  4. Apply per-motor thrusts [N] ◀─│        │   - runFlightstackController()    │
│  5. Repeat                        │        │   - remap to X8 motor order       │
└───────────────────────────────────┘        └───────────────────────────────────┘
        ROS2 service call (lock-step, simulator owns the clock, network_mode: host)
```

For the full picture, see the [Architecture Overview](ACSL_SIL_Flightstack_Guide#architecture-overview) of the setup guide.

---

# 🚀 Getting Started

1. Prepare your machine and build the stack by following the [SIL Setup Guide](ACSL_SIL_Flightstack_Guide).
2. Run simulations, switch trajectories and controllers, and tune gains with the [SIL Usage Guide](SIL_USAGE_GUIDE).
3. Look up what each Dockerfile, script, and configuration file does in the [SIL Infrastructure Reference](SIL).

```bash
git clone --recurse-submodules https://github.com/xavier1cas/acsl_sil_ws.git
cd acsl_sil_ws
docker compose build   # first time only
docker compose up
```

---

# ♊ Related Projects

This workspace builds on two projects, each with its own wiki:

- 🚁 [UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono) ([wiki](https://github.com/andrealaffly/UAV_Sim_PyChrono/wiki)): the PyChrono-based high-fidelity simulator for UAVs.
- 🛫 [ACSL-flightstack](https://github.com/andrealaffly/ACSL-flightstack) ([wiki](https://github.com/andrealaffly/ACSL-flightstack/wiki)): the PX4-compatible offboard flight stack for multi-rotor UAVs.

Both are included as git submodules (branch `sil`) under `src/simulator` and `src/flightstack`.

---

# 🤝 Get Involved

We hope the **aerospace community** and the **controls community** may find this project useful. Please:

- Upload new control systems
- Add features
- Share constructive feedback

Your contributions and insights are invaluable! Explore this wiki to get started.

---

<p align="center">
  <img src="images/ACSL_Logo_2.png" alt="Virginia Tech ACSL Logo" height="60"/>
</p>

<p align="center">
  <b>Enjoy testing your controllers in the loop!</b> <br>
  <em>Let's elevate UAV research together.</em>
</p>
