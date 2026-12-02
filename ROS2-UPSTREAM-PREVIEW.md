# ROS 2 upstream preview

This branch (`ros2-upstream-preview` in [dorobot-org/dora](https://github.com/dorobot-org/dora)) is dora `main` plus the ROS 2 bridge fixes that wait on upstream releases of [RustDDS](https://github.com/Atostek/RustDDS) and [ros2-client](https://github.com/Atostek/ros2-client). It exists so you can test those fixes before upstream merges them. **Do not use it in production.**

## What is in it

`Cargo.toml` patches both crates to branches that combine the open upstream pull requests:

| Crate | Branch | Upstream pull requests |
|---|---|---|
| `rustdds` | [bobdingAI/RustDDS `dora-testing`](https://github.com/bobdingAI/RustDDS/tree/dora-testing) | [#470](https://github.com/Atostek/RustDDS/pull/470) remote side of a match confirmed, SPDP before SEDP · [#475](https://github.com/Atostek/RustDDS/pull/475) a departed writer's samples stay readable · [#477](https://github.com/Atostek/RustDDS/pull/477) USER_DATA QoS on local endpoints |
| `ros2-client` | [bobdingAI/ros2-client `dora-testing`](https://github.com/bobdingAI/ros2-client/tree/dora-testing) | [#84](https://github.com/Atostek/ros2-client/pull/84) `wait_for_service` waits for both sides, `wait_for_action_server` · [#86](https://github.com/Atostek/ros2-client/pull/86) parameter service mapping · [#88](https://github.com/Atostek/ros2-client/pull/88) REP-2016 type hashes |

On top of `main`, the dora side adds:

| dora issue | Problem on `main` | What this branch changes |
|---|---|---|
| [#4213](https://github.com/dora-rs/dora/issues/4213) | A DDS service or action client can lose its first request or goal while discovery is still running. | Clients wait until the server has matched them on both sides before the first request. |
| [#4215](https://github.com/dora-rs/dora/issues/4215) | CycloneDDS peers (`ros2 param …`) time out on a dora node's parameters. | Parameter services use the service mapping of `RMW_IMPLEMENTATION`. |
| [#4216](https://github.com/dora-rs/dora/issues/4216) | On Iron and later, dora's DDS endpoints show the type hash `INVALID`. | Endpoints announce `typehash=RIHS01_…`, read from the installed type descriptions. |

With these, `tests/ros2-dds/expected-failures.txt` is empty. Locally, Kilted passed 46 of 46 cells and Humble 45 of 46; the one failure is listed under [Known issues](#known-issues).

## How to test

### 1. Run the interop matrix

The matrix needs docker with the compose plugin, `maturin`, and Python 3.11 or newer. See `tests/ros2-dds/README.md`.

```bash
git clone -b ros2-upstream-preview https://github.com/dorobot-org/dora
cd dora
scripts/ros2-dds-interop.sh humble     # every cell on Fast-DDS and CycloneDDS
scripts/ros2-dds-interop.sh kilted
```

Each cell prints `PASS`, `FAIL`, `XFAIL` or `XPASS`, and the run ends with a summary. The #4213 cells (`service-client`, `action-client`) were timing races. They are the ones most worth running several times, and on slower or busier machines than ours.

### 2. Try it in your own setup

Build your dataflow against this branch, then check against real ROS 2 nodes:

- **#4213:** start a dora service or action client together with an `rclcpp`/`rclpy` server. The first request or goal is answered, on both RMWs.
- **#4215:** with `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`, run `ros2 param list /<your dora node>`. It answers and does not time out.
- **#4216:** on Iron or later, run `ros2 topic info -v /<topic>` on a dora endpoint. It shows `RIHS01_…`, not `INVALID`.
- Hosts with several network interfaces, other DDS vendors, and cross-host setups with ARM boards are especially useful.

## Known issues

- `humble rmw_cyclonedds_cpp yaml-action-server` failed once in seven runs locally. The rclpy client reported `goal rejected or timed out` although the dora handler had received the goal. A likely cause is the reverse direction of #4213: dora, as the server, answers a client it has only just discovered before its reply writer has matched that client. Results from more machines would help pin it down.

## How to report

- **A fix works or fails in your setup:** comment on the upstream pull request in the tables above. Name your ROS 2 distro, RMW, OS and architecture, and paste the matrix summary or the failing log. Upstream maintainers act on these reports.
- **A dora-side problem:** comment on the dora issue (#4213, #4215 or #4216).

Matrix logs are under `target/ros2-dds-logs/<project>/<rmw>/`.

## Keeping up to date

This branch is rebuilt on `main` from time to time, and it is dropped once upstream releases contain the fixes and dora depends on those releases.
