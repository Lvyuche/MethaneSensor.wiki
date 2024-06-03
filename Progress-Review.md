Welcome to the MethaneSensor wiki!

# Current methane señor project progress:

## 1. Sensor calibration

> successfully mapping from 5 seconds AO to stable AO, ensuring shorten the heating time from 20 seconds to 5 seconds. successfully mapping from stable MQ4 AO to nano methane gas concentration, ensuring that AO is readable in PPM unit.

### Current Problem

(a) The MQ4 sensor is too unstable that it sometimes changes its characters based on unknown reason. for example, the basic AO in fresh air should be around 0.11, but sometimes the AO in fresh air will be around 0.9. 

Our solution: eliminate the abnormal data. After cooling down the system, restart the system and capture data.

(b) The 1 second slope doesn't work because the AO is too unstable that it has offset after averaging and sampling. And the slope for each 1 second is same even in different methane gas concentration.

## 2. Lithium-ion capacitor experiemnt

> running the MQ4 xDot gas sensor system for 35 minutes with a fully charged Lithium-ion capacitor solar system from 4:30pm to 5:05pm without turning MQ4 on/off periodically.

### Current Problem

(a) MCP1460 doesn't work based on the circuit provided by datasheet, can't boost voltage successfully. 

(b) EN pin only control whether boost voltage or not, it won't power MQ4 on/off.

### Next step: 
(a) replace the 250F supercar with the 1100F 4V cda supercap.

(b) If the system runs out of battery during the day, use larger solar panel and extend the MQ4 power-off time. If the system runs out of battery during the night, add one more super capacitor.

(c) Solve the MCP1460 boost problem by rebuilding the MCP1460 circuit.


# Details about experiments

## 1. Sensor Calibration.

### Mapping Data Collection Experiment

Topology: PC ---- xDot ----- MQ4-1, MQ4-2

* MQ4-1: continuously generate AO without powered off.

* MQ4-2: turn on for 5 seconds and generate AO, then turn it off for 25 seconds.

* xDot: read AO from MQ4-1 and MQ4-2 and print AO.

* PC: running read_meta_data.py to monitor and capture AO from the USB serial port(debug console) and save the data.

* Expectation: collect correct data for mapping process. 

> what's the correct data?

> data after there is no apparent offset between each AO in only fresh air.


### Mapping

* Preprocess the data to delete the abnormal data.

* Use linear regression model to map the AO (turn on 5 second and turn off 25 seconds) to stable AO.

* Draw picture to compare the original AO and the AO after mapping.

* Test the linear regression model with real time AO.

* Expectation: shorten the measurement time by mapping AO(turn on 5 seconds) to AO(stable) with high accuracy. 






