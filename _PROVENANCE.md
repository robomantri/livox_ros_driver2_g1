# livox_ros_driver2_g1

This is a fork of [deepglint/FAST_LIO_LOCALIZATION_HUMANOID](https://github.com/deepglint/FAST_LIO_LOCALIZATION_HUMANOID)'s
embedded `livox_ros_driver2/` directory (extracted from `main` branch on 2026-04-29).

deepglint modified the upstream Livox driver so that `extrinsic_parameter.roll/pitch/yaw`
in `config/MID360_config.json` rotates BOTH the pointcloud AND the IMU readings.
The standard upstream `livox_ros_driver2` only rotates pointcloud — IMU is passed through.

This fork exists because:
1. The Unitree G1 has the MID360 mounted upside down → without IMU rotation, gravity
   reads the wrong way and FAST-LIO silently inverts the world frame.
2. deepglint never published the modification as a standalone repo.
3. We want a stable pinned source we control, not a subdirectory of someone else's repo.

Base version: livox_ros_driver2 v1.2.4 (per `src/include/livox_ros_driver2.h`).

Set `extrinsic_parameter.roll = 180.0` in `config/MID360_config.json` for an upside-down G1.
