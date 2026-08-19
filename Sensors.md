# Sensors

Sensors provide the measurements Terraduino uses for water, weather, thermal, electrical, and infrastructure monitoring.

The sensor layer supports local, callback, pin-backed, and remote data without changing the higher-level resource logic.

## Sensor Base

`TerraSensor` stores:

* Sensor type
* Latest measurement
* Input driver
* Optional read callback
* Update interval
* Last read time

A sensor can use a driver, callback, or direct measurement assignment.

## Sensor Types

Convenience classes exist for:

* Temperature
* Humidity
* Level
* Pressure
* Flow
* Rainfall
* Wind speed
* Wind direction
* Solar radiation
* Voltage
* Current
* Leak state

There are also generic analog, binary, and remote sensor classes.

## Analog Sensors

`TerraAnalogSensor` adds a linear calibration range.

This is useful for level transmitters, pressure sensors, analog flow devices, and other conditioned inputs.

Calibration should be based on the installed sensor and physical range, not only the nominal breakout-board specification.

## Binary Sensors

`TerraBinarySensor` represents active/inactive conditions.

Typical uses include:

* Leak sensors
* Float switches
* Sump high-water switches
* Pump fault contacts
* Door or hatch contacts
* Overflow switches

A sump controller can use one float switch for a simple water-present condition, separate low/high floats for pump hysteresis, or an analog/continuous level sensor with threshold triggers. A separate high-water switch is useful when the installation needs an alarm input that is independent of the normal pump-control measurement.

## Weather Sensors

The individual weather sensor classes can feed a `TerraEnvironment` object or be used independently.

Rainfall can represent accumulated millimeters or a rate in millimeters per hour.

## Remote Sensors

`TerraRemoteSensor` stores a remote reading and tracks whether that report is still fresh.

The sensor stays a remote sensor even when the reported measurement type is temperature, level, flow, or another domain value.

That distinction is useful when deciding whether a missing communication link should invalidate the reading.

## Pin-Backed Drivers

Sensor I/O is separated through input drivers.

This keeps the sensor model usable with normal GPIO, analog inputs, expanders, or another hardware adapter.

## Sensor Role

A sensor answers "what is happening?"

A [[Triggers|trigger]] answers "has this crossed a condition?"

A [[Balancers & Scheduling|balancer]] decides whether a resource-transfer or thermal-control action should run.
