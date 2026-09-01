# Measurements & Publishing

Terraduino keeps measurement data small and explicit, then publishes registered sensor values by polling frame.

## Measurement Types

`TerraMeasurement` contains the common metadata:

* Measurement class type
* Timestamp
* Polling frame

A measurement is considered set when it has a nonzero/valid polling frame.

Concrete measurement records are:

* `TerraBinaryMeasurement`
* `TerraSingleMeasurement`
* `TerraDoubleMeasurement`
* `TerraTripleMeasurement`

`TerraSingleMeasurement` is the normal sensor value/units pair used throughout the current controller.

## Units

`Terra_UnitsType` covers the units needed by the controller family, including temperature, percentage, volume, flow rate, pressure, distance/rainfall, speed, direction/angle, irradiance, voltage, current, power, and raw values.

Conversion helpers operate only where a compatible conversion exists. Attachments can request their own measurement units without changing the underlying sensor's physical meaning.

## Polling Frames

The controller advances a polling frame for sensor collection.

Sensors report measurements tagged with the frame. `TerraPublisher` tabulates those measurements into columns, one or more per sensor as required.

If a sensor does not produce a fresh value before the frame advances, the publisher can carry the existing column value forward rather than inventing a new measurement.

## Publisher

`TerraPublisher` currently supports:

* SD card CSV output
* WiFiStorage CSV output when available
* MQTT publishing when enabled
* `getPublishSignal()` for application-side consumers

The publisher derives its columns from registered sensors. Sensor code calls the normal publisher helper rather than managing column indices itself.

`WeatherStation` is the reference MQTT example.

## Remote Measurements

`TerraRemoteSensor` receives externally supplied values with `receiveReport()` and tracks a stale timeout.

The transport remains application-owned. A remote sensor can therefore be fed from MQTT, serial, CAN, RS-485, ESP-NOW, LoRa, or another transport without changing its Terraduino identity.

## Logger

`TerraLogger` is separate from measurement publishing.

It provides filtered info/warning/error events and can write to:

* Serial debug output when enabled
* SD card text logs
* WiFiStorage text logs when available
* `getLogSignal()` listeners

Scheduler stage transitions and actuator/process events use the same logger path.

## Sampling Versus Publishing

Sample at the rate required by the control problem. Publish at the rate required by storage or monitoring.

A pump-flow interlock may need much faster sensor updates than a weather value being recorded for long-term history.
