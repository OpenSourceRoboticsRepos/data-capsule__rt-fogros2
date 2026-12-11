# CLAUDE.md

## What this is

rt-fogros2 ("Reliable FogROS2", code of "FogROS2-PLR: Probabilistic Latency-Reliability for Cloud Robotics",
ICRA 2025) extends FogROS2-SGC: a cloud-robotics routing layer that connects disjoint ROS 2 networks (different
machines, networks, DDS vendors, ROS domains) through a Rust router. Topics and services named in a YAML config
are proxied between routers that share a task certificate. PLR adds redundancy for latency-reliability: a service
request is fanned out to every running server (over every network interface whose connection is up), the first
response is returned to the robot and later duplicates are dropped by GUID, plus profiling/scheduling nodes that
switch machines when a latency bound is violated.

## Layout

- `fog_rs/` - Cargo workspace (no `Cargo.lock`). Root binary `gdp-router` (`src/main.rs`, subcommand `router`).
  - `fogrs-core/` - `api_server.rs` (REST on `SGC_API_PORT`, add/del topic/service), `service_manager.rs`
    (ROS side via r2r), `routing_manager.rs` (per-topic/service connections: signaling handshake, one UDP socket
    per network interface bound with `SO_BINDTODEVICE`, STUN to learn its address, KCP streams),
    `service_request_manager.rs` (FIB: request fan-out, duplicate suppression, latency log `/tmp/latency-*.log`),
    `network/udp.rs` (`get_socket_stun`, hard-coded STUN `3.18.194.127:3478`), `network/kcp.rs`, `util.rs`
    (`SGC_SIGNAL_SERVER_ADDRESS`, default `20.172.64.185:8000`; `SGC_RIB_SERVER_ADDRESS`, redis, unused in the
    active path).
  - `fogrs-signaling/` - TCP pub/sub signaling server (binary `fogrs-signaling`, port 8000).
  - `fogrs-kcp/` (vendored tokio_kcp), `fogrs-ros/` (r2r fork `KeplerC/r2r@85f6ab046`), `fogrs-common/`, `fogrs-utils/`.
- `sgc_launch/` - ament_python package: `sgc_router` (`sgc_node.py`: generates crypto if missing, runs
  `cargo build` + `gdp-router router` as a subprocess with `SGC_API_PORT=3000+ROS_DOMAIN_ID`, then applies the
  YAML state-machine assignment through REST via `sgc_swarm.py`), `sgc_policy_scheduler`, `sgc_time_analyzer`,
  `heuristic_pubsub`; `configs/*.yaml` (topics/services, state machine, assignment, `addresses`).
- `sgc_msgs/` - Profile, Latency, AssignmentUpdate msgs; SgcAssignment, SgcProfiling srvs.
- `examples/` - `bench` package (talker/listener, add_three_ints client/service, profiler, latency/throughput,
  launch files pairing a node with `sgc_router`), `bench_msgs`, `shared_srvs`, `yolov8_msgs`.
- Upstream Docker: `release.Dockerfile` (ros:humble + rustup + realsense + rtabmap, colcon build, cargo build
  --release), `dev.Dockerfile`, `docker-compose.yaml` (refers to non-existent `./Dockerfile`, stale).

## Build / run (upstream)

```bash
docker build . -f release.Dockerfile -t fogros2-rt-router
# inside: source install/setup.bash
ros2 run sgc_launch sgc_router --ros-args -p config_file_name:=service-client.yaml -p whoami:=machine_server
ros2 launch bench add.three.ints.service.launch.py   # / add.three.ints.client.launch.py on the robot
```

Each router needs a reachable signaling server and STUN server; the Berkeley defaults (20.172.64.185:8000,
3.18.194.127:3478) are offline. The signaling address can be set in the YAML (`addresses.signaling_server_address`);
the STUN address cannot (hard-coded).

## Docker (replication)

- `release.Dockerfile` (upstream, untouched) fails at `cargo build`: librice 0.0.4 needs librice-proto 0.0.4,
  which is yanked, and there is no `Cargo.lock`.
- `docker/Dockerfile.demo` (standalone, `FROM ros:humble`): the upstream steps without realsense/rtabmap, plus
  lsof/iproute2/procps; seeds `fog_rs/Cargo.lock` from `docker/cargo-lock-seed.toml` (locks the yanked crate);
  patches the image copy of `fogrs-core/src/network/udp.rs` so the STUN server is read from
  `SGC_STUN_SERVER_ADDRESS`; builds `gdp-router` and `fogrs-signaling`; pre-generates the `test_cert` crypto.
  `docker/` is copied last, so demo edits rebuild in seconds. CMD runs the demo.
- `docker/demo/run_demo.sh`: starts `stun_server.py` (minimal RFC 5389 binding server) on the container IP and
  `fogrs-signaling` on 127.0.0.1:8000, three `sgc_router`s with `docker/configs/plr-demo.yaml` (client in
  `ROS_DOMAIN_ID`, servers A/B in +100/+101, `ROS_LOCALHOST_ONLY=1`), `add_three_ints_service` in A and B; phase 1
  sends `DEMO_REQUESTS` (10) requests with `plr_client.py`; phase 2 kills server A and repeats. PASS if every
  request of both phases returns the correct sum. Logs in `/tmp/demo_logs`; `DEMO_VERBOSE=1` prints them.

```bash
docker build -f docker/Dockerfile.demo -t osrr/data-capsule__rt-fogros2:demo .
docker run --rm --name osrr_fogros2plr -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=94 osrr/data-capsule__rt-fogros2:demo
```
