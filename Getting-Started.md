# 🚧 Under Construction 🚧

This Wiki is currently being developed.

Please refer to the [README](https://github.com/NTIA/scos-sensor/blob/master/README.md) for information about SCOS Sensor in the meantime.

***


This page describes how to spin up a production-grade SCOS sensor using a Tektronix® RSA 306B signal analyzer. Running SCOS Sensor requires an Intel-based host computer running Linux.

1. Install [Git](https://git-scm.com/), [Docker](https://www.docker.com/), and [Docker Compose](https://docs.docker.com/compose/)
2. Clone the `NTIA/scos-sensor` GitHub repository:

    ```bash
    git clone https://github.com/NTIA/scos-sensor.git
    cd scos-sensor
    ```
3. Copy the environment template file, `env.template`, and modify it if needed. The default settings in this file are configured to run a development environment on your local system. See [Configuring SCOS Sensor](../Configuring-SCOS-Sensor) for details about each of these options.

    ```bash
    cp env.template env
    # Before running the next command, modify the env file as-needed
    source ./env
    ```
4. Create the sensor certificate. A script is provided to generate a certificate authority (CA) and localhost SSL certificate for the sensor. The CA and sensor certificate will have dummy values for the subject and password, and should **only** be used for testing purposes. This testing setup will allow you to connect to the SCOS Sensor web API from the same computer where it is hosted. To create a certificate specific to your host and organization, see the [Security](#security) page.

    ```bash
    bash ./scripts/create_localhost_cert.sh
    ```
5. Run the Dockerized stack.

    ```bash
    docker compose up -d --build
    docker compose logs --follow api
    ```

Success! Check out the SCOS Sensor browsable API at `localhost`!


## License

See the SCOS Sensor license: [LICENSE.md](https://github.com/NTIA/scos-sensor/blob/master/LICENSE.md)

TEKTRONIX and TEK are registered trademarks of Tektronix, Inc.

Docker and the Docker logo are trademarks or registered trademarks of Docker, Inc. in the United States and/or other countries. Docker, Inc. and other parties may also have trademark rights in other terms used herein.

## Disclaimer

Certain commercial equipment, instruments, or materials are identified in this project
were used for the convenience of the developers. In no case does such identification
imply recommendation or endorsement by the National Telecommunications and Information
Administration, nor does it imply that the material or equipment identified is
necessarily the best available for the purpose.