Identifying sensor metadata is primarily written to the _sensor definition file_, a JSON file which resides in the `configs/` directory. If using a preselector via the [NTIA/ITS Preselector API](https://github.com/NTIA/Preselector), an additional _preselector definition file_ is also required. These files, their formats, and examples of each are provided below.

## Sensor Definition File

The sensor definition file contains information about the sensor and the components being used. It is used to generate [SigMF](https://github.com/sigmf/sigmf) metadata identifying the hardware used for the measurement. In general, this file conforms to the SigMF-NS-NTIA [Sensor Object](https://github.com/NTIA/sigmf-ns-ntia/blob/master/ntia-sensor.sigmf-ext.md#01-the-sensor-object) format. The one exception to this is that the sensor definition file additionally supports a `location` field, to record a static sensor location.

While SCOS Sensor will run using the provided default sensor definition file, it is recommended to populate this file as completely as possible prior to deployment of a sensor. This will ensure that correct metadata and system information is available when running tasks.

### Example `sensor_definition.json`

TODO

## Preselector Definition File

To use a preselector with the [NTIA/ITS Preselector API](https://github.com/NTIA/Preselector), you must create and populate a JSON preselector definition file. This file defines the various states, sensors, inputs, and control URLs for a given preselector. An example is provided below for a `WebRelayPreselector`.

### Example `preselector_definition.json`

```json
{
  "name": "preselector",
  "base_url" : "http://192.168.1.2/state.xml",
  "control_states": {
      "noise_diode_on" : "1State=1,2State=1,3State=0,4State=0",
      "noise_diode_off" : "1State=1,2State=0,3State=0,4State=0",
      "antenna" : "1State=0,2State=0,3State=0,4State=0"
  },
  "status_states": {
    "noise diode powered" : "relay2=1",
    "antenna path enabled": "relay1=0",
    "noise diode path enabled": "relay1=1"
  },
  "sensors": {
    "internal_temp": 1,
    "internal_humidity": 2,
    "tec_intake_temp": 3,
    "tec_exhaust_temp": 4
  },
  "digital_inputs": {
      "ups_power": 1,
      "ups_battery_level": 2,
      "ups_trouble": 3,
      "ups_battery_replace": 4
  },
  "analog_inputs": {
      "door_sensor": 1,
      "5vdc_monitor": 2,
      "28vdc_monitor": 3,
      "15vdc_monitor": 4,
      "24vdc_monitor": 5
  }
}
```
