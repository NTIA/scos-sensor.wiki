SCOS Sensor is a work-in-progress reference implementation of the [IEEE 802.15.22.3 Spectrum Characterization and Occupancy Sensing](https://standards.ieee.org/standard/802_15_22_3-2020.html) sensor, developed by the [Institute for Telecommunication Sciences](https://its.ntia.gov) (ITS), the research and engineering arm of the [National Telecommunications and Information Administration](https://www.ntia.gov/) (NTIA). SCOS Sensor implements a RESTful API which allows authorized users to discover a sensor's capabilities, schedule actions, and acquire resultant data.

## Getting Started

A recommended starting point is [Tutorial 1](https://github.com/NTIA/scos-sensor/wiki/Tutorial-1:-Run-SCOS-with-a-Mock-Signal-Analyzer), which will guide you through getting SCOS Sensor up and running locally on your computer. This tutorial uses a mock signal analyzer, so no sensor hardware is required. If instead you'd like to get up and running using an actual signal analyzer, refer to [Tutorial 2](https://github.com/NTIA/scos-sensor/wiki/Tutorial-2:-Run-SCOS-Sensor-with-an-Attached-Signal-Analyzer).

Once you've got up and running, read further on the wiki about [Configuring SCOS Sensor](https://github.com/NTIA/scos-sensor/wiki/Configuring-SCOS-Sensor) and [Hardware Support](https://github.com/NTIA/scos-sensor/wiki/Hardware-Support).

SCOS Sensor is an open source project, and contributions are welcome! If you're interested in contributing to SCOS Sensor, check out the [Development Guide](https://github.com/NTIA/scos-sensor/wiki/Development) for some details of the recommended development workflow, running tests, and more.

## See Also

- [SCOS Sensor API Reference](https://ntia.github.io/scos-sensor/)
- [SCOS Data Transfer Specification](https://github.com/NTIA/sigmf-ns-ntia)
- [SCOS Actions](https://github.com/NTIA/scos-actions)
- [scos-usrp](https://github.com/NTIA/scos-usrp): Plugin to integrate various Ettus signal analyzers
- [scos-tekrsa](https://github.com/NTIA/scos-tekrsa): Plugin to integrate various Tektronix spectrum analyzers

## License

View the SCOS Sensor license: [`LICENSE.md`](https://github.com/NTIA/scos-sensor/blob/master/LICENSE.md)

TEKTRONIX and TEK are registered trademarks of Tektronix, Inc.

Docker and the Docker logo are trademarks or registered trademarks of Docker, Inc. in the United States and/or other countries. Docker, Inc. and other parties may also have trademark rights in other terms used herein.

## Disclaimer

Certain commercial equipment, instruments, or materials identified in this project were used for the convenience of the developers. In no case does such identification imply recommendation or endorsement by the National Telecommunications and Information Administration, nor does it imply that the material or equipment identified is necessarily the best available for the purpose.

## Contact

For technical questions about SCOS Sensor, contact the
[ITS Spectrum Monitoring Team](mailto:spectrummonitoring@ntia.gov).
