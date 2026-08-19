# Measurements & Publishing

Terraduino measurements carry a value, unit, timestamp, and validity flag.

The model is intentionally small because the important part is keeping engineering meaning attached to the number.

## Measurement Record

`TerraMeasurement` stores:

* Value
* Unit
* Timestamp
* Valid flag

Invalid data should not be treated as a real measurement.

## Units

Terraduino includes units used by the current homestead domains, including:

* Temperature
* Percentage
* Pressure
* Flow
* Rainfall
* Rainfall rate
* Wind speed
* Wind direction
* Solar radiation
* Voltage
* Current
* Raw normalized values

Conversion helpers keep thresholds and displays consistent across measurement modes where a compatible conversion exists.

## Local and Remote Measurements

Local sensors can read from callbacks or pin-backed drivers.

`TerraRemoteSensor` receives reports supplied by an external transport.

The remote sensor tracks:

* Reported sensor type
* Last report time
* Stale timeout
* Current online state

The transport itself is deliberately outside the sensor class.

## Stale Data

A remote value that was correct an hour ago may no longer be useful for control.

The stale timeout gives the main controller a way to distinguish a current reading from an old one.

The balancing logic should make that distinction before acting on a remote measurement.

## Logger

`TerraLogger` records categorized system messages with a configured minimum log level.

It keeps a small in-memory record set and can forward formatted messages to an optional text sink.

## Publisher

`TerraPublisher` handles periodic data output.

The destination can be a local file, network transport, application callback, or another adapter without changing the measurement objects.

## Networking Is Not Required

Local logging and local control are normal supported configurations.

Remote sensors and MQTT obviously require some transport, but cistern management, thermal circulation, weather monitoring, and scheduled local tasks do not.

## Sampling Versus Publishing

Sensors should be sampled at the rate required by the control problem.

Historical publishing can usually be slower.

A flow sensor used to detect a failed pump may need much faster updates than a weather value being recorded for later review.
