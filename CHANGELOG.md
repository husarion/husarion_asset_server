# Changelog

All notable changes to `husarion_asset_server`. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this crate uses [Semantic Versioning](https://semver.org/).

A `vX.Y.Z` tag (cut via `just release`) triggers two workflows: `release.yml` publishes prebuilt `asset_server` binaries (amd64 + arm64) on the GitHub Release — consumed by the rosbot snap via fetch-by-version, so the snap never compiles the r2r node from source — and `image.yml` publishes the universal provider image `husarion/asset-server:X.Y.Z` + `:latest` to Docker Hub. An `## [Unreleased]` section here is folded into the release section automatically by `just release`.

## [0.4.7] — 2026-12-29

### Changed

- **The image builds on `husarion/ros:jazzy-ros-core-20261228`**, which carries patched Fast DDS `+husarion15` (fastdds-patched v9). The asset server no longer stops receiving for good after a peer deletes a publisher, a service or a client, and a reader no longer runs out of samples after it has discarded many late ones. Both Dockerfile stages, the CI job and the `just check` toolchain move together.

## [0.4.6] — 2026-11-29

### Changed

- **The image builds on `husarion/ros:jazzy-ros-core-20261128`**, which carries patched Fast DDS `+husarion10` (fastdds-patched v7). After a ROS 2 process was paused or stalled long enough for its lease to run out, the asset server now sees the other nodes and their topics and services again without a restart. Both Dockerfile stages, the CI job and the `just check` toolchain move together, so build and runtime still see the same rosidl package set.

## [0.4.5] — 2026-11-21

### Changed

- **The image now builds on the shared `husarion/ros:jazzy-ros-core` base.** Both Dockerfile stages, the CI job and the `just check` toolchain start from `husarion/ros:jazzy-ros-core-20261120`, pinned by its multi-arch digest. Build and runtime therefore still see the same rosidl package set. The base is the official `ros:jazzy-ros-core` with apt pinned to dated snapshots, all three RMWs (cyclonedds / fastrtps / zenoh) and the patched Fast DDS (held). Because of that, the runtime stage no longer installs any RMW or Fast DDS itself, and it runs no `apt-get` that could replace the held library. The image build now fails unless `ros-jazzy-fastrtps` is still held at a `+husarion` version and no second copy of the Fast DDS library came in.

## [0.4.4] — 2026-10-28

### Changed

- **Patched Fast DDS v5: the robot's ROS world can stay whole when its network address changes during start-up.** The image now installs `ros-jazzy-fastrtps` `+husarion7` from [husarion/fastdds-patched v5](https://github.com/husarion/fastdds-patched/releases/tag/v5) (sha256-pinned in the `Dockerfile`, still held with `apt-mark hold`). Fast DDS stamps each shared-memory endpoint with a host id hashed from the IP addresses a process sees when it starts. On a host whose link or DHCP address comes up while its processes start, they end up with different ids and stop hearing each other over shared memory. v5 lets the `FASTDDS_HOST_ID` environment variable (0 to 0xFFFF) fix that id. The image sets no value: it only takes effect when the deployment gives every ROS process on the host the same `FASTDDS_HOST_ID`. v5 keeps the earlier shared-memory fixes, and every process in the world still needs the same patched library.

## [0.4.3] — 2026-10-15

### Fixed

- **Patched Fast DDS v4: large samples sent over shared memory no longer arrive cut short.** The image now installs `ros-jazzy-fastrtps` from [husarion/fastdds-patched v4](https://github.com/husarion/fastdds-patched/releases/tag/v4) (sha256-pinned in the `Dockerfile`, still held with `apt-mark hold`). Stock Fast DDS dropped the last 60 bytes of a shared-memory message of 64 KiB or more whenever the payload byte 60 from the end was `0x80`. That hit roughly one large sample in 256, such as a camera frame. v4 also keeps the v1 and v2 shared-memory fixes. As before, every process in the robot's ROS world must load the same library, so this provider moves to v4 together with the rest of the robot's images.

## [0.4.2] — 2026-10-04

### Fixed

- **Patched Fast DDS v2: the robot's ROS network no longer splits when a process is killed while sending.** The image now installs `ros-jazzy-fastrtps` from [husarion/fastdds-patched v2](https://github.com/husarion/fastdds-patched/releases/tag/v2) (`2.14.6…+husarion4`, sha256-pinned in the `Dockerfile`, still held with `apt-mark hold`). On top of the v1 fix it carries two more shared-memory transport fixes: a port mutex left locked by a dead process is reclaimed, and a sender no longer blocks forever on a port whose reader died mid-message. As with v1, every process in the robot's ROS world must load the same library, so this provider moves to v2 together with the rest of the robot's images.

## [0.4.1] — 2026-10-03

### Fixed

- **The image carries a patched Fast DDS that keeps the robot's ROS network open to new nodes after a process crashes.** Stock Fast DDS (every release since 2.0.0) has a shared-memory transport bug: after two processes die uncleanly, the robot's shared-memory DDS world stops accepting new participants. The runtime now installs `ros-jazzy-fastrtps` from [husarion/fastdds-patched](https://github.com/husarion/fastdds-patched/releases/tag/v1) (`2.14.6…+husarion1`, sha256-pinned in the `Dockerfile`, held with `apt-mark hold`). The fix only protects the robot if every process in that world loads the patched library, which is why this provider carries it too.

## [0.4.0] — 2026-08-07

### Added

- **Duplicate-identity watchdog.** Two providers launched with the same node name + namespace collide on the same `{fqn}/get_asset` service (requests round-robin between them) and their latched announces merge into one provider — and rcl never flags duplicate node names. The provider now counts the announce-topic publishers sharing its node FQN once per heartbeat period and logs a loud warning while a duplicate identity is present (and an info line when it clears).
- README FAQ covering why the provider is written in Rust on r2r, and the Docker-only build & prebuilt-binary distribution model that choice implies.

## [0.3.1] — 2026-07-24

### Fixed

- **`asset_server` now handles SIGTERM/SIGINT and exits cleanly.** The container entrypoint execs the node as in-namespace PID 1, which gets no default signal dispositions — an unhandled SIGTERM was silently discarded, so `docker stop` (and every host shutdown, e.g. a robot power-button poweroff) hung for the full kill timeout before SIGKILL. Found live on a Lynx, where the provider added ~90 s to `systemd-shutdown` and pushed the poweroff into the power board's hard-cut window.

## [0.3.0] — 2026-07-22

### Added

- **First-class ROS 2 node.** `asset_server` now ships as an **ament_cargo** package (`package.xml`), so it drops into a colcon workspace and runs as `ros2 run husarion_asset_server asset_server` or from a launch `Node(...)`. A trailing `--ros-args` block (remaps, params, log config) appended by `ros2 run` / launch is stripped before argument parsing, and launch `namespace=` / `name=` (i.e. `-r __ns:=…` / `-r __node:=…`) are honored.
- **Every operator knob is also a ROS 2 parameter** (`owned_packages`, `description_topic`, `providers_topic`, `heartbeat`, `max_chunk`) — set from a launch `parameters=`, a `--params-file`, or `-p name:=value`. Precedence is **flag > parameter > `ASSET_SERVER_*` env > default**. The node serves the standard parameter services and publishes the resolved values back, so `ros2 param list/get/describe` reflect what the provider is running; configuration is startup-only (a runtime `ros2 param set` is logged as "restart to apply"). Example params + launch files ship in `examples/`.
- **Universal ROS 2-native provider image** (`husarion/asset-server:X.Y.Z` + `:latest`, multi-arch on Docker Hub). The runtime is `ros:jazzy-ros-core` plus all three RMWs (CycloneDDS / Fast DDS / Zenoh), and the entrypoint sources the ament prefix, so `ros2 run` / `ros2 launch` work inside the container. **No robot descriptions are baked in** — the deploy layers the driver's `share/<desc-pkg>` onto `AMENT_PREFIX_PATH`, so one image serves any robot, independent of driver version.

### Changed

- **Cargo package renamed `husarion-asset-server` → `husarion_asset_server`** so the crate name equals the ament `package.xml` name (which can't contain dashes) — required for `ros2 run` / colcon resolution. The **binaries** (`asset_server`, `asset_conformance`) keep their names, so the rosbot snap's fetch-by-version path is unaffected. `package.xml`'s `<version>` is hand-maintained and now bumped in lockstep by `just release`.
- **`just check` is now the full Docker gate** — fmt, clippy (`-D warnings`), tests, the ament_cargo colcon build, and `ros2 pkg` resolution all run in a cached `has-builder:jazzy` container; no host ROS or cargo needed.

### Fixed

- **Build/runtime rosidl symmetry.** r2r links the typesupport of every rosidl package on `AMENT_PREFIX_PATH` at build time, so both Dockerfile stages (and CI) now build on `ros:jazzy-ros-core` — building on ros-base linked `rosbag2_interfaces` + `tf2_msgs` and the binary then failed to load on a core runtime. (`release.yml` deliberately keeps ros-base: the rosbot snap's runtime provides that superset.)
- Conformance docs now point at the open [`husarion_asset_msgs`](https://github.com/husarion/husarion_asset_msgs) standard's **Conformance** section instead of a dangling SPEC §16 reference.

## [0.2.0] — 2026-06-26

### Added

- `asset_conformance` provider conformance suite — an untyped `GetAsset` client that validates a live provider against the [`husarion_asset_msgs`](https://github.com/husarion/husarion_asset_msgs) standard (its **Conformance** section), passing 9/9 checks.
- Binary release pipeline: `just release` cuts a `vX.Y.Z` tag that publishes prebuilt `asset_server` binaries (amd64 + arm64) on the GitHub Release, so the rosbot snap fetches by version instead of compiling.

### Fixed

- Resolve the namespaced `{node_fqn}/get_asset` service correctly and drive sync `GetAsset` calls via spin.
- Wait for provider service discovery before running conformance checks.
