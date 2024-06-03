Welcome to the MethaneSensor wiki!


# 1. Sensor and Xdot

## Mapping Experiment

### Topology: PC ---- xDot ----- MQ4-1, MQ4-2

MQ4-1: continuously generate AO without powered off.

MQ4-2: turn on for 5 seconds and send the AO, then turn it off for 25 seconds.

xDot: read AO from MQ4-1 and MQ4-2 and print the value.

PC: running mapping.py to monitor capture output from the USB serial port(debug console).


### Expectation: collect enough correct data for mapping process. 

what's the correct data?

1. No apparent offset between each AO in only fresh air

2. No 

# 
