# CLAUDE.md

Guidance for working with this repository.

## What it is

Firmware, CAD files and tools of the Digital Robot Judge (DR.J): electronic task boards that time
robot and human manipulation (Robothon Grand Challenge, euROBIN MSVC). ICRA 2025 paper: "Evaluating
Human-Robot Skill Gaps in Electrical Circuit Inspection" (board TBv2023).

- `idf/taskboard/`: current firmware (ESP-IDF v5.3, C++, header-only classes in `main/`).
  `hal/board/TaskBoardDriver_TBv20xx.hpp` defines sensors and the default task of each board,
  `task/` the step and task logic, `microros/` the ROS 2 interface, `network/` REST, web, telemetry, OTA.
- `idf/taskboard/extra_ros_packages/`: ROS 2 messages and example goal senders.
- `arduino/`: legacy sketches (M5StickC Plus / Plus2) used for the 2023 competition.
- `python/`: USB serial logger and small test servers.

## Build (hardware)

`idf.py menuconfig` must select a board (`M5STACK_STICKC_PLUS2_TBV2023`, `..._TBV2021` or
`M5STACK_CORE2_TBV2025`); see `README.md`. The submodule `micro_ros_espidf_component` is needed.

## Docker replication (no hardware)

`Dockerfile` (usage in its header) builds the firmware and runs `docker/demo/run_demo.py`:

- `docker/virtual_board/`: extra component that replaces the PbHub, the buttons and the Wi-Fi link by
  linker wrapping; the firmware sources stay as they are. Inputs are set over UDP port 9000.
- `docker/demo/board.py`: QEMU, REST and a local telemetry server; `run_demo.py`: trials and checks.
- `docker/legacy_host/`: Arduino stand-in with a virtual clock and trials on the legacy sketch.
- `docker/patches/`: optional changes: latches and time limit of the legacy sketches, random slider target (`--build-arg FIXES=1`), TBv2025 headers.
- `docker/firmware_host/`: the random slider step compiled for the PC.
- The demo prints CRITERION (all checks) and WORKING PARTS (exit code); `-e STRICT=1` asks for all checks, `-e RANDOM_TRIALS=200` repeats the slider step.

Run it with `--network none --dns 127.0.0.1`: the firmware sends telemetry to a public server otherwise.

Results to expect: `B(main) B1` always fails (latches of the legacy sketch, see the patch). `A1` fails in
the runs in which the random slider set point falls within 0.05 of the middle position (about 1 trial in
10), because the firmware then counts the step without a movement.
