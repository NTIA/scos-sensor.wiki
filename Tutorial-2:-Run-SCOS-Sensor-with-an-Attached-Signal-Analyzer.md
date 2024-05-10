This tutorial provides instructions to spin up a production-grade SCOS sensor using a Tektronix® RSA signal analyzer. If you don't have an available signal analyzer, you can try out SCOS Sensor using mocked hardware as shown in [Tutorial 1](https://github.com/NTIA/scos-sensor/wiki/Tutorial-1:-Run-SCOS-with-a-Mock-Signal-Analyzer).

## Requirements

- Linux computer (ARM devices, such as Raspberry Pi, are not currently supported)
- Tektronix RSA 306, 306B, 503A, 507A, 513A, 518A, 603A, or 607A real-time USB spectrum analyzer
- Python 3.8 or newer
- Docker and Docker Compose

## Background: Hardware Support

Hardware support for devices including signal analyzers and preselectors is provided using SCOS Plugins. For more information, see the [Hardware Support](https://github.com/NTIA/scos-sensor/wiki/Hardware-Support) wiki page.

## Tutorial

1. Install [Git](https://git-scm.com/), [Docker](https://www.docker.com/), and [Docker Compose](https://docs.docker.com/compose/)
2. Download SCOS Sensor by cloning the GitHub repository:

    ```bash
    git clone https://github.com/NTIA/scos-sensor.git
    cd scos-sensor
    ```
3. Optionally, populate the sensor definition file. This is highly recommended for a production sensor, but not required if you're just testing locally. For more information, see the [Component Definition Files](https://github.com/NTIA/scos-sensor/wiki/Component-Definition-Files) page. This step can be skipped entirely if desired.
4. Copy the template environment variables file, `env.template`, and modify it if needed. The default settings in this file are configured to run a development environment on your local system. See [Configuring SCOS Sensor](https://github.com/NTIA/scos-sensor/wiki/Configuring-SCOS-Sensor) for details about each of these options.

    ```bash
    cp env.template env
    # Before running the next command, modify the env file as-needed
    source ./env
    ```
5. Create the sensor certificate. A script is provided to generate a certificate authority (CA) and localhost SSL certificate for the sensor. The CA and sensor certificate will have dummy values for the subject and password, and should **only** be used for testing purposes. This testing setup will allow you to connect to the SCOS Sensor web API from the same computer where it is hosted. To create a certificate specific to your host and organization, see the [Security](https://github.com/NTIA/scos-sensor/wiki/Security) page.

    ```bash
    bash ./scripts/create_localhost_cert.sh
    ```
6. Run the Dockerized stack.

    ```bash
    docker compose up -d --build
    docker compose logs --follow api
    ```

Success! Check out the SCOS Sensor browsable API at `localhost`!