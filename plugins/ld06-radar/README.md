[English](README.md) | [简体中文](README.zh-CN.md)

# LD06 lidar view v1.0

Optional board plugin. Install from the manager copies the helper to `/userdata/bin/tspi-ld06-helper.pl` after a SHA256 check and `perl -c`. No SDK build is required. The manager sets the file mode to `700`.

The capture port is UART3 `/dev/ttyS3`, 230400 baud, 8N1. Wiring recorded with this plugin: LD06 5 V to header pin 4, GND to pin 6, TX to pin 10, PWM to GND. The LD06 page receives scan data. It does not send lidar control commands. Stop other programs that hold the same serial port, including an older LD06 or LCD monitor, before you start capture. Stopping capture restores the serial parameters. If ADB drops, the helper releases the port after the heartbeat times out.

The view checks CRC8, offers display radii of 1, 2, 3, 6, and 12 meters, filters by signal strength, and can export the current cloud as CSV (`angle_deg`, `distance_m`, `confidence`). The display radius is a view setting, not a statement of measurement accuracy.

Manual install from a downloaded copy: copy `ld06-helper.pl` to a temporary directory on the board, run `perl -c`, then place it at `/userdata/bin/tspi-ld06-helper.pl` and `chmod 700`. The install button in the manager runs the checksum and syntax check for you.
