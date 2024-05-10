# 🚧 Under Construction 🚧

Please refer to the [README](https://github.com/NTIA/scos-sensor/blob/master/README.md) for information about SCOS Sensor in the meantime.

***

# SCOS Sensor

SCOS Sensor is a work-in-progress reference implementation of the [IEEE 802.15.22.3 Spectrum Characterization and Occupancy Sensing](https://standards.ieee.org/standard/802_15_22_3-2020.html) sensor, developed by the [Institute for Telecommunication Sciences](https://its.ntia.gov) (ITS), the research and engineering arm of the [National Telecommunications and Information Administration](https://www.ntia.gov/) (NTIA). SCOS Sensor implements a RESTful API which allows authorized users to discover a sensor's capabilities, schedule actions, and acquire resultant data.

## Introduction

SCOS Sensor was designed by NTIA/ITS with the following goals in mind:

- Easy-to-use sensor control and data retrieval via IP network
- Low-cost, open-source development resources
- Design flexibility, to allow developers to evolve sensor technologies and metrics
- Hardware agnostic
- Discoverable sensor capabilities
- Task scheduling, using start/stop times, repeat intervals, and/or task priority
- Standardized metadata/data format that supports cooperative sensing and open data initiatives
- Security controls to prevent unauthorized users from accessing sensor functionality
- Easy-to-deploy with provisioned and configured OS
- Quality assurance of software via automated testing prior to release

## Getting Started

A recommended starting point is [Tutorial 1](https://github.com/NTIA/scos-sensor/wiki/Tutorial-1), which will guide you through getting SCOS Sensor up and running locally on your computer. This tutorial uses a mock signal analyzer, so no sensor hardware is required. Once you've got up and running, read further on the wiki about [Configuring SCOS Sensor](https://github.com/NTIA/scos-sensor/wiki/Configuring-SCOS-Sensor) and [Hardware Support](https://github.com/NTIA/scos-sensor/wiki/Hardware-Support). If you're interested in contributing to SCOS Sensor, check out the [Development Guide](https://github.com/NTIA/scos-sensor/wiki/Development) for relevant information.

## References

- [SCOS Control Plane API Reference](https://ntia.github.io/scos-sensor/)
- [SCOS Data Transfer Specification](https://github.com/NTIA/sigmf-ns-ntia)
- [SCOS Actions](https://github.com/NTIA/scos-actions)
- [SCOS USRP](https://github.com/NTIA/scos-usrp)

## License

View the SCOS Sensor license: [`LICENSE.md`](https://github.com/NTIA/scos-sensor/blob/master/LICENSE.md)

TEKTRONIX and TEK are registered trademarks of Tektronix, Inc.

Docker and the Docker logo are trademarks or registered trademarks of Docker, Inc. in the United States and/or other countries. Docker, Inc. and other parties may also have trademark rights in other terms used herein.

## Disclaimer

Certain commercial equipment, instruments, or materials are identified in this project
were used for the convenience of the developers. In no case does such identification
imply recommendation or endorsement by the National Telecommunications and Information
Administration, nor does it imply that the material or equipment identified is
necessarily the best available for the purpose.
