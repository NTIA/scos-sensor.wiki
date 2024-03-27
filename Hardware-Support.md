# 🚧 Under Construction 🚧

This Wiki is currently being developed.

Please refer to the [README](https://github.com/NTIA/scos-sensor/blob/master/README.md) for information about SCOS Sensor in the meantime.

***

Support for heterogeneous sensor hardware is a central design component of SCOS Sensor. Different signal analyzers and networked sensor components interface with SCOS Sensor through SCOS plugins. This page catalogs the current stock of plugins and the hardware for which they provide SCOS compatibility.

## Signal Analyzers

These plugins implement [signal analyzer interfaces](https://github.com/NTIA/scos-actions/blob/master/scos_actions/hardware/sigan_iface.py) which expose the functionality of a given signal analyzer to SCOS Sensor. The repositories containing these plugins may also provide other files, such as Docker base images, which are required to use the supported hardware. Additional drivers may be required which are not contained within these repositories for licensing reasons. The following plugins exist to provide support for signal analyzers:

| SCOS Plugin | Supports Devices | Notes |
|-------------|------------------|-------|
| [`scos-keysight`](https://github.com/NTIA/scos-keysight) | Keysight N6841A | Outdated, not currently maintained | 
| [`scos-tekrsa`](https://github.com/NTIA/scos-tekrsa) | Tektronix® RSA3xx, RSA5xx, and RSAxx | Requires additional drivers from Tektronix |
| [`scos-usrp`](https://github.com/NTIA/scos-usrp) | Ettus Research USRP Bus Series (B2xx) | |

## Preselectors

NTIA/ITS has created a general software API to control RF preselectors, regardless of their components and control mechanisms. Read more about the preselector API and the supported components in [the NTIA/Preselector repository](https://github.com/NTIA/Preselector).

## License

See the SCOS Sensor license: [LICENSE.md](https://github.com/NTIA/scos-sensor/blob/master/LICENSE.md)

TEKTRONIX and TEK are registered trademarks of Tektronix, Inc.

## Disclaimer

Certain commercial equipment, instruments, or materials are identified in this project
were used for the convenience of the developers. In no case does such identification
imply recommendation or endorsement by the National Telecommunications and Information
Administration, nor does it imply that the material or equipment identified is
necessarily the best available for the purpose.