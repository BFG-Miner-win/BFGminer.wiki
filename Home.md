Welcome to the BFGminer wiki!

# BFGMiner Wiki

## Overview

**BFGMiner** is modular, open-source cryptocurrency mining software designed for compatible mining hardware. It provides command-line controls, mining pool configuration, hardware monitoring, and real-time mining statistics.

## Key Features

- **Multi-Pool Support:** Configure multiple mining pools and backup connections.
- **Hardware Compatibility:** Supports selected ASIC and FPGA devices, depending on the build.
- **Mining Statistics:** Monitor hashrate, accepted shares, rejected shares, and device status.
- **Device Management:** Configure supported hardware and mining parameters.
- **Cross-Platform Availability:** Support depends on the operating system, build, and device drivers.

## Installation

Download BFGMiner from the official repository and follow the instructions for your operating system.

**Repository:** https://github.com/luke-jr/bfgminer

## Configuration

Configure your mining pool address, port, username, and password according to your pool provider's requirements. Use the command-line help to review available options:

```bash
bfgminer --help
```

## Troubleshooting

If your device is not detected or the pool connection fails, verify driver compatibility, device permissions, network connectivity, and pool credentials. Review the application logs for additional diagnostic information.

## License

BFGMiner is distributed under the GNU General Public License v3.0 (GPL-3.0). Consult the official repository for details.