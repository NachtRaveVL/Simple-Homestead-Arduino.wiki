# Sensors

Sensors provide the measurements used by Terraduino's reservoirs, triggers, balancers, rails, logger, and publisher.

## Sensor Base

`TerraSensor` stores the latest `TerraSingleMeasurement` and provides:

* Sensor identity/type
* Measurement units
* Polling-frame tracking
* User calibration
* Measurement signal
* `takeMeasurement()` / `getMeasurement()`

The base sensor can also accept a measurement directly through `setMeasurement()`.

## Sensor Classes

The current sensor classes are:

* `TerraSensor`
* `TerraBinarySensor`
* `TerraAnalogSensor`
* `TerraRemoteSensor`

Convenience analog/binary classes provide domain defaults for:

* Temperature
* Humidity
* Level
* Pressure
* Flow
* Rainfall/rain rate
* Wind speed
* Wind direction
* Solar radiation
* Voltage
* Current
* Leak state

## Analog Sensors

`TerraAnalogSensor` reads through `TerraAnalogPin` and applies the sensor's calibration/measurement units.

Factory helpers are available for common calibrated analog level, temperature, and pressure inputs.

## Binary Sensors

`TerraBinarySensor` reads a `TerraDigitalPin` and can register an interrupt where the selected pin/platform supports it.

`TerraLeakSensor` is the current convenience binary sensor.

Float switches and other dry contacts can use the same binary-sensor path even when no dedicated convenience class exists.

## Remote Sensors

`TerraRemoteSensor` keeps the remote transport outside the object model.

It records:

* Reported sensor type
* Measurement units/value
* Last report time
* Stale timeout
* Whether any report has been received

Application code calls `receiveReport()` from whatever transport it uses. `isOnline()` reports whether the current remote value is still fresh.

The `RemoteSensor` example demonstrates the transport-neutral side. The `WeatherStation` example demonstrates the opposite direction: Terraduino collects sensor values and publishes them through MQTT.

## Sensor Attachments

Higher-level objects normally use `TerraSensorAttachment` rather than storing sensor pointers directly.

Examples include:

* Water reservoir volume sensor
* Water temperature sensor
* Thermal reservoir temperature sensor
* Pump flow-rate sensor
* Regulated rail power-usage sensor

This keeps object relationships serializable and resolvable through normal identity lookup.
