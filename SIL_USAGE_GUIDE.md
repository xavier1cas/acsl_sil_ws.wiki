# Usage Guide - Running Simulations, Selecting Trajectories, Tuning Gains

This is the day-to-day operator's manual for the already-built stack: what to
edit to run a different scenario, where to look at results, and how to
automate gain tuning and timing studies.

- For the one-time setup, see the [SIL Setup Guide](ACSL_SIL_Flightstack_Guide)
  and the [HIL Setup Guide](HIL_Setup_Guide).
- For what each file of the infrastructure does, see the
  [Infrastructure Reference](SIL).

Everything below assumes you are in `~/projects/acsl_sil_ws` on the PC with the
stack already built (`docker compose build` has been run at least once).

## 1. Running a single simulation

**SIL** (both containers on the PC):

```bash
docker compose up
```

**HIL** (flight stack already running on the ODroid, see the
[HIL Setup Guide](HIL_Setup_Guide#4-run-a-hil-flight)):

```bash
docker compose -f docker-compose.yml -f docker-compose.hil.yml \
  up --no-deps --abort-on-container-exit --exit-code-from simulator simulator
```

Three knobs control what a run does. All are read fresh on every run, and none
requires an image rebuild.

### 1.1 Controller

| Mode | Where | How |
|---|---|---|
| SIL | `x-controller-type` anchor at the top of `docker-compose.yml` | Edit, then `docker compose up` (the flight stack recompiles the affected files) |
| HIL | Fixed when the flight stack is built on the ODroid | Rebuild on the ODroid with `-DSELECTED_CONTROLLER=<name>` **and** set the same name in the anchor |

```yaml
x-controller-type: &controller_type "TwoLayerMRAC"
```

Valid values: `PID`, `MRAC`, `TwoLayerMRAC`, `FunnelTwoLayerMRAC`,
`HybridTwoLayerMRAC`. Anything else fails the CMake configure step. Check the
start of each run: the flight stack prints `SELECTED CONTROLLER: <name>` and the
simulator prints `Loading Gains from file: .../<name>.yaml`.

### 1.2 Trajectory and mission timing - `src/flightstack/params/config/config.json`

```json
{
  "user_defined_trajectory_file": "stadium.json",
  "hover_after_trajectory_time_seconds": 5.0,
  "motor_failure_start_time_seconds": 10.0,
  "motor_failure_duration_time_seconds": 10.0,
  "motor_failure_efficiencies": [[1.0],[1.0],[1.0],[1.0],[1.0],[1.0],[1.0],[1.0]]
}
```

`user_defined_trajectory_file` must name a file under
`src/flightstack/params/user_defined_trajectory/`. This file is the single
source of truth: `docker-compose.yml` mounts it read-only into the simulator,
so the simulator always tracks the same trajectory as the flight stack.

In **HIL**, the ODroid reads its **own** copy at
`~/acsl_sil_ws/src/flightstack/params/config/config.json`. Keep both copies
identical, then restart the flight stack on the ODroid.

`motor_failure_efficiencies` is an 8x1 array of thrust-efficiency multipliers,
one per motor. Combine it with `--apply_motor_failure true` (below) to inject a
failure.

### 1.3 Run parameters - `simulator` service `command:` in `docker-compose.yml`

```yaml
command: >
  python /ros2_ws/src/simulator/main.py
    --uav X8
    --simulation_duration 20.0
    --visualize false
    --add_payload false
    --payload_type two_steel_balls
    --drop_two_steel_balls false
    --two_steel_balls_drop_time 15.0
    --sequential_drop false
    --sequential_drop_start 15.0
    --sequential_drop_interval 10.0
    --apply_motor_failure false
    --motor_failure_time 15.0
```

Airframe, simulated duration, rendering (`--visualize true` needs WSLg),
payload, and motor-failure timing. Edit it and run again; no rebuild is needed.

**Rule of thumb**: controller → anchor (plus the ODroid build in HIL);
trajectory → `config.json`; everything else → `command:`.

## 2. Tuning controller gains

Each controller has its own gain file under `src/flightstack/params/control/`:

| Controller | Gain file |
|---|---|
| `PID` | `params/control/pid/gains_pid.json` |
| `MRAC` | `params/control/mrac/gains_mrac.json` |
| `TwoLayerMRAC` | `params/control/two_layer_mrac/gains_two_layer_mrac.json` |
| `FunnelTwoLayerMRAC` | `params/control/funnel_two_layer_mrac/gains_funnel_two_layer_mrac.json` |
| `HybridTwoLayerMRAC` | `params/control/hybrid_two_layer_mrac/gains_hybrid_two_layer_mrac.json` |

Edit the file for the active controller, then run `docker compose up`. The
gains are read when the flight stack starts. In HIL, edit the ODroid's copy and
restart the flight stack there; no rebuild is needed.

Two related files in `params/control/`:
- `outer_loop_safety_mechanism.json`: position-loop safety envelope (maximum
  thrust, maximum roll/pitch angle). It can clip aggressive commands from a
  newly tuned controller, which can look like a tuning bug.
- `differentiator_gains.json` / `low_pass_filter.json`: shared signal
  conditioning, the same for every controller.

## 3. Inspecting results

After a run, logs land in:
- `src/flightstack/log/<date>/<Controller>/logs/`: flight stack logs (on the
  ODroid in HIL; see [HIL logs](HIL_Setup_Guide#44-logs)).
- `src/simulator/logs/`: simulator `.mat` logs, `sil_bridge_diagnostics.csv`,
  and `timing/timing_<stamp>.json` (wall time, real-time factor, ms/step, CPU
  time, peak memory).

Three root-level scripts consume them. They run locally, not in a container:

```bash
python plot_logs.py                        # latest flight stack .log -> diagnostic figures
python plot_logs_sim.py                    # latest sim .mat + flight stack .log, side by side
python plot_logs_sim.py --no-flightstack   # simulator-only
python log_compare.py                      # overlay several controllers (edit CONTROLLERS in the file)
```

Figures depend on the controller type (for example, MRAC-only panels are skipped for a PID
log).

## 4. Genetic algorithm tuner

`src/simulator/acsl_pychrono/ga_tuner/` is a genetic-algorithm gain optimizer
(DEAP or pymoo backend, single- or multi-objective). Its configuration lives in
`ga_tuner/ga_config/`; see `ga_tuner/README.md` for all options.

- **Pure Python (default).** Evaluates candidates with the Python controller
  implementations inside the simulator. It is fast and runs in parallel, but
  it only validates the Python versions of the controllers.
- **Against the real C++ flight stack (SIL).** Before each candidate, the
  flight stack container is restarted with that candidate's gains, and a
  normal lock-step SIL run scores it. Run it from the workspace root:

  ```bash
  docker compose run --rm ga_tuner
  ```

  Do not run `docker compose up` at the same time; both would fight over the
  same flight stack container. Current limits: `PID` only, outer-loop evaluator
  only, serial evaluation only, and much slower per candidate than the pure
  Python path. Full details:
  [`GA_TUNER_SIL.md`](https://github.com/andrealaffly/UAV_Sim_PyChrono/blob/main/acsl_pychrono/ga_tuner/GA_TUNER_SIL.md).

Either way, confirm the winning gains with a normal SIL run before trusting
them.

## 5. MIL runs and batch timing studies

### 5.1 MIL (simulator only, Python controller)

```bash
docker compose run --rm --no-deps -e UAV_SIL_MODE=false simulator python /ros2_ws/src/simulator/main.py \
  --uav X8 --simulation_duration 20.0 --visualize false --add_payload false \
  --drop_two_steel_balls false --sequential_drop false --apply_motor_failure false \
  --trajectory_type piecewise_polynomial_trajectory --trajectory_file stadium.json
```

Use the same trajectory file as in `config.json` so MIL, SIL and HIL flights
are comparable.

### 5.2 Batch runs and timing summaries

The simulator repository includes tools for unattended MIL/SIL/HIL batches.
Install their host dependencies once:

```bash
sudo apt install -y python3-numpy python3-scipy python3-matplotlib
```

```bash
cd ~/projects/acsl_sil_ws
python3 src/simulator/tools/run_batch.py --mode MIL --n 20
python3 src/simulator/tools/run_batch.py --mode SIL --n 20
python3 src/simulator/tools/run_batch.py --mode HIL --n 20 --odroid odroid@<ODROID_IP>
python3 src/simulator/tools/summarize_timing.py runs
```

- `run_batch.py` retries failed attempts and archives each run in
  `runs/<MODE>_<CTRL>_<stamp>/`. `--controller <name>` only **labels** the runs;
  set the controller itself as in section 1.1.
- HIL batches need key-based ssh access to the ODroid (`ssh-copy-id
  odroid@<ODROID_IP>`). Check `python3 src/simulator/tools/run_batch.py --help`
  for the ODroid workspace path the script expects, and adjust it if your
  ODroid uses `~/acsl_sil_ws`.
- Leave the PC idle and do not press Ctrl+C during a batch. An interrupted run
  is recorded as incomplete and excluded.
- `summarize_timing.py` reads every run folder in `runs/`, so move old runs
  out first. It needs at least 2 runs per mode for the pairwise statistical
  tests.

## 6. Good to know

- **`docker compose down` vs `down -v`**: `down` keeps the flight stack's
  build volumes, so the next start is an incremental recompile; `down -v`
  forces a full one.
- **`docker compose restart flightstack`** reruns the flight stack (and its
  recompile step) without touching the simulator.
- **Switching controllers costs a fuller recompile**; trajectory and gain
  changes are nearly free.
- **One flight stack per domain.** Never have the SIL container and the ODroid
  advertising `/sil/compute_control` on `ROS_DOMAIN_ID=42` at the same time.
