_WIP_ To-do: add screenshots, potentially add instructions for configuring SSD_DEVICE

# Tutorial: Run SCOS with a Mock Signal Analyzer

This tutorial provides instructions for running SCOS Sensor locally, without requiring any additional hardware. This is a great way to get started exploring the functionality of SCOS Sensor.

## Requirements
- Linux computer (ARM devices, such as Raspberry Pi, are not currently supported)
- Python 3.8 or newer
- Docker and Docker Compose 

## Background: Hardware Mocks

Normal usage of SCOS Sensor requires a signal analyzer, such as a spectrum analyzer or software-defined radio, to be connected to the host computer. For the purposes of development and code testing, it is helpful to be able to run the SCOS Sensor stack without having a signal analyzer, preselector, or other sensor hardware available. To support this possibility, SCOS Sensor and its plugins implement _mocks_: Python classes which stand in for the missing hardware. A developer using a mock signal analyzer is able to make and test code changes using only a Linux computer.

## Tutorial 

1. Download SCOS Sensor

    First, download a release from GitHub or clone the repository:
    ```bash
    git clone https://github.com/NTIA/scos-sensor.git
    ```

2. Copy the template environment variables file
    SCOS Sensor provides a file `env.template` which provides default values for environment variables which configure various aspects of the software. We will make a copy of this file, which we will then modify and use.
    ```bash
    cp env.template ./env
    ```

3. Enable the mock signal analyzer
    Open up the new file `env` with a text editor of your choosing, and modify or add the following:
    ```
    MOCK_SIGAN=1         # Enables mock signal analyzer
    MOCK_SIGAN_RANDOM=1  # Enables randomization of data produced by the mock signal analyzer
    ```

4. Apply environment variable changes
    Before we can start SCOS Sensor, we need to ensure that the environment variables are set. To use the environment variables from our newly-created and modified file, run:
    ```bash
    source ./env
    ```
    
5. Build and run the Docker containers

    ```bash
    docker compose build
    docker compose up -d
    ```
    Optionally, you can also view the Docker container logs:
    ```bash
    docker compose logs -f
    ```

6. Log in to the browseable API
    Once the Docker containers are up and running, browse to [https://localhost](https://localhost] using your favorite web browser. Log in using the form when prompted. Unless modified in the `env` file, the default credentials are:
    ```
    Username: admin
    Password: password
    ```

7. Explore SCOS Sensor

    Congratulations! You're now looking at the root page of the browseable API. From here, all API endpoints are discoverable. Take a look at the _status_ or _capabilities_ pages, or run an action from the _schedule_ page.